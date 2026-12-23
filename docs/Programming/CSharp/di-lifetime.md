# DI Lifetimes, Captive Dependency & Những Cái Bẫy Rò Rỉ Tài Nguyên Ngầm

> **TL;DR:** Dependency Injection (DI) trong .NET không chỉ là cơ chế "khởi tạo và truyền object" — nó còn là **người quản lý vòng đời bộ nhớ và tài nguyên (`IDisposable`)**. Chỉ một dòng đăng ký sai lifetime (như nhét `Scoped` vào `Singleton`) có thể tạo ra **Captive Dependency**, khiến `DbContext` crash ngẫu nhiên dưới tải cao hoặc làm rò rỉ dữ liệu giữa các user. Bài viết cuối cùng này đi sâu vào cơ chế tracking của DI Container, lý do phải dùng `CreateAsyncScope()` thay vì `CreateScope()`, và cái bẫy memory leak kinh điển của `Transient` + `IDisposable`.

_Đây là Bài 3 (phần cuối) trong series 3 phần về **.NET Core Internals thực chiến** dành cho kỹ sư backend. Bạn có thể xem lại [**Phần 1** (Garbage Collection & LOH)](./gc-vs-loh.md) và [**Phần 2** (`async/await` & ThreadPool Starvation).](./threadpool-starvation.md)_

---

## 1. 3 vòng đời DI trong .NET: Không chỉ là chuyện "new bao nhiêu lần"

Hầu hết lập trình viên .NET đều thuộc lòng định nghĩa 3 vòng đời của `Microsoft.Extensions.DependencyInjection`, nhưng điều thường bị bỏ qua lại nằm ở cột cuối cùng: **Ai là người giữ tham chiếu và khi nào `Dispose()` được gọi?**

| Vòng đời (Lifetime) | Quy tắc cấp phát                                                                | Nơi lưu tham chiếu (Tracking)                                            | Thời điểm gọi `Dispose()`                                    |
| ------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------ |
| **Transient**       | Tạo mới mỗi lần được yêu cầu (`resolve` / `inject`).                            | Scope đã resolve ra nó (hoặc Root Container nếu resolve từ `Singleton`). | Khi **Scope đó kết thúc** (hoặc khi tắt app nếu nằm ở Root). |
| **Scoped**          | 1 instance duy nhất dùng chung trong suốt 1 scope (mặc định là 1 HTTP request). | `IServiceScope` hiện tại.                                                | Ngay khi HTTP request (hoặc scope thủ công) kết thúc.        |
| **Singleton**       | 1 instance duy nhất cho toàn bộ ứng dụng.                                       | Root `IServiceProvider`.                                                 | Khi ứng dụng shutdown.                                       |

Điểm mấu chốt cần nhớ: **Bất kỳ service nào implement `IDisposable` hoặc `IAsyncDisposable` được tạo bởi DI Container đều sẽ bị DI Container giữ một tham chiếu (reference) trong danh sách nội bộ để chờ gọi `Dispose()`.** Chính cơ chế này là nguồn cơn của hai thảm họa production phổ biến nhất dưới đây.

---

## 2. Captive Dependency (Phụ thuộc bị giam giữ): Khi `DbContext` trở thành quả bom hẹn giờ

**Captive Dependency** xảy ra khi một service có **vòng đời DÀI hơn** giữ tham chiếu trực tiếp đến một service có **vòng đời NGẮN hơn**. Ví dụ kinh điển nhất: inject một `Scoped` service (như `AppDbContext` của EF Core) vào một `Singleton` service (hoặc một `BackgroundService`).

```csharp
// ANTI-PATTERN: Inject Scoped (AppDbContext) vào Singleton
public class ReportCacheService // Đăng ký là AddSingleton<ReportCacheService>()
{
    private readonly AppDbContext _dbContext; // Đăng ký mặc định là AddScoped

    public ReportCacheService(AppDbContext dbContext)
    {
        _dbContext = dbContext; // Bị "giam giữ" suốt vòng đời ứng dụng!
    }
}

```

**Chuyện gì xảy ra trên Production khi dính Captive Dependency?**

1. **Lẫn dữ liệu giữa các user (Data Leakage):** `AppDbContext` vốn chứa Change Tracker (lưu trạng thái các entity đã query). Khi bị giam trong `Singleton`, nó không bao giờ được dọn sau khi hết request. Request sau có thể đọc nhầm dữ liệu cũ hoặc dữ liệu của user khác còn sót lại trong tracker.
2. **Crash ứng dụng ngẫu nhiên dưới tải cao:** `DbContext` **không thread-safe**. Khi hai HTTP request cùng gọi vào `ReportCacheService` một lúc, cả hai sẽ dùng chung một instance `AppDbContext` và lập tức văng lỗi kinh điển:

   > `System.InvalidOperationException: A second operation was started on this context instance before a previous operation completed.`

3. **Memory Leak tích tụ:** Change Tracker của `DbContext` phình to dần theo từng giờ vì liên tục giữ tham chiếu tới hàng nghìn entity đã load mà không bao giờ bị giải phóng, đẩy toàn bộ chúng lên **Gen 2** (như đã phân tích ở Phần 1).

![alt text](./img/di-lifetime/image.png)

---

## 3. Cách xử lý chuẩn: `IServiceScopeFactory` và lý do phải dùng `CreateAsyncScope()`

Khi một `Singleton` hoặc `BackgroundService` (Worker) cần sử dụng một `Scoped` service như `AppDbContext`, giải pháp chuẩn là inject **`IServiceScopeFactory`**, tự mở một scope tạm, xử lý xong rồi đóng ngay lập tức.

Tuy nhiên, từ **.NET 6 trở đi**, đừng dùng `CreateScope()` theo thói quen cũ nữa — hãy dùng **`CreateAsyncScope()`**:

```csharp
public class OrderSyncWorker : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;

    public OrderSyncWorker(IServiceScopeFactory scopeFactory)
    {
        _scopeFactory = scopeFactory;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            // Dùng CreateAsyncScope() + await using để hỗ trợ IAsyncDisposable
            await using var scope = _scopeFactory.CreateAsyncScope();
            var dbContext = scope.ServiceProvider.GetRequiredService<AppDbContext>();

            await SyncPendingOrdersAsync(dbContext, stoppingToken);
            await Task.Delay(TimeSpan.FromMinutes(1), stoppingToken);
        }
    }
}

```

**Tại sao phải là `CreateAsyncScope()` thay vì `CreateScope()`?**

- Nhiều service hiện đại (bao gồm `DbContext` và các client kết nối mạng) implement **`IAsyncDisposable`** để đóng kết nối/flush buffer một cách bất đồng bộ.
- Nếu một service **chỉ** implement `IAsyncDisposable` (không implement `IDisposable`) mà bạn lại dùng `using var scope = _scopeFactory.CreateScope();` (dispose đồng bộ), .NET sẽ ném thẳng **`InvalidOperationException`** ngay lúc thoát khỏi khối `using`.
- Ngay cả khi service implement cả hai (như `DbContext`), `await using` với `CreateAsyncScope()` giúp giải phóng tài nguyên bất đồng bộ, tránh nguy cơ chặn thread (sync-over-async) trong `BackgroundService`.

_(Lưu ý thực chiến: Nếu bạn chỉ cần mở nhiều `DbContext` song song hoặc quản lý ngắn hạn trong một service mà không cần nguyên một DI scope lớn, EF Core có sẵn **`AddDbContextFactory<AppDbContext>()`** gọn nhẹ và rõ ràng hơn nhiều.)_

---

## 4. Cái bẫy thầm lặng: `Transient` + `IDisposable`

Nhiều người nghĩ rằng `Transient` là "dùng xong vứt luôn cho GC dọn". Điều này **chỉ đúng với các class thuần không implement `IDisposable`**. Nếu một `Transient` service có implement `IDisposable`, nó sẽ rơi vào 2 cái bẫy memory leak rất kín:

### Bẫy 1: Resolve từ Root Container (hoặc nằm trong `Singleton`)

Nếu bạn inject một `Transient` có `IDisposable` vào `Singleton`, hoặc gọi `app.Services.GetRequiredService<MyDisposableTransient>()` trực tiếp từ root container:

- DI Container buộc phải giữ tham chiếu đến instance đó trong **Root Scope** để chờ gọi `Dispose()` lúc tắt app.
- GC không thể thu hồi nó → **Memory Leak vĩnh viễn** cho đến khi restart server.

### Bẫy 2: Resolve hàng nghìn `Transient` trong vòng lặp của 1 HTTP Request

Giả sử trong một endpoint batch processing, bạn dùng `IServiceProvider` để resolve một `Transient` (có giữ tài nguyên nặng hoặc implement `IDisposable`) bên trong vòng lặp 10,000 phần tử:

- Toàn bộ 10,000 instance đó sẽ **bị giữ sống song song trong bộ nhớ** bởi HTTP Request Scope cho đến tận khi request trả về response.
- Hệ quả: RAM tăng dựng đứng, cạn kiệt file handle hoặc connection pool trước khi vòng lặp kịp chạy xong.

**Cách tránh:**

- Không đăng ký các đối tượng cần tạo/hủy liên tục trong vòng lặp là `Transient` `IDisposable` để DI quản lý. Hãy tự tạo bằng `new` kèm `using`, hoặc tách ra một **Factory** riêng để caller tự nắm quyền `Dispose()`.
- Với `HttpClient`, tuyệt đối không đăng ký `Transient` thủ công — luôn dùng **`IHttpClientFactory`** để tránh cạn kiệt socket (_Socket Exhaustion_).

---

## 5. Bật "lá chắn" mặc định: `ValidateScopes` & `ValidateOnBuild`

Tin vui là ASP.NET Core đã tích hợp sẵn cơ chế tự kiểm tra lỗi cấu hình DI, mặc định được bật ở môi trường **Development**:

```csharp
var builder = WebApplication.CreateBuilder(args);

// Bật tường minh nếu bạn muốn kiểm tra chặt ở cả Staging / CI pipeline
builder.Host.UseDefaultServiceProvider((context, options) =>
{
    var shouldValidate = context.HostingEnvironment.IsDevelopment()
                         || context.HostingEnvironment.IsStaging();

    // 1. Chặn lỗi Captive Dependency (Scoped bị inject vào Singleton)
    options.ValidateScopes = shouldValidate;

    // 2. Kiểm tra toàn bộ cây phụ thuộc ngay lúc khởi động app (fail-fast)
    // thay vì đợi đến lúc có user gọi đúng endpoint bị thiếu đăng ký DI mới crash
    options.ValidateOnBuild = shouldValidate;
});

```

**Trade-off và giới hạn cần biết:**

- **Trade-off khi bật `ValidateOnBuild` trên Production:** Nó làm tăng nhẹ thời gian khởi động (cold start) của ứng dụng vì DI Container phải duyệt qua toàn bộ service graph lúc boot. Nếu hệ thống của bạn không yêu cầu scale-to-zero cực nhanh (như Serverless), bật `ValidateOnBuild = true` ở Staging/CI (thậm chí Production) là một khoản đầu tư quá hời để đổi lấy sự an toàn _fail-fast_.
- **Giới hạn quan trọng:** `ValidateScopes` **chỉ bắt được lỗi `Scoped` nằm trong `Singleton`**. Nó **KHÔNG** cảnh báo nếu bạn inject một `Transient` vào `Singleton` (vì về mặt kỹ thuật DI cho phép điều này). Do đó, nếu `Transient` đó có trạng thái (stateful) hoặc implement `IDisposable`, nó vẫn sẽ trở thành một Captive Dependency ngầm mà bạn phải tự kiểm soát qua code review.

---

## 6. Checklist rà soát nhanh trước khi đẩy lên Production

- [ ] Đã bật `ValidateScopes = true` và `ValidateOnBuild = true` trong môi trường Development và Staging/CI chưa?
- [ ] Mọi `BackgroundService` và `Singleton` cần truy cập `DbContext` (hoặc service `Scoped`) đều đã dùng `IServiceScopeFactory.CreateAsyncScope()` với `await using` (hoặc `IDbContextFactory<T>`) chưa?
- [ ] Rà soát các service `Transient` implement `IDisposable`: Có cái nào bị inject vào `Singleton` hoặc bị resolve lặp đi lặp lại trong vòng lặp lớn không?
- [ ] Tuyệt đối không dùng Service Locator (`IServiceProvider.GetService`) rải rác trong business logic — chỉ dùng ở biên hệ thống (middleware, factory, background worker).

---

### Tài liệu tham khảo (References)

1. Microsoft Learn — _Dependency injection guidelines_: [https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)
2. Microsoft Learn — _Dependency injection in ASP.NET Core (Scope validation)_: [https://learn.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection)
3. Microsoft Learn — _Consume a scoped service in a background task_: [https://learn.microsoft.com/en-us/dotnet/core/extensions/scoped-service](https://learn.microsoft.com/en-us/dotnet/core/extensions/scoped-service)
4. Microsoft Learn — _Using a DbContext factory (`IDbContextFactory<T>`)_: [https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/#using-a-dbcontext-factory](https://www.google.com/search?q=https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/%23using-a-dbcontext-factory)

---

_Vậy là chúng ta đã đi trọn bộ series 3 phần về **.NET Core Internals thực chiến**: từ bộ nhớ (**GC & LOH**), luồng thực thi (**`async/await` & ThreadPool Starvation**) đến quản lý vòng đời tài nguyên (**DI Lifetimes & Captive Dependency**). Nắm chắc 3 trụ cột này và biết cách đo đạc bằng bộ công cụ `dotnet-counters`, `dotnet-stack`, `dotnet-gcdump`, bạn sẽ không còn phải "chữa cháy bằng cảm tính" mỗi khi hệ thống production gặp sự cố._
