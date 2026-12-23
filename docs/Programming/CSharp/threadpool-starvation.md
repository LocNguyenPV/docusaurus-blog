# Giải Mã `async/await`, "CPU Thấp Nhưng API Treo" & ThreadPool Starvation

> **TL;DR:** Một trong những sự cố gây bối rối nhất trên production của hệ thống ASP.NET Core là **CPU chỉ ở mức 5–15%, RAM bình thường, nhưng API lại timeout hàng loạt**. Thủ phạm thường không nằm ở phần cứng, mà ở **ThreadPool Starvation** do _sync-over-async_ (`.Result`, `.Wait()`) hoặc các khối đồng bộ ẩn trên hot-path. Bài viết này bóc tách cơ chế State Machine, lý do ASP.NET Core ít bị deadlock kiểu cũ nhưng lại cực dễ "chết đói" thread, và cách bắt sống thủ phạm trong 5 phút bằng `dotnet-counters` và `dotnet-stack`.

_Đây là Bài 2 trong series 3 phần về **.NET Core Internals thực chiến** dành cho kỹ sư backend. Bạn có thể xem lại [**Phần 1** về Garbage Collection & LOH](./gc-vs-loh.md), và đón đọc [**Phần 3** về DI Lifetimes & Captive Dependency.](./di-lifetime.md)_

---

## 1. Bản chất `async/await` dưới nắp ca-pô: Không tạo thread mới, chỉ trả thread về

Nhiều lập trình viên vẫn mang tư duy nhầm lẫn rằng từ khóa `async/await` tự động tạo thêm background thread để chạy song song. Thực tế hoàn toàn ngược lại: **`async/await` sinh ra để dùng ÍT thread hơn, không phải nhiều hơn.**

Khi bạn đánh dấu một phương thức là `async` và gọi `await` lên một tác vụ I/O (truy vấn SQL Server, gọi HTTP API ngoài, đọc/ghi disk), trình biên dịch C# (Roslyn) sẽ biến đổi toàn bộ phương thức đó thành một **State Machine** (một `struct` implement `IAsyncStateMachine`).

Luồng thực thi thực tế diễn ra như sau:

1. Worker thread từ .NET ThreadPool chạy code đến dòng `await`.
2. Nếu tác vụ I/O chưa hoàn tất, State Machine lưu lại trạng thái hiện tại, đăng ký một **callback (continuation)** rồi **trả worker thread đó về lại ThreadPool ngay lập tức** để phục vụ HTTP request khác.
3. Trong lúc chờ Database hoặc mạng phản hồi, **không có bất kỳ thread nào đứng chờ cả** (_"There is no thread"_). Hệ điều hành sẽ theo dõi I/O thông qua cơ chế cấp thấp: **IOCP** (_I/O Completion Ports_) trên Windows hoặc **`epoll`** trên Linux.
4. Khi I/O xong, OS bắn tín hiệu về .NET runtime. Phần việc còn lại (**continuation**) được đẩy vào hàng đợi của ThreadPool để **một worker thread rảnh bất kỳ** bốc lên chạy tiếp cho đến khi trả về HTTP response.

![thread-block](./img/threadpool-starvation/image.png)

---

## 2. Tách bạch ngữ cảnh: `SynchronizationContext`, Deadlock và Starvation

Một điểm rất dễ gây nhầm lẫn khi đọc tài liệu .NET cũ là câu nói: _"Gọi `.Result` hay `.Wait()` sẽ gây Deadlock"_. Câu này **chỉ đúng một nửa** nếu bạn không nói rõ môi trường chạy:

- **Trên WPF, WinForms hoặc ASP.NET Framework cũ:** Có tồn tại **`SynchronizationContext`**. Khi `await` hoàn tất, continuation bị ép phải quay về **đúng thread ban đầu** (ví dụ: UI thread). Nếu thread ban đầu đang bị khóa cứng bởi `.Result`, nó chờ Task xong, còn Task lại chờ thread đó rảnh để chạy continuation → **Deadlock 100%**.
- **Trên ASP.NET Core (.NET Core / .NET 8+):** Microsoft đã **loại bỏ hoàn toàn `SynchronizationContext`** để tối ưu hiệu năng. Continuation có thể chạy trên bất kỳ worker thread nào rảnh trong ThreadPool.

Do đó, trên ASP.NET Core, việc gọi `.Result` hay `.Wait()` thường **không gây Deadlock ngay lập tức ở môi trường Local** (nơi chỉ có vài request test). Nó tạo ra một cái bẫy nguy hiểm hơn nhiều: code vượt qua mọi bài test ở local, vượt qua cả staging tải nhẹ, rồi **sập hoàn toàn trên production** vì **ThreadPool Starvation**.

---

## 3. Tại sao CPU chỉ 10% mà API vẫn treo hàng chục giây?

Hãy hình dung một ứng dụng ASP.NET Core chạy trên container 4 vCPU. Khi khởi động, ThreadPool chỉ tạo sẵn một số lượng worker thread tối thiểu bằng số nhân CPU (tức **4 threads**).

Giả sử trong một endpoint có lưu lượng cao, ai đó vô tình viết đoạn code _sync-over-async_:

```csharp
// ANTI-PATTERN: Khóa cứng worker thread để chờ I/O
[HttpGet("orders/{id}")]
public IActionResult GetOrder(int id)
{
    // .Result, .Wait(), hoặc .GetAwaiter().GetResult() đều chặn thread hiện tại
    var order = _orderService.GetOrderByIdAsync(id).GetAwaiter().GetResult();
    return Ok(order);
}

```

Khi 50 request ập tới cùng lúc, chuỗi phản ứng dây chuyền xảy ra:

1. 4 request đầu tiên chiếm trọn 4 worker thread sẵn có và **khóa cứng chúng** để chờ SQL Server phản hồi.
2. Vì 4 thread này chỉ đứng chờ I/O chứ không tính toán gì, **CPU sử dụng cực thấp (5–15%)**.
3. 46 request còn lại rơi vào hàng đợi của ThreadPool (_ThreadPool Queue_).
4. Khi thấy hàng đợi bị tắc, ThreadPool kích hoạt thuật toán **Hill Climbing** để tự bơm thêm thread mới. **Vấn đề chết người nằm ở tốc độ:** cơ chế tiêm thread mới rất chậm (thường chỉ khoảng **1–2 thread/giây** để tránh tình trạng tạo quá nhiều thread gây _context switching_).
5. Nếu request mới tiếp tục đổ vào nhanh hơn tốc độ 1–2 thread/giây, hàng đợi phình to không kiểm soát. Độ trễ API (p95/p99) vọt từ 50ms lên 15–30 giây rồi kéo theo **HTTP 504 Gateway Timeout** hàng loạt, trong khi biểu đồ CPU vẫn phẳng lặng.

### Những "thủ phạm ẩn" ngoài `.Result` và `.Wait()`

Sync-over-async là nguyên nhân phổ biến nhất, nhưng không phải duy nhất. Trên production, ThreadPool Starvation còn thường xuyên đến từ:

- Dùng **`lock (_obj)`** hoặc **`SemaphoreSlim.Wait()`** (đồng bộ) bao quanh một đoạn code có thời gian chờ dài trên hot-path (hãy đổi sang `await _semaphore.WaitAsync(ct)`).
- Gọi thư viện bên thứ 3 (như Redis client cấu hình sai, SDK đồng bộ cũ, hoặc `Thread.Sleep`) trong luồng xử lý request.
- Lạm dụng **`Task.Run()`** trong ASP.NET Core để bọc tác vụ xử lý: bạn chỉ đang lấy một thread từ ThreadPool để đẩy việc sang... một thread khác cũng trong chính ThreadPool đó, vừa tốn thêm chi phí context switch vừa không giải quyết được tải.

---

## 4. `async/await` không phải thuốc tiên: Ranh giới I/O-bound và CPU-bound

Một sai lầm kiến trúc hay gặp ở cấp Mid-level là cố gắng "async hóa" mọi thứ với hy vọng tăng tốc hệ thống:

- **I/O-bound** (truy vấn DB, gọi REST/gRPC, đọc/ghi file, gửi message qua RabbitMQ/Kafka): `async/await` phát huy tối đa sức mạnh — giải phóng thread trong lúc chờ phần cứng/mạng, giúp một server 4 vCPU phục vụ hàng nghìn request đồng thời.
- **CPU-bound** (nén file, mã hóa nặng, tính toán ma trận, parse JSON khổng lồ): CPU đang chạy hết công suất 100%. `async/await` **không giảm được 1% CPU nào**. Nếu cần tách tác vụ CPU-bound nặng ra khỏi HTTP request để tránh nghẽn API, giải pháp đúng là đẩy job vào **Message Queue** (RabbitMQ, Hangfire, MassTransit) để một **Background Worker** riêng xử lý, thay vì dùng `Task.Run`.

---

## 5. Bắt sống ThreadPool Starvation trong 5 phút bằng .NET CLI

Đừng đoán mò bằng cách đọc từng file code khi production đang cháy. Hãy dùng bộ công cụ CLI chính chủ của .NET để chẩn đoán theo đúng 2 bước: **Xác nhận triệu chứng → Soi đúng dòng code**.

### Bước 1: Xác nhận Starvation bằng `dotnet-counters`

Chạy lệnh sau trực tiếp trên server/container đang gặp sự cố:

```bash
dotnet-counters monitor --process-id <PID> \
  --counters System.Runtime[cpu-usage,threadpool-thread-count,threadpool-queue-length,threadpool-completed-items-count]

```

**Dấu hiệu nhận diện chắc chắn 100% bị ThreadPool Starvation:**

- `cpu-usage` thấp (ví dụ: `< 20%`).
- `threadpool-queue-length` tăng vọt (hàng chục đến hàng trăm item đang kẹt trong hàng đợi).
- `threadpool-thread-count` leo thang đều đặn từng nấc 1–2 thread mỗi giây (dấu hiệu Hill Climbing đang gồng mình bơm thread).

### Bước 2: Tìm chính xác dòng code đang khóa thread bằng `dotnet-stack`

Khi đã xác nhận có starvation, chụp ngay call stack của toàn bộ các thread đang sống:

```bash
dotnet-stack report --process-id <PID> > stacks.txt

```

Mở `stacks.txt` và tìm các nhóm thread có call stack giống hệt nhau đang dừng ở những hàm chặn như:

- `System.Threading.Tasks.Task.InternalWait` (dấu hiệu của `.Result` / `.Wait()`)
- `System.Threading.Monitor.Enter` (dấu hiệu của `lock` contention)
- `System.Threading.SemaphoreSlim.Wait`

Nếu cần phân tích sâu hơn trên biểu đồ flame graph (để xem chính xác thời gian bị block ở đâu trong một khoảng thời gian tải cao), dùng thêm `dotnet-trace`:

```bash
dotnet-trace collect --process-id <PID> --duration 00:00:30

```

![dotnet-counter](./img/threadpool-starvation/image-1.png)

---

## 6. Checklist rà soát nhanh trước khi đẩy lên Production

- [ ] Quét toàn bộ codebase (hoặc bật Roslyn Analyzer như `VSTHRD002`) để loại bỏ triệt để `.Result`, `.Wait()`, `.GetAwaiter().GetResult()` trong luồng xử lý request.
- [ ] Thay thế `lock` và `SemaphoreSlim.Wait()` bằng `await _semaphore.WaitAsync(ct)` ở các đoạn code có gọi tác vụ bất đồng bộ hoặc có khả năng chờ lâu.
- [ ] Không dùng `Task.Run()` để bọc code bên trong ASP.NET Core Controller/Endpoint.
- [ ] Luôn truyền `CancellationToken` xuyên suốt từ Controller xuống Service và Database/HttpClient để giải phóng tài nguyên ngay khi client hủy request.
- [ ] Đã cài đặt alert cho metric `threadpool-queue-length` trên hệ thống observability (Prometheus/Grafana/Datadog) chưa?

---

### Tài liệu tham khảo (References)

1. Microsoft Learn — _Asynchronous programming with async and await_: [https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/)
2. Microsoft Learn — _ASP.NET Core Best Practices (Avoid synchronous blocking)_: [https://learn.microsoft.com/en-us/aspnet/core/fundamentals/best-practices](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/best-practices)
3. Microsoft Learn — _Diagnose thread pool exhaustion in .NET_: [https://learn.microsoft.com/en-us/dotnet/core/diagnostics/debug-threadpool-starvation](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/debug-threadpool-starvation)
4. Microsoft Learn — _Investigate performance counters (`dotnet-counters`)_: [https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-counters](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-counters)
5. Microsoft Learn — _Dump managed stacks (`dotnet-stack`)_: [https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-stack](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-stack)

---

_Ở **Phần 3/3** (phần cuối của series), chúng ta sẽ đi vào một lỗ hổng cực kỳ tinh vi ở tầng kiến trúc ứng dụng: **DI Lifetimes & Captive Dependency** — nơi một dòng đăng ký sai vòng đời có thể khiến `DbContext` crash ngẫu nhiên và làm rò rỉ dữ liệu giữa các user trên production._
