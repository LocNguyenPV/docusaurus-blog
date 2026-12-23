# .NET Core Internals Thực Chiến (Phần 1/3): Giải Mã Garbage Collection, Server GC & Cái Bẫy Large Object Heap

> **TL;DR:** RAM của ứng dụng ASP.NET Core tăng cao trên container chưa chắc đã là memory leak — rất có thể đó là hành vi mặc định của **Server GC**. Ngược lại, hệ thống hoàn toàn có thể dính **OutOfMemoryException (OOM)** dù RAM tổng vẫn còn dư do **phân mảnh LOH**. Bài viết này đi thẳng vào cơ chế vận hành của Generational GC, LOH, và cách dùng `ArrayPool<T>` đúng chuẩn mà không tự bắn vào chân trên production.

_Đây là Bài 1 trong series 3 phần về **.NET Core Internals thực chiến** dành cho kỹ sư backend. Hai phần tiếp theo sẽ đi sâu vào `async/await` & ThreadPool Starvation (Phần 2) và DI Lifetimes & Captive Dependency (Phần 3)._

---

## 1. Tại sao API chạy mượt ở Local nhưng lên Production lại "ăn RAM"?

Một kịch bản kinh điển khi đưa ứng dụng ASP.NET Core lên Docker/Kubernetes: ở máy local RAM chỉ loanh quanh 150 MB, nhưng lên production chạy vài tiếng đồng hồ thì biểu đồ RAM trên Grafana leo thẳng lên 1.5 GB rồi đứng im ở đó — hoặc tệ hơn, pod bị `OOMKilled` đột ngột trong lúc lưu lượng tải tăng nhẹ.

Để bắt đúng bệnh thay vì đoán mò rồi tăng RAM container một cách vô vọng, bạn cần hiểu rõ cách .NET CLR phân bổ và thu hồi bộ nhớ trên Managed Heap.

---

## 2. Generational GC (Gen 0, Gen 1, Gen 2): Không đợi RAM đầy mới dọn

.NET thiết kế Garbage Collector dựa trên giả thuyết thế hệ yếu (_Weak Generational Hypothesis_): **phần lớn object sinh ra trong một ứng dụng web đều chết rất nhanh** (ví dụ: DTO, chuỗi tạm, JSON payload trong một HTTP request), còn những object đã sống sót qua nhiều đợt dọn rác thì có xu hướng sống rất lâu (cache, singleton, metadata).

Thay vì quét toàn bộ bộ nhớ mỗi lần dọn, .NET chia Managed Heap (nhóm Small Object Heap - SOH) thành 3 thế hệ:

| Thế hệ    | Đối tượng chứa bên trong                                                                    | Tần suất dọn     | Chi phí CPU / Pause time                          |
| --------- | ------------------------------------------------------------------------------------------- | ---------------- | ------------------------------------------------- |
| **Gen 0** | Mọi reference object mới cấp phát có kích thước `< 85,000 bytes`.                           | Rất thường xuyên | Rất thấp (thường tính bằng sub-millisecond).      |
| **Gen 1** | **Vùng đệm (buffer)** giữa ngắn hạn và dài hạn; chứa các object sống sót sau đợt dọn Gen 0. | Trung bình       | Thấp.                                             |
| **Gen 2** | Các object sống dai được nâng tầng từ Gen 1 (cache, static data, singleton).                | Ít xảy ra        | **Rất cao** (Full GC — quét toàn bộ heap và LOH). |

```
Mốc thời gian:  0ms                      50ms - 200ms                Vài giây - Vài giờ
               │                              │                             │
[ASP.NET Req]  ├────── Middleware/Action ─────┼─► Trả HTTP Response        │
               │                              │   (Dispose Scoped Services) │
               ▼                              ▼                             ▼
┌───────────────────────────────────────────────────────────────────────────┐
│                    SMALL OBJECT HEAP (SOH: Object < 85,000 bytes)         │
│                                                                           │
│  ┌───────────────────────┐   ┌─────────────────────┐   ┌───────────────┐  │
│  │        GEN 0          │   │        GEN 1        │   │     GEN 2     │  │
│  │ (Ephemeral Segment)   │   │ (Ephemeral Segment) │   │ (Non-Ephemeral│  │
│  ├───────────────────────┤   ├─────────────────────┤   ├───────────────┤  │
│  │ • Cấp phát qua        │   │ • Object sống sót   │   │ • Singleton   │  │
│  │   Allocation Context  │   │   sau Gen 0 GC.     │   │   Services    │  │
│  │   (lock-free).        │   │ • Chứa HttpContext, │   │ • IMemoryCache│  │
│  │ • DTO, JSON, String,  │   │   Scoped Services,  │   │ • Static vars │  │
│  │   EF Core Entities.   │   │   Response Models.  │   │ • ThreadPool  │  │
│  │                       │   │                     │   │               │  │
│  │    [Gen 0 GC chạy]    │   │   [Gen 1 GC chạy]   │   │ [Gen 2 GC /   │  │
│  │   (Tốn < 1ms - 2ms)   │   │  (Tốn ~ vài ms)     │   │  BackgroundGC]│  │
│  │           │           │   │          │          │   │               │  │
│  │    ┌──────┴──────┐    │   │    ┌─────┴─────┐    │   │               │  │
│  │    ▼             ▼    │   │    ▼           ▼    │   │               │  │
│  │ (~95%)        (~5%)   │   │ (~99%)      (~1%)   │   │               │  │
│  │ XÓA SỔ 🗑️     SỐNG ───┼───┼─► XÓA SỔ 🗑️  THĂNG ──┼───┼─► Sống lâu dài│  │
│  │               SÓT     │   │   (Hết Req)  HẠNG   │   │               │  │
│  └───────────────────────┘   └─────────────────────┘   └───────────────┘  │
└───────────────────────────────────────────────────────────────────────────┘
               │
               │ (Nếu Object >= 85,000 bytes, VD: byte[] tải file, chuỗi JSON lớn)
               ▼
┌───────────────────────────────────────────────────────────────────────────┐
│                    LARGE OBJECT HEAP (LOH - Coi như Gen 2)                 │
│ • Cấp phát thẳng vào LOH (bỏ qua Gen 0 & Gen 1 để tránh tốn CPU copy).     │
│ • Chỉ được dọn dẹp khi Gen 2 GC chạy! (Dễ gây phân mảnh & spike RAM).     │
└───────────────────────────────────────────────────────────────────────────┘

```

### Cơ chế kích hoạt: Allocation Budget

Một hiểu lầm phổ biến là GC chỉ chạy khi hệ thống sắp hết RAM. Thực tế, mỗi thế hệ có một **ngân sách cấp phát (_allocation budget_)** riêng được GC tự động điều chỉnh động theo hành vi ứng dụng. Khi Gen 0 vượt ngưỡng budget, GC lập tức kích hoạt dọn Gen 0 (và chỉ dừng lại ở Gen 0 nếu đủ bộ nhớ). Khi Gen 1 vượt ngưỡng, GC dọn Gen 1 + Gen 0. Chỉ khi Gen 2 chạm ngưỡng hoặc hệ thống chịu áp lực bộ nhớ nghiêm trọng, **Full GC** mới diễn ra.

---

## 3. Server GC vs. Workstation GC: Thủ phạm gây "hiểu nhầm Memory Leak" trên Container

Đây là điểm khác biệt lớn nhất giữa máy cá nhân và môi trường production mà nhiều kỹ sư bỏ qua:

- **Workstation GC** (mặc định cho desktop/console app): Dùng chung 1 Managed Heap, ưu tiên độ trễ thấp (low latency) và tiết kiệm RAM.
- **Server GC** (mặc định cho ASP.NET Core): Tạo **một heap và một GC thread riêng cho từng CPU core** (hoặc vCPU). Cơ chế này tối ưu tối đa cho **throughput** (thông lượng) vì các thread xử lý request có thể cấp phát bộ nhớ song song mà ít phải tranh chấp khóa (lock contention).

**Cái giá phải trả (Trade-off):**
Server GC có _allocation budget_ lớn hơn rất nhiều và có xu hướng **giữ lại vùng nhớ đã xin từ OS** để tái sử dụng cho các đợt tải tiếp theo thay vì trả ngay về cho hệ điều hành. Nếu bạn chạy một service nhỏ trong Docker container giới hạn 512 MB RAM nhưng host có 16 vCPU, Server GC có thể khởi tạo quá nhiều heap con và đẩy mức sử dụng RAM chạm ngưỡng `OOMKilled` rất nhanh.

### Cách kiểm soát Server GC trên Production (.NET 8+)

1. **Bật DATAS (_Dynamic Adaptation To Application Sizes_):** Từ **.NET 9**, DATAS được bật mặc định (ở .NET 8 có thể bật thủ công). Cơ chế này giúp Server GC tự động co giãn số lượng heap theo tải thực tế của ứng dụng thay vì phình to cố định theo số core.
2. **Chủ động giới hạn hoặc chuyển chế độ:** Với các microservice tải thấp chạy trên container RAM nhỏ (dưới 1 GB), việc tắt Server GC hoặc đặt trần heap là bắt buộc:

```xml
<!-- Trong file .csproj -->
<PropertyGroup>
  <!-- Bật DATAS trên .NET 8 (mặc định đã bật từ .NET 9) -->
  <GarbageCollectionAdaptationMode>1</GarbageCollectionAdaptationMode>

  <!-- Hoặc chuyển về Workstation GC cho microservice RAM nhỏ -->
  <ServerGarbageCollection>false</ServerGarbageCollection>
</PropertyGroup>

```

Hoặc cấu hình trực tiếp qua biến môi trường trên Docker/Kubernetes để giữ trần bộ nhớ an toàn cho GC (ví dụ: giới hạn GC Heap tối đa 75% RAM container):

```bash
DOTNET_GCHeapHardLimitPercent=75

```

---

## 4. Large Object Heap (LOH) & Bẫy Phân Mảnh Bộ Nhớ

Mọi object có kích thước **$\ge 85,000$ bytes** (~83 KB) sẽ **không** đi qua Gen 0 mà được đẩy thẳng vào **LOH (Large Object Heap)**.

> **Lưu ý:** LOH không chỉ chứa `byte[]` khi đọc file. Một `string` dài hơn ~42,500 ký tự UTF-16 (ví dụ: một chuỗi JSON lớn khi serialize) hoặc một `List<T>` tự động nhân đôi kích thước mảng nội bộ vượt ngưỡng 85 KB cũng sẽ rơi thẳng vào LOH.

Tại sao .NET làm vậy? Vì việc copy đi copy lại một khối bộ nhớ hàng trăm KB từ Gen 0 → Gen 1 → Gen 2 trong quá trình dồn bộ nhớ (compaction) cực kỳ tốn CPU. Tuy nhiên, thiết kế này kéo theo **2 hệ quả trực tiếp**:

1. **LOH chỉ được dọn cùng lúc với Gen 2 (Full GC):** Nếu bạn liên tục cấp phát mảng lớn trong mỗi HTTP request, áp lực sẽ dồn thẳng vào Gen 2, kéo theo tần suất Full GC tăng vọt và làm giật (spike) độ trễ p99 của API.
2. **Phân mảnh LOH (LOH Fragmentation):** Mặc định .NET **không dồn (compact) LOH** mà chỉ đánh dấu các vùng trống vào một danh sách (_free list_). Khi các object lớn sống và chết xen kẽ nhau, LOH bị chia cắt thành hàng loạt khoảng trống nhỏ. Đến lúc ứng dụng cần cấp phát một mảng 2 MB liên tục, hệ thống có thể ném **`OutOfMemoryException`** dù tổng dung lượng các khoảng trống cộng lại vẫn còn hàng trăm MB.

```mermaid
flowchart TB
    NewObj["<b>Object mới cần cấp phát: 2.0 MB</b><br/><i>(VD: byte[] tải file, chuỗi JSON lớn)</i>"]

    subgraph LOH["Thanh bộ nhớ Large Object Heap (LOH) bị phân mảnh — Tổng trống: 2.4 MB"]
        direction LR
        ObjA["<b>Live Object A</b><br/>1.2 MB"]
        Free1["Trống<br/><b>0.8 MB</b>"]
        ObjB["<b>Live Object B</b><br/>1.5 MB"]
        Free2["Trống<br/><b>0.9 MB</b>"]
        ObjC["<b>Live Object C</b><br/>1.0 MB"]
        Free3["Trống<br/><b>0.7 MB</b>"]

        ObjA ~~~ Free1 ~~~ ObjB ~~~ Free2 ~~~ ObjC ~~~ Free3
    end

    Result["❌ <b>KHÔNG THỂ NHÉT VỪA!</b><br/>Tổng ô trống = 0.8 + 0.9 + 0.7 = <b>2.4 MB (&gt; 2.0 MB)</b> nhưng không liền kề.<br/>→ CLR phải xin thêm RAM mới từ OS <i>(gây RAM tăng bậc thang)</i> hoặc kích hoạt Full Gen 2 GC."]

    NewObj -.->|"0.8 &lt; 2.0"| Free1
    NewObj -.->|"0.9 &lt; 2.0"| Free2
    NewObj -.->|"0.7 &lt; 2.0"| Free3

    LOH ==> Result

    %% Styling
    classDef live fill:#bdbdbd,stroke:#616161,color:#212121,stroke-width:2px
    classDef free fill:#ffffff,stroke:#90a4ae,color:#546e7a,stroke-width:2px,stroke-dasharray: 5 5
    classDef incoming fill:#fff3e0,stroke:#ef6c00,color:#e65100,stroke-width:2px
    classDef fail fill:#ffebee,stroke:#c62828,color:#b71c1c,stroke-width:2px

    class ObjA,ObjB,ObjC live
    class Free1,Free2,Free3 free
    class NewObj incoming
    class Result fail
```

### Dồn LOH thủ công: Con dao hai lưỡi

Nếu hệ thống có các đợt cấp phát lớn theo chu kỳ (ví dụ: batch job chạy lúc nửa đêm) và bạn thực sự cần dồn lại LOH ở đợt Full GC tiếp theo, .NET cung cấp cấu hình sau:

```csharp
// Chỉ yêu cầu dồn LOH MỘT LẦN ở đợt Gen 2 GC tiếp theo
GCSettings.LargeObjectHeapCompactionMode = GCLargeObjectHeapCompactionMode.CompactOnce;

```

**Trade-off cần cân nhắc:** Tuyệt đối **không** đặt dòng này kèm `GC.Collect()` trong đường xử lý HTTP request. Việc dồn LOH là tác vụ _blocking_ cực nặng — nó sẽ đóng băng các thread ứng dụng lâu hơn bình thường và gây timeout hàng loạt nếu thực thi vào giờ cao điểm. Giải pháp triệt để hơn là **tránh cấp phát vào LOH ngay từ đầu**.

---

## 5. Tối ưu thực chiến với `ArrayPool<T>` — và 3 cái bẫy chết người

Thay vì cấp phát mảng lớn liên tục cho mỗi request (ví dụ: đọc stream upload, xuất báo cáo, xử lý buffer mạng), bạn nên thuê bộ nhớ dùng lại từ `ArrayPool<T>.Shared`.

```csharp
using System.Buffers;

public async Task ProcessPayloadAsync(Stream inputStream, CancellationToken ct)
{
    const int requestedSize = 100_000; // > 85,000 bytes (sẽ rơi vào LOH nếu cấp phát mới)
    byte[] buffer = ArrayPool<byte>.Shared.Rent(requestedSize);

    try
    {
        int bytesRead = await inputStream.ReadAsync(buffer.AsMemory(0, requestedSize), ct);

        // CHỈ xử lý đúng phạm vi bytesRead, tuyệt đối không dùng buffer.Length
        ProcessChunk(buffer.AsSpan(0, bytesRead));
    }
    finally
    {
        // Luôn trả về pool trong khối finally
        ArrayPool<byte>.Shared.Return(buffer, clearArray: true);
    }
}

```

Đoạn code trên trông rất đơn giản, nhưng trên production, `ArrayPool<T>` ẩn chứa **3 cái bẫy** mà nếu không cẩn thận sẽ gây ra bug bảo mật hoặc hỏng dữ liệu cực kỳ khó lần vết:

1. **Bẫy 1 — `buffer.Length` lớn hơn kích thước bạn yêu cầu:**
   `ArrayPool<T>.Shared.Rent(100_000)` **không trả về mảng dài đúng 100,000 bytes**. Pool quản lý các bucket theo lũy thừa của 2, nên bạn sẽ nhận về mảng dài **131,072 bytes** ($2^{17}$). Nếu bạn truyền thẳng `buffer` vào serializer hoặc hàm ghi mạng mà dựa vào `buffer.Length`, bạn sẽ gửi kèm hơn 31 KB dữ liệu rác (hoặc dữ liệu thừa từ request trước) ra ngoài. **Luôn cắt slice bằng `Span<T>` / `Memory<T>` theo số byte thực tế.**
2. **Bẫy 2 — Trade-off của `clearArray`:**

- Đặt **`clearArray: true`** là **bắt buộc** khi buffer chứa dữ liệu nhạy cảm (PII, token, nội dung tài chính) để tránh rò rỉ dữ liệu giữa các user; hoặc khi `T` là **reference type** (nếu không xóa, mảng trong pool sẽ tiếp tục giữ tham chiếu tới các object cũ, ngăn GC thu hồi chúng → gây memory leak).
- Đặt **`clearArray: false`** chỉ an toàn khi dùng mảng kiểu giá trị thuần (như `byte[]`) không chứa thông tin nhạy cảm **và** bạn kiểm soát chặt chẽ chỉ số đọc/ghi. Đổi lại, bạn tiết kiệm được chi phí CPU cho thao tác `Array.Clear` trên các hot-path tốc độ cao.

3. **Bẫy 3 — Trả 2 lần hoặc dùng sau khi trả (_Use-after-return_):**

- Quên gọi `Return` không làm crash app, nhưng làm cạn bucket của pool khiến `ArrayPool` phải cấp phát mảng mới liên tục (mất sạch tác dụng tối ưu).
- Ngược lại, nếu giữ tham chiếu đến `buffer` sau khi đã `Return` (ví dụ: đẩy `buffer` vào một background task chạy song song), một request khác có thể thuê trúng chính mảng đó và ghi đè lên dữ liệu đang xử lý — tạo ra lỗi **data corruption** ma quái nhất trên production.

> **Gợi ý thực chiến:** Nếu bài toán của bạn là xử lý `MemoryStream` kích thước lớn (serialize JSON, tạo file PDF/Excel trả về client), đừng tự chế cơ chế pooling bằng `ArrayPool<byte>` thủ công. Hãy dùng thẳng thư viện **`Microsoft.IO.RecyclableMemoryStream`** — thư viện chính chủ từ Microsoft giúp chia nhỏ stream thành các block nằm dưới ngưỡng 85 KB để tránh hoàn toàn LOH.

---

## 6. Đừng đoán mò: Cách đo đạc GC & LOH trên Production

Nguyên tắc cốt lõi khi tối ưu hiệu năng là **đo trước, sửa sau**. Trước khi động vào cấu hình GC hay viết lại code với `ArrayPool`, hãy chạy bộ công cụ CLI chính chủ của .NET để xem bằng chứng thực tế:

```bash
# Theo dõi real-time các chỉ số sống còn của GC trên process đang chạy
dotnet-counters monitor --process-id <PID> \
  --counters System.Runtime[gc-heap-size,gen-0-gc-count,gen-1-gc-count,gen-2-gc-count,loh-size,time-in-gc]

```

**Các dấu hiệu cảnh báo đỏ cần chú ý:**

- `time-in-gc` (phần trăm thời gian CPU dành cho GC) vượt quá **5–10%** liên tục.
- `gen-2-gc-count` và `loh-size` tăng đều theo thời gian mà không giảm xuống sau khi tải hạ nhiệt.

Khi phát hiện `loh-size` phình bất thường, hãy chụp snapshot bộ nhớ nhẹ (không làm dừng app lâu như full memory dump) bằng `dotnet-gcdump`:

```bash
dotnet-gcdump collect --process-id <PID>

```

Mở file `.gcdump` thu được bằng Visual Studio hoặc PerfView để nhìn chính xác **kiểu dữ liệu nào và nhánh code nào** đang xả rác vào LOH.

![dotnet-counter-run](./img/gc-vs-loh/image.png)

---

## 7. Checklist rà soát nhanh trước khi đẩy lên Production

- [ ] Kiểm tra container RAM nhỏ (< 1–2 GB): Đã bật **DATAS** (.NET 8/9+), cấu hình `DOTNET_GCHeapHardLimitPercent` hoặc cân nhắc chuyển về Workstation GC chưa?
- [ ] Rà soát các endpoint đọc/ghi file, export báo cáo, serialize payload lớn: Có vô tình cấp phát `byte[]`, `string`, hay `MemoryStream` vượt ngưỡng **85,000 bytes** trong mỗi request không?
- [ ] Mọi chỗ dùng `ArrayPool<T>.Shared.Rent` đều có `try...finally` để `Return`, cắt slice theo độ dài thực tế thay vì `buffer.Length`, và cấu hình đúng `clearArray` chưa?
- [ ] Đã thiết lập cảnh báo (alert) cho `time-in-gc` và `gen-2-gc-count` trên hệ thống monitoring chưa?

---

### Tài liệu tham khảo (References)

1. Microsoft Learn — _Fundamentals of garbage collection_: [https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals)
2. Microsoft Learn — _Large object heap (LOH) on Windows & Linux_: [https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/large-object-heap](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/large-object-heap)
3. Microsoft Learn — _Workstation and server garbage collection_: [https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/workstation-server-gc](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/workstation-server-gc)
4. Microsoft Learn — _Dynamic adaptation to application sizes (DATAS)_: [https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/datas](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/datas)
5. Microsoft Learn — _`ArrayPool<T>` Class API Documentation_: [https://learn.microsoft.com/en-us/dotnet/api/system.buffers.arraypool-1](https://learn.microsoft.com/en-us/dotnet/api/system.buffers.arraypool-1)

---

_Ở **Phần 2/3**, chúng ta sẽ mổ xẻ một hiện tượng còn khó chịu hơn cả OOM: tại sao CPU server chỉ ở mức 10% nhưng toàn bộ API lại treo cứng — và cách bắt sống **ThreadPool Starvation** trong 5 phút bằng `dotnet-stack`._
