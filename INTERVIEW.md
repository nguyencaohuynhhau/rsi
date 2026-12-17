# Câu hỏi phỏng vấn: Backend .NET + Oracle

Bám theo JD và lấy demo trong repo này làm ví dụ. Câu trả lời viết ngắn để nói được trong 1–2 phút, không phải để đọc thuộc.

**Nếu ít thời gian, ôn theo thứ tự:** phần 1 (demo), 2 (Oracle), 3 (C#/EF Core), 5 (phân tán), 16 (sự cố thực tế, dành cho vị trí senior). JD ghi "chuyên sâu" duy nhất ở Oracle, nên phần này dễ bị hỏi kỹ nhất.

- [1. Hỏi về demo](#1-hỏi-về-demo)
- [2. Oracle và PL/SQL](#2-oracle-và-plsql)
- [3. C#, async, EF Core, LINQ](#3-c-async-ef-core-linq)
- [4. REST API và thiết kế code](#4-rest-api-và-thiết-kế-code)
- [5. Microservices và event-driven](#5-microservices-và-event-driven)
- [6. SQL Server](#6-sql-server)
- [7. Angular](#7-angular)
- [8. Docker, Kubernetes, CI/CD, Azure](#8-docker-kubernetes-cicd-azure)
- [9. AI](#9-ai)
- [10. Câu hỏi kinh nghiệm](#10-câu-hỏi-kinh-nghiệm)
- [11. Bài tập viết tay](#11-bài-tập-viết-tay)
- [12. Câu nên hỏi lại](#12-câu-nên-hỏi-lại)
- [13. So sánh EF Core: SQL Server và Oracle](#13-so-sánh-ef-core-sql-server-và-oracle)
- [14. So sánh cú pháp: T-SQL và PL/SQL](#14-so-sánh-cú-pháp-t-sql-và-plsql)
- [15. Kế hoạch chuyển GoFoodBeverage sang Oracle](#15-kế-hoạch-chuyển-gofoodbeverage-sang-oracle)
- [16. Sự cố thực tế và cách senior xử lý](#16-sự-cố-thực-tế-và-cách-senior-xử-lý)
- [17. Bài thiết kế hệ thống](#17-bài-thiết-kế-hệ-thống)

---

## 1. Hỏi về demo

### 1.1. Giới thiệu dự án trong một phút

API gọi món cho quán FnB, viết bằng .NET 10 Minimal API, EF Core và Oracle, chạy bằng Docker Compose. CRUD đi qua EF Core. Riêng đặt món gọi stored procedure `PLACE_ORDER`, vì bước này phải tạo đơn, trừ kho và tính tiền trong cùng một transaction. Đã thử 30 đơn đồng thời cho món còn 10 phần: đúng 10 đơn thành công, tồn kho về 0.

### 1.2. Vì sao đặt món dùng stored procedure, còn lại dùng EF Core?

- Đặt món có nhiều câu lệnh phụ thuộc nhau. Gom vào procedure thì chỉ tốn một round-trip và giữ row lock ngắn hơn.
- Phần còn lại là CRUD, EF Core dễ đọc và dễ refactor hơn.
- **Đánh đổi:** logic trong PL/SQL khó unit test, khó debug từ C# và gắn chặt với Oracle. Nếu nghiệp vụ phức tạp dần (khuyến mãi, combo), nên đưa logic về C#, chỉ giữ phần trừ kho ở database.

### 1.3. Làm sao tránh bán quá số tồn khi nhiều người đặt cùng lúc?

Kiểm tra và trừ kho trong cùng một câu lệnh:

```sql
UPDATE menu_item SET stock = stock - l.quantity
WHERE id = l.item_id AND stock >= l.quantity
```

Đơn thứ hai phải chờ row lock của đơn thứ nhất. Khi được chạy tiếp, Oracle đánh giá lại điều kiện trên giá trị mới. Nếu không đủ hàng, `SQL%ROWCOUNT = 0` và procedure báo lỗi.

Cách sai thường gặp là `SELECT stock` rồi mới `UPDATE`: hai đơn cùng đọc thấy còn 1 và cùng trừ. `CHECK (stock >= 0)` trong bảng là lớp chặn cuối. Đã thử cách sai với 20 lượt cộng đồng thời: kết quả chỉ được 4, còn cập nhật trong một câu lệnh được đủ 20.

Trước câu `UPDATE`, procedure mở một cursor `FOR UPDATE WAIT 5` để không chờ lock quá 5 giây. Hết hạn thì API trả 503, lý do ở phần 16.1.

### 1.4. Vì sao vòng lặp có `ORDER BY item_id`?

Để tránh deadlock. Nếu đơn A khóa món 1 rồi món 2, còn đơn B khóa món 2 rồi món 1, hai bên chờ nhau. Mọi đơn khóa theo cùng thứ tự thì vòng chờ không hình thành.

### 1.5. Procedure lỗi giữa chừng thì dữ liệu ra sao?

`RAISE_APPLICATION_ERROR` không bị bắt trong procedure nên cả lời gọi thất bại. Oracle tự rollback mọi thay đổi của lời gọi đó (statement-level rollback), gồm cả dòng `orders` đã insert. Procedure không tự `COMMIT`, quyền quyết định transaction thuộc về bên gọi.

### 1.6. Vì sao lưu `unit_price` trong `order_line`?

Giá menu thay đổi theo thời gian, còn đơn cũ phải giữ giá lúc bán. Đây là dữ liệu lịch sử, không phải dư thừa do thiếu chuẩn hóa.

### 1.7. Bấm thanh toán hai lần thì sao?

Câu `UPDATE` có điều kiện `status = 'NEW'`, nên chỉ request đầu cập nhật được một dòng. Request sau cập nhật 0 dòng và nhận 409.

### 1.8. Demo còn thiếu gì nếu đưa lên production?

Nên chủ động nêu, đây là câu để thể hiện kinh nghiệm:

- **Idempotency cho `POST /orders`:** client timeout rồi retry sẽ tạo hai đơn. Cần `Idempotency-Key` kèm unique constraint.
- Xác thực, phân quyền và quản lý secret. Hiện mật khẩu nằm trong `docker-compose.yml`.
- Migration có phiên bản. Hiện `init.sql` chỉ chạy một lần khi volume trống.
- Log có cấu trúc, metrics, tracing và health check cho API.
- Phân trang cho `GET /menu`.
- `createdAt` là UTC nhưng JSON không có hậu tố `Z`, frontend dễ hiểu nhầm múi giờ.

### 1.9. Một món bán rất chạy làm nghẽn thì xử lý thế nào?

Mọi đơn đều tranh row lock của cùng một dòng. Đi từ rẻ đến đắt:

1. Giữ transaction ngắn nhất có thể, không gọi HTTP khi đang giữ lock.
2. Chia tồn kho của món thành nhiều dòng (bucket) để giảm tranh chấp.
3. Giữ chỗ trên Redis bằng thao tác atomic rồi ghi Oracle bất đồng bộ. Nhanh hơn nhưng phải xử lý đối soát khi hai bên lệch nhau.

---

## 2. Oracle và PL/SQL

### 2.1. Procedure, function và package khác nhau thế nào?

- **Procedure** thực hiện hành động, trả kết quả qua tham số `OUT`.
- **Function** trả về một giá trị, có thể gọi trong SQL nếu không gây side effect.
- **Package** gom procedure, function, kiểu và hằng số. Tách spec và body nên sửa body không làm invalid các object phụ thuộc vào spec. Dự án lớn nên dùng package thay vì nhiều procedure rời.

### 2.2. Câu query chạy chậm, xử lý từ đâu?

1. Xác định đúng câu chậm: AWR/ASH (cần license Diagnostics Pack) hoặc `V$SQL`.
2. Lấy plan **thực tế**, không chỉ plan ước lượng:

   ```sql
   SELECT /*+ GATHER_PLAN_STATISTICS */ ... ;
   SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(format => 'ALLSTATS LAST'));
   ```

3. So `E-Rows` (ước lượng) với `A-Rows` (thực tế). Lệch nhiều thường do statistics cũ, dữ liệu phân bố lệch hoặc các cột tương quan nhau.
4. Sửa theo nguyên nhân: cập nhật statistics, viết lại câu lệnh, thêm index. Hint là lựa chọn cuối.
5. Đo lại bằng buffer gets, không chỉ bằng thời gian chạy, vì lần hai có thể nhanh nhờ cache.

### 2.3. Có index mà Oracle vẫn full table scan, vì sao?

- Bảng nhỏ hoặc câu lệnh lấy phần lớn số dòng: full scan rẻ hơn thật.
- Bọc cột trong hàm: `TRUNC(created_at) = :d`. Nên viết `created_at >= :d AND created_at < :d + 1`, hoặc tạo function-based index.
- Ép kiểu ngầm: so cột `VARCHAR2` với số thì Oracle chuyển cột sang số, index mất tác dụng.
- `LIKE '%abc'`, hoặc `IS NULL` trên index một cột (B-tree không lưu dòng có mọi cột index đều NULL).
- Statistics cũ.

Demo có ví dụ thật: `SELECT * FROM order_line WHERE menu_item_id = 1` vẫn full scan dù có `ix_order_line_item`, do bảng chỉ có vài chục dòng.

### 2.4. Thứ tự cột trong composite index có quan trọng không?

Có. Primary key `(order_id, menu_item_id)` phục vụ tốt khi lọc theo `order_id`, nhưng gần như không giúp khi chỉ lọc theo `menu_item_id`. Vì vậy demo có thêm index riêng cho `menu_item_id`. Nguyên tắc: cột lọc bằng dấu `=` đứng trước, cột lọc theo khoảng đứng sau.

Index cho foreign key còn một lý do nữa: thiếu nó, xóa dòng cha hoặc sửa khóa của dòng cha có thể khóa cả bảng con.

### 2.5. Bind variable là gì, vì sao quan trọng?

Là truyền giá trị qua tham số (`:id`) thay vì nối chuỗi. Có hai lợi ích: chống SQL injection, và Oracle dùng lại được plan thay vì hard parse mỗi lần, đỡ tốn CPU và shared pool. EF Core mặc định tham số hóa biến trong LINQ.

Mặt trái: với dữ liệu phân bố lệch, một plan không hợp cho mọi giá trị. Oracle có adaptive cursor sharing để giảm vấn đề này.

### 2.6. Đọc có chặn ghi trong Oracle không?

Không. Oracle dùng MVCC: người đọc lấy phiên bản cũ từ undo, nên đọc không chặn ghi và ghi không chặn đọc. Ghi chỉ chặn ghi trên cùng dòng.

Mức mặc định là `READ COMMITTED`, nhất quán theo từng câu lệnh. `SERIALIZABLE` nhất quán theo cả transaction và có thể báo `ORA-08177`. Oracle không có dirty read. Query chạy quá lâu có thể gặp `ORA-01555: snapshot too old` khi undo đã bị ghi đè.

### 2.7. Xử lý một triệu dòng trong PL/SQL thế nào?

Ưu tiên một câu SQL duy nhất (`UPDATE`, `MERGE`, `INSERT ... SELECT`). Nếu buộc phải xử lý từng dòng thì dùng `BULK COLLECT` với `LIMIT` và `FORALL` để giảm context switch giữa PL/SQL và SQL:

```sql
DECLARE
  CURSOR c IS SELECT id FROM menu_item;
  TYPE t_ids IS TABLE OF menu_item.id%TYPE;
  v_ids t_ids;
BEGIN
  OPEN c;
  LOOP
    FETCH c BULK COLLECT INTO v_ids LIMIT 1000;
    FORALL i IN 1 .. v_ids.COUNT
      UPDATE menu_item SET price = price * 1.1 WHERE id = v_ids(i);
    EXIT WHEN v_ids.COUNT < 1000;
  END LOOP;
  CLOSE c;
END;
```

`LIMIT` giữ cho bộ nhớ PGA không phình. Ví dụ này chỉ minh họa cú pháp, thực tế một câu `UPDATE` là đủ.

### 2.8. Vì sao `WHEN OTHERS THEN NULL` nguy hiểm?

Nó nuốt mọi lỗi: bên gọi tưởng thành công trong khi dữ liệu sai hoặc thiếu. Chỉ bắt lỗi xử lý được. Nếu cần ghi log, hãy ghi rồi `RAISE` lại. Log nên nằm trong procedure có `PRAGMA AUTONOMOUS_TRANSACTION` để không mất khi transaction chính rollback.

### 2.9. Lỗi mutating table (`ORA-04091`) là gì?

Row-level trigger đọc hoặc sửa chính bảng đang thay đổi. Cách xử lý là dùng compound trigger: gom dữ liệu ở phần row, xử lý ở phần `AFTER STATEMENT`. Tốt hơn nữa là đưa logic ra khỏi trigger, vì trigger khó nhìn thấy khi đọc code.

### 2.10. Khi nào dùng partitioning?

Khi bảng rất lớn và query thường lọc theo partition key, ví dụ bảng đơn hàng chia theo tháng. Lợi ích là partition pruning và xóa dữ liệu cũ bằng `DROP PARTITION` thay cho `DELETE`. Nếu query không lọc theo partition key thì partition không giúp gì, thậm chí làm local index chậm hơn. Trên Enterprise Edition, đây là option phải mua license riêng.

### 2.11. Những điểm dễ nhầm khi từ SQL Server sang Oracle?

- Chuỗi rỗng `''` là `NULL`.
- DDL tự commit, kể cả phần DML chưa commit trước đó.
- DML không tự commit trong SQL Developer, nhưng tự commit qua ADO.NET nếu không mở transaction.
- Tên không đặt trong nháy kép được lưu thành chữ hoa. Vì vậy `Data.cs` ánh xạ tường minh `[Table("MENU_ITEM")]`.
- ODP.NET thuần mặc định bind tham số theo **vị trí**, muốn theo tên phải đặt `BindByName = true`.

### 2.12. Câu `WHERE (:p IS NULL OR store_id = :p)` có vấn đề gì?

Đây là mẫu "tham số tùy chọn" rất phổ biến, có cả trong các procedure của GoFoodBeverage. Một plan phải dùng chung cho mọi tổ hợp tham số.

Oracle bản mới đỡ hơn nhiều người nghĩ: optimizer có thể tách điều kiện `OR` thành hai nhánh. Đo trên Oracle 26ai, bảng 300.000 dòng, query có hai tham số tùy chọn là `store_id` và `code` (cả hai đều có index):

| Lần gọi | Nhánh được chạy | Buffer |
|---|---|---|
| Chỉ truyền `store_id` (lần đầu, plan được tạo theo lần này) | Index range scan | khoảng 600 |
| Chỉ truyền `code` (dùng lại plan) | Full table scan | 7.756 |

Nghĩa là query nhanh với tổ hợp này và chậm với tổ hợp khác, rất khó đoán khi test. Cách sửa: ghép điều kiện bằng LINQ (`if (storeId != null) query = query.Where(...)`) để mỗi tổ hợp có câu SQL riêng. Trong PL/SQL thì dùng SQL động với bind variable.

### 2.13. Có nên `COMMIT` bên trong procedure không?

Thường là không. Bên gọi có thể đang mở transaction bao nhiều bước, `COMMIT` bên trong sẽ chốt luôn phần chưa xong của họ và không rollback được nữa. Ngoại lệ hợp lý là batch job tự quản lý transaction theo lô, hoặc procedure ghi log chạy `AUTONOMOUS_TRANSACTION`.

### 2.14. Nhiều index có hại gì?

Mỗi `INSERT` hoặc `DELETE` phải cập nhật mọi index, sinh thêm redo, undo và tranh chấp. Trước khi thêm, xem index cũ có mở rộng được không. Trước khi xóa, đặt index ở chế độ `INVISIBLE` một thời gian: optimizer không dùng nữa nhưng có thể bật lại ngay nếu có query chậm đi.

### 2.15. `ORA-01000: maximum open cursors exceeded` do đâu?

Ứng dụng mở cursor mà không đóng: quên dispose `OracleDataReader`, `OracleCommand` hoặc `OracleRefCursor`, thường nằm trong vòng lặp hoặc nhánh exception. Tìm bằng `V$OPEN_CURSOR` xem câu SQL nào lặp nhiều nhất theo session. Sửa bằng `using`. Tăng `open_cursors` chỉ làm lỗi xuất hiện muộn hơn.

### 2.16. Quản lý và kiểm thử PL/SQL thế nào?

Source nằm trong Git, deploy qua pipeline bằng `CREATE OR REPLACE`, không sửa trực tiếp trên production. Sau deploy phải kiểm tra `USER_ERRORS` và object `INVALID`, vì procedure lỗi biên dịch vẫn được tạo. Test bằng utPLSQL hoặc integration test từ C# chạy trên Oracle container.

---

## 3. C#, async, EF Core, LINQ

### 3.1. `async/await` hoạt động thế nào? Nó có làm request nhanh hơn không?

Khi gặp `await` trên I/O chưa xong, method trả thread về thread pool. Khi I/O xong, phần còn lại chạy tiếp, có thể trên thread khác. Một request không nhanh hơn, nhưng server phục vụ được nhiều request hơn với cùng số thread. Với việc nặng CPU, `async` không giúp gì.

### 3.2. Vì sao không nên dùng `.Result` hoặc `.Wait()`?

Nó chặn thread trong lúc chờ. Trên ASP.NET (.NET Framework) hoặc WPF còn có thể deadlock, vì continuation cần `SynchronizationContext` mà thread đang bị chặn giữ. ASP.NET Core không có context này nên không deadlock kiểu đó, nhưng vẫn gây thread pool starvation khi tải cao.

Câu hỏi nối tiếp: `ConfigureAwait(false)` cần trong thư viện dùng chung, và không có tác dụng thực tế trong code ASP.NET Core.

### 3.3. `CancellationToken` dùng để làm gì?

Dừng công việc khi client ngắt kết nối hoặc hết thời gian chờ. Demo truyền `ct` xuống tận EF Core. Lưu ý: hủy phía client không đảm bảo thao tác ghi chưa xảy ra, nên các API ghi vẫn cần idempotency.

### 3.4. `IEnumerable` và `IQueryable` khác nhau thế nào?

`IQueryable` giữ expression tree để dịch sang SQL, lọc ngay tại database. `IEnumerable` chạy trong bộ nhớ. Gọi `AsEnumerable()` hoặc `ToList()` trước `Where` sẽ kéo cả bảng về ứng dụng. Cả hai đều deferred execution: query chỉ chạy khi được duyệt.

### 3.5. N+1 là gì, xử lý thế nào?

Lấy N đơn bằng một query rồi mỗi đơn thêm một query lấy chi tiết. Cách xử lý: `Include`, hoặc tốt hơn là `Select` đúng các cột cần như `GET /orders/{id}` trong demo. Phát hiện bằng log SQL của EF Core.

`Include` nhiều collection cùng lúc gây cartesian explosion, khi đó cân nhắc `AsSplitQuery()`. Đánh đổi là nhiều round-trip và có thể thiếu nhất quán giữa các query.

### 3.6. `AsNoTracking` dùng khi nào?

Khi chỉ đọc entity: bỏ change tracking nên tốn ít bộ nhớ và CPU hơn. Nếu `Select` ra DTO không chứa entity thì EF Core vốn không track, không cần thêm.

### 3.7. `ExecuteUpdateAsync` khác `SaveChangesAsync` thế nào?

`ExecuteUpdateAsync` sinh thẳng câu `UPDATE ... WHERE`, không tải entity, hợp với cập nhật hàng loạt hoặc cập nhật có điều kiện như API thanh toán. Nó chạy ngay, bỏ qua change tracker và interceptor của `SaveChanges`, nên entity đang được track có thể bị cũ.

### 3.8. Xử lý concurrency trong EF Core?

- **Optimistic:** đánh dấu concurrency token. EF thêm giá trị cũ vào `WHERE`, không khớp thì ném `DbUpdateConcurrencyException`. Hợp khi ít xung đột.
- **Pessimistic:** `SELECT ... FOR UPDATE`, hợp khi xung đột nhiều và transaction ngắn.
- **Update có điều kiện** như demo: đơn giản nhất cho trừ kho và chuyển trạng thái.

### 3.9. Transient, Scoped, Singleton?

Lần lượt: tạo mới mỗi lần resolve, một instance mỗi request, một instance cho cả ứng dụng. `DbContext` là Scoped vì không thread-safe. Lỗi kinh điển là captive dependency: Singleton giữ một Scoped service. Trong background service, dùng `IServiceScopeFactory` để tạo scope.

### 3.10. GC hoạt động ra sao? Tìm memory leak thế nào?

GC chia gen 0, 1, 2, vì đa số object chết trẻ; object từ 85.000 byte vào Large Object Heap. Leak trong .NET thường là object vẫn còn được tham chiếu: static collection, event chưa hủy đăng ký, cache không giới hạn. Cách tìm: theo dõi bằng `dotnet-counters`, lấy hai bản `dotnet-gcdump` cách nhau rồi so loại object nào tăng.

### 3.11. Chuyển hệ thống .NET Framework sang .NET 8+ thế nào?

Không viết lại một lần. Đặt reverse proxy (YARP) phía trước rồi chuyển dần từng endpoint (strangler fig). Thư viện dùng chung đưa về `netstandard2.0` để cả hai bên dùng được. Điểm cần rà trước: `System.Web`, WCF phía server, Web Forms, `HttpContext.Current` và các gói NuGet đã ngừng hỗ trợ.

### 3.12. `async void` và fire-and-forget nguy hiểm thế nào?

Exception trong `async void` không bắt được ở nơi gọi và có thể làm sập process. Với `_ = SendEmailAsync()` trong controller, lỗi bị nuốt, scoped service như `DbContext` có thể đã bị dispose, và việc đang chạy sẽ mất khi pod restart. Việc cần chắc chắn chạy thì đưa vào queue hoặc outbox, có `BackgroundService` xử lý.

### 3.13. Vì sao không `new HttpClient()` mỗi lần gọi?

Mỗi instance giữ connection pool riêng, dispose xong socket còn ở trạng thái `TIME_WAIT`, tải cao sẽ cạn port. Ngược lại, một instance sống mãi có thể không nhận thay đổi DNS. `IHttpClientFactory` giải quyết cả hai; hoặc dùng `SocketsHttpHandler` với `PooledConnectionLifetime`.

### 3.14. Hai lần `SaveChangesAsync` trong một nghiệp vụ, cần chú ý gì?

Mỗi lần là một transaction riêng, nên lỗi ở lần hai để lại dữ liệu dở dang. Cần bọc bằng `BeginTransactionAsync`, hoặc tốt hơn là gom về một lần `SaveChanges`. Nếu có bật retry (`EnableRetryOnFailure` của SQL Server), phải chạy cả khối trong `CreateExecutionStrategy().ExecuteAsync(...)`, nếu không EF ném `InvalidOperationException`.

### 3.15. `DbContext` pooling là gì, có rủi ro gì?

`AddDbContextPool` dùng lại instance để giảm chi phí khởi tạo, khác với connection pool của driver. Rủi ro là trạng thái tự thêm vào context (ví dụ `TenantId`) không được EF reset, dẫn đến rò dữ liệu giữa các request. Chỉ nên dùng khi đo thấy việc tạo context tốn đáng kể.

### 3.16. Xuất file Excel một triệu dòng mà không hết bộ nhớ?

Không `ToListAsync()`. Đọc bằng `AsNoTracking().AsAsyncEnumerable()` và ghi thẳng ra stream từng dòng. File lớn thì chạy nền, lưu lên storage rồi trả link tải, để request không bị timeout.

---

## 4. REST API và thiết kế code

### 4.1. Chọn status code thế nào?

| Tình huống | Mã |
|---|---|
| Tạo thành công, kèm header `Location` | 201 |
| Thành công, không có nội dung trả về | 204 |
| Dữ liệu đầu vào sai | 400 |
| Chưa xác thực / không đủ quyền | 401 / 403 |
| Không tìm thấy | 404 |
| Xung đột trạng thái (hết hàng, đã thanh toán) | 409 |
| Vượt giới hạn gọi | 429 |

Lỗi trả theo chuẩn Problem Details. Không để lộ stack trace hay câu SQL.

### 4.2. Method nào idempotent?

`GET`, `PUT`, `DELETE` là idempotent theo định nghĩa; `POST` thì không. Muốn retry `POST` an toàn, client gửi `Idempotency-Key`, server lưu key cùng kết quả trong chính transaction tạo đơn và đặt unique constraint cho key.

### 4.3. API chậm thì tối ưu ra sao?

Đo trước: xem trace để biết thời gian nằm ở database, gọi ngoài hay CPU. Thường gặp theo thứ tự: query thiếu index hoặc N+1, trả quá nhiều dữ liệu, gọi tuần tự những việc có thể song song, thiếu cache. Theo dõi p95/p99, không chỉ trung bình.

Phân trang sâu: `OFFSET 100000` vẫn phải đọc qua các dòng bị bỏ. Keyset pagination (`WHERE id > :last ORDER BY id`) ổn định hơn. Đo trên bảng 300.000 dòng, lấy 20 dòng sau vị trí 250.000: `OFFSET` đọc 469 buffer, keyset đọc 2.

### 4.4. Giải thích SOLID bằng ví dụ

- **S:** tách tính giá khỏi việc gửi hóa đơn.
- **O:** thêm cách thanh toán bằng class mới, không sửa chuỗi `if`.
- **L:** class con không được ném `NotSupportedException` cho method mà class cha cam kết hỗ trợ.
- **I:** chia interface lớn thành các interface nhỏ theo bên sử dụng.
- **D:** nghiệp vụ phụ thuộc `IPaymentGateway`, không phụ thuộc SDK của một nhà cung cấp.

### 4.5. Clean Architecture là gì? Vì sao demo không dùng?

Dependency hướng vào trong: Domain không biết gì về EF Core hay HTTP, Infrastructure cài đặt interface do lớp trong định nghĩa. Lợi ích là test nghiệp vụ không cần database và dễ thay hạ tầng.

Demo chỉ có 5 endpoint, gần như không có logic trong C#, nên chia bốn project chỉ thêm boilerplate. Nên tách khi có quy tắc nghiệp vụ đáng test riêng hoặc nhiều người cùng làm.

### 4.6. Có cần Repository khi đã dùng EF Core không?

`DbSet` đã là repository, `DbContext` đã là unit of work. Generic repository bọc ngoài thường chỉ che mất `Include` và projection. Repository theo aggregate có ích khi áp dụng DDD hoặc khi query phức tạp cần một chỗ đặt tên rõ ràng.

### 4.7. Design pattern nào hay dùng?

Nên chọn 2–3 pattern từng dùng thật. Gợi ý: **Strategy** (nhiều cách tính giá hoặc thanh toán), **Decorator** (thêm cache, log quanh service), **Factory** (chọn implementation theo cấu hình), **Outbox** (phần 5.3).

### 4.8. Thay đổi API mà không làm hỏng client cũ?

Thêm trường là an toàn, còn xóa, đổi tên hoặc đổi kiểu là breaking change. Khi buộc phải phá vỡ thì mở version mới, chạy song song, đo lượng gọi vào version cũ và báo ngày ngừng. App mobile cần thời gian dài hơn web, vì người dùng không cập nhật ngay.

### 4.9. Đã có JWT, API vẫn có thể bị lộ dữ liệu thế nào?

Lỗi hay gặp nhất là chỉ kiểm tra "đã đăng nhập" mà không kiểm tra "có quyền với bản ghi này": đổi `/orders/101` thành `/orders/102` là xem được đơn của người khác (IDOR). Mọi query phải lọc theo chủ sở hữu hoặc `StoreId` lấy từ token, không lấy từ body. Nên có test riêng: user A gọi vào dữ liệu của user B phải nhận 404 hoặc 403.

JWT cũng không tự thu hồi được, nên access token để ngắn hạn, kèm refresh token có xoay vòng.

### 4.10. Phân bổ test thế nào cho hợp lý?

Unit test cho quy tắc nghiệp vụ, integration test với database thật bằng Testcontainers cho query và transaction, vài test end-to-end cho luồng ra tiền. Không dùng EF `InMemory` để kiểm tra query: nó không có transaction, constraint hay SQL thật.

### 4.11. Review code thì nhìn gì trước?

Theo thứ tự: có đúng yêu cầu không, dữ liệu có thể sai hoặc lộ không, chạy đồng thời thì sao, lỗi giữa chừng thì sao, có test cho nhánh rủi ro không. Định dạng và đặt tên để công cụ lo. Góp ý nên nói rõ cái nào bắt buộc sửa, cái nào là gợi ý.

---

## 5. Microservices và event-driven

### 5.1. Khi nào nên tách microservices?

Khi các phần cần deploy độc lập, scale khác nhau hoặc do nhiều team sở hữu. Đổi lại là lỗi mạng, eventual consistency và vận hành phức tạp hơn. Team nhỏ nên bắt đầu bằng modular monolith. Mỗi service sở hữu dữ liệu riêng; dùng chung database thì thành distributed monolith.

### 5.2. Nếu tách demo thành microservices thì làm thế nào?

Ordering và Inventory, mỗi bên một schema riêng. `PLACE_ORDER` không còn bao được cả hai trong một transaction, nên dùng saga:

1. Ordering tạo đơn `PENDING`, phát `OrderCreated`.
2. Inventory trừ kho, phát `StockReserved` hoặc `StockRejected`.
3. Ordering chuyển đơn sang `CONFIRMED` hoặc `CANCELLED`.

Nếu bước sau thất bại, chạy thao tác bù (hoàn kho). Cần nói rõ cái giá: khách thấy trạng thái "đang xử lý" thay vì có kết quả ngay.

### 5.3. Outbox pattern giải quyết gì?

Vấn đề dual write: ghi database xong nhưng gửi message thất bại, hoặc ngược lại. Outbox ghi event vào một bảng trong **cùng transaction** với dữ liệu nghiệp vụ, một tiến trình riêng đọc bảng và gửi đi. Message có thể gửi trùng nên consumer phải idempotent.

### 5.4. Làm consumer idempotent thế nào?

Lưu `MessageId` đã xử lý vào bảng có unique constraint, trong cùng transaction với thay đổi nghiệp vụ. Nhận trùng thì bỏ qua và ack. Trong thực tế thường là at-least-once cộng với idempotency; "exactly once" chỉ đúng trong phạm vi hẹp, ví dụ nội bộ Kafka.

### 5.5. RabbitMQ và Kafka, chọn cái nào?

| | RabbitMQ | Kafka |
|---|---|---|
| Mô hình | Message broker, queue | Log phân tán, chia partition |
| Sau khi xử lý | Ack thì xóa (queue thường) | Giữ theo retention, đọc lại được |
| Thứ tự | Theo queue, mất khi có nhiều consumer | Trong một partition |
| Hợp với | Giao việc, routing linh hoạt | Luồng sự kiện lớn, nhiều bên cùng đọc |

Kafka: muốn giữ thứ tự theo đơn thì dùng `orderId` làm key. Số consumer hữu ích trong một group không vượt quá số partition.

### 5.6. Message xử lý lỗi mãi thì sao?

Phân biệt lỗi tạm thời (retry có exponential backoff và jitter) với lỗi vĩnh viễn (đưa thẳng vào dead-letter queue). DLQ phải có cảnh báo và quy trình xử lý lại, nếu không nó chỉ là nơi giấu lỗi.

### 5.7. Service phụ thuộc bị chậm, làm sao để không sập dây chuyền?

Timeout trước tiên, rồi retry có giới hạn cho thao tác idempotent, circuit breaker để ngừng gọi khi lỗi nhiều, và bulkhead để cô lập tài nguyên. Trong .NET dùng `Microsoft.Extensions.Http.Resilience` (dựa trên Polly). Retry ở nhiều tầng sẽ nhân số request lên, chỉ nên retry ở một tầng.

### 5.8. Redis: cache thế nào cho đúng?

Phổ biến nhất là cache-aside: đọc cache, không có thì đọc database rồi ghi vào cache kèm TTL; khi cập nhật thì xóa key.

- **Stampede:** key nóng hết hạn, hàng loạt request cùng vào database. `HybridCache` của .NET gộp các request trùng key trong cùng một instance.
- **Hết hạn đồng loạt:** thêm độ lệch ngẫu nhiên vào TTL.
- Với demo, menu hợp để cache. Số tồn lúc đặt món thì phải lấy từ database.

### 5.9. CAP theorem nói gì?

Khi mạng bị phân mảnh, hệ thống phải chọn giữa consistency và availability. Trừ kho và thanh toán thường ưu tiên consistency; xem menu có thể chấp nhận dữ liệu cũ vài giây.

### 5.10. Tìm lỗi đi qua nhiều service thế nào?

Distributed tracing bằng OpenTelemetry, truyền `traceparent` qua cả HTTP lẫn message, log có cấu trúc gắn `TraceId`. Từ một request lỗi lần ra được toàn bộ chuỗi gọi.

### 5.11. Đổi cấu trúc event mà consumer cũ vẫn chạy?

Chỉ thêm trường tùy chọn, consumer bỏ qua trường lạ. Thay đổi phá vỡ thì phát event version mới song song với version cũ cho đến khi mọi consumer chuyển xong. Với Kafka, schema registry chặn thay đổi không tương thích ngay từ CI.

### 5.12. Saga kiểu choreography hay orchestration?

**Choreography:** các service tự phản ứng theo event, ít phụ thuộc nhưng khó biết đơn đang ở bước nào khi luồng dài. **Orchestration:** một nơi điều phối và giữ trạng thái, dễ theo dõi và xử lý timeout. Từ khoảng ba, bốn bước trở lên nên chọn orchestration.

### 5.13. Distributed lock bằng Redis có an toàn không?

Đủ tốt để tránh làm trùng việc, không đủ để bảo vệ tính đúng đắn. Process có thể bị GC pause quá TTL, lock hết hạn, process khác vào, rồi cả hai cùng ghi. Nếu dữ liệu sai là nghiêm trọng, chốt chặn cuối phải nằm ở database: unique constraint, update có điều kiện hoặc fencing token.

### 5.14. Kafka consumer xử lý trùng liên tục, do đâu?

Thường do xử lý một lô lâu hơn `max.poll.interval.ms`: broker coi consumer đã chết, rebalance, partition sang consumer khác và đọc lại từ offset chưa commit. Sửa bằng cách giảm kích thước lô, tách việc chậm, tăng giới hạn hợp lý và luôn giữ consumer idempotent.

---

## 6. SQL Server

### 6.1. Khác biệt chính so với Oracle?

| | SQL Server | Oracle |
|---|---|---|
| Đọc và ghi đồng thời | Mặc định đọc có thể bị ghi chặn, trừ khi bật RCSI | MVCC sẵn |
| Tổ chức bảng | Primary key mặc định là clustered index | Mặc định heap, có index-organized table |
| Chuỗi rỗng | Khác `NULL` | Là `NULL` |
| DDL trong transaction | Phần lớn rollback được | Tự commit |
| Ngôn ngữ thủ tục | T-SQL | PL/SQL, có package |

Azure SQL Database bật RCSI mặc định.

### 6.2. Clustered và nonclustered index?

Clustered index quyết định cách lưu chính dữ liệu của bảng nên mỗi bảng chỉ có một. Nonclustered index là cấu trúc riêng, trỏ về dòng dữ liệu. Thiếu cột thì phải key lookup; thêm cột bằng `INCLUDE` để thành covering index.

### 6.3. `NOLOCK` có nên dùng không?

Hạn chế. Nó cho phép đọc dữ liệu chưa commit, còn có thể đọc sót hoặc đọc trùng dòng. Nếu vấn đề là đọc bị chặn, cân nhắc bật RCSI.

### 6.4. Parameter sniffing là gì?

Plan được tạo theo giá trị tham số đầu tiên rồi dùng lại cho giá trị khác có phân bố rất khác. Dấu hiệu: cùng một procedure lúc nhanh lúc chậm. Cách xử lý: `OPTION (RECOMPILE)` cho câu ít chạy, `OPTIMIZE FOR`, sửa index, hoặc ép plan bằng Query Store.

### 6.5. Tìm nguyên nhân chậm hoặc bị chặn trên SQL Server?

- Đang bị chặn: `sys.dm_exec_requests` xem `blocking_session_id`, hoặc `sp_WhoIsActive`.
- Plan bị thay đổi: Query Store so plan cũ với plan mới, có thể ép lại plan tốt.
- Deadlock: deadlock graph trong Extended Events session `system_health`, có sẵn mà không cần bật trước.

### 6.6. Temp table hay table variable?

Bảng tạm `#t` có statistics và thêm index được, hợp với nhiều dòng. Table variable `@t` nhẹ, hợp với ít dòng, và không bị rollback theo transaction. Với nhiều dòng, table variable dễ khiến optimizer ước lượng sai, dù từ SQL Server 2019 đã cải thiện.

---

## 7. Angular

### 7.1. Component giao tiếp với nhau thế nào?

Cha xuống con qua input, con lên cha qua output, các component xa nhau dùng service chung. Dữ liệu dùng toàn ứng dụng mới cần đến store như NgRx.

### 7.2. Observable khác Promise thế nào?

Observable có thể phát nhiều giá trị, thường chỉ chạy khi được subscribe và hủy được. Promise trả một giá trị và chạy ngay. Ô tìm kiếm là ví dụ điển hình: `debounceTime` kết hợp `switchMap` để hủy request cũ.

### 7.3. Tránh rò rỉ subscription thế nào?

Ưu tiên `async` pipe, hoặc `takeUntilDestroyed()`. Interceptor dùng để gắn token và xử lý lỗi chung cho mọi request.

### 7.4. Frontend báo lỗi CORS thì kiểm tra gì?

CORS do trình duyệt áp dụng, nên gọi bằng Postman vẫn chạy. Kiểm tra origin có khớp chính xác không (scheme, host, port), preflight `OPTIONS` có bị middleware xác thực chặn không. Không thể dùng `*` cùng với credentials. Cũng nên xem API có đang trả 500 không, vì response lỗi thiếu header CORS sẽ hiện thành lỗi CORS.

### 7.5. Danh sách lớn làm trang giật, xử lý thế nào?

`ChangeDetectionStrategy.OnPush` hoặc signals để giảm số lần kiểm tra, `track` trong `@for` (hoặc `trackBy`) để không vẽ lại cả danh sách, virtual scroll khi có hàng nghìn dòng. Trước hết nên hỏi lại: API có cần trả nhiều dòng như vậy không?

### 7.6. Token hết hạn, năm request cùng nhận 401 thì sao?

Interceptor chỉ được gọi refresh **một lần**, bốn request còn lại chờ rồi gửi lại với token mới. Nếu mỗi request tự refresh, refresh token xoay vòng sẽ bị coi là dùng lại và người dùng bị đăng xuất.

---

## 8. Docker, Kubernetes, CI/CD, Azure

### 8.1. Vì sao Dockerfile chia nhiều stage?

Stage build dùng SDK, stage cuối chỉ chứa runtime nên image nhỏ và ít bề mặt tấn công hơn. File `.csproj` được copy và restore trước để tận dụng layer cache: sửa code không phải tải lại NuGet. Container chạy bằng user không phải root.

### 8.2. `depends_on` có đủ để API chờ Oracle không?

Dạng đơn giản chỉ chờ container **khởi động**, không chờ database sẵn sàng. Demo dùng `condition: service_healthy` và healthcheck truy vấn thẳng dữ liệu mẫu.

Tình huống thật khi làm demo: lần chạy đầu tiên Oracle mất khoảng 3 phút để mở database, vượt thời gian chờ ban đầu nên Compose báo unhealthy và API không khởi động. Đọc timestamp trong log thấy nguyên nhân, tăng `start_period` là xong.

### 8.3. Liveness và readiness probe?

Liveness thất bại thì container bị restart. Readiness thất bại thì pod ngừng nhận traffic. Không nên kiểm tra database trong liveness: database lỗi sẽ khiến mọi pod restart liên tục mà không giải quyết gì.

### 8.4. Pipeline CI/CD gồm những gì?

Build, test, quét lỗ hổng dependency và image, push image gắn tag theo commit SHA, deploy staging, smoke test, rồi lên production bằng rolling, blue-green hoặc canary. Cùng một image đi qua mọi môi trường, chỉ khác cấu hình.

### 8.5. Đổi schema mà không downtime thế nào?

Expand/contract: thêm cột mới cho phép NULL, deploy code ghi cả hai cột, backfill theo lô, chuyển sang đọc cột mới, cuối cùng mới xóa cột cũ. Trong lúc rolling, code cũ và code mới cùng chạy nên schema phải tương thích với cả hai.

### 8.6. Đưa hệ thống này lên Azure thì dùng gì?

Container Apps cho API (hoặc AKS nếu cần kiểm soát sâu), Key Vault kết hợp Managed Identity cho secret, Service Bus cho message, Application Insights cho giám sát. Oracle có thể chạy qua Oracle Database@Azure hoặc tự quản lý trên VM.

### 8.7. Scale API từ 3 lên 20 pod thì Oracle sập, vì sao?

Mỗi pod có connection pool riêng, mặc định `Max Pool Size=100`, nên 20 pod có thể mở tới 2.000 kết nối. Database của demo chỉ cho `processes = 200`. Phải tính: số pod tối đa × pool size < giới hạn của database, trừ phần cho job và quản trị. Pool nhỏ hơn thường cho thông lượng tốt hơn vì ít tranh chấp.

### 8.8. Vì sao mỗi lần deploy lại có vài request lỗi 502?

Pod bị tắt khi còn request đang xử lý, hoặc load balancer chưa kịp ngừng gửi traffic. Cần readiness probe đúng, `preStop` chờ vài giây, và ứng dụng xử lý `SIGTERM`: ngừng nhận việc mới, hoàn tất việc đang làm trong `terminationGracePeriodSeconds`.

### 8.9. CPU trung bình thấp mà p99 vẫn cao trên Kubernetes?

Có thể do CPU throttling: pod chạm `limits.cpu` trong khoảng rất ngắn và bị dừng, biểu đồ trung bình theo phút không thấy. Xem `container_cpu_cfs_throttled_periods_total`. Tăng hoặc bỏ CPU limit, nhưng giữ `requests`; memory limit thì nên giữ.

---

## 9. AI

### 9.1. Dùng công cụ AI khi lập trình thế nào?

Câu này JD yêu cầu trực tiếp, nên kể quy trình thật. Những điểm nên có:

- Giao việc có phạm vi rõ và có cách kiểm chứng (test, build, smoke test).
- Đọc diff như review code của đồng nghiệp, chịu trách nhiệm với phần đã merge.
- Không đưa secret hay dữ liệu khách hàng vào công cụ chưa được công ty cho phép.
- Nêu được một lần AI sai và cách phát hiện.

Nếu demo này được viết với sự hỗ trợ của AI, hãy nói thẳng và giải thích được từng quyết định trong code.

### 9.2. RAG là gì?

Tìm các đoạn tài liệu liên quan rồi đưa vào prompt để LLM trả lời dựa trên đó. Luồng: chia đoạn, tạo embedding, lưu vào vector store, tìm kiếm, xếp hạng lại, sinh câu trả lời kèm nguồn. Hợp với dữ liệu riêng hoặc hay thay đổi. Chất lượng thường hỏng ở bước tìm kiếm, nên cần đánh giá bước này tách khỏi bước sinh.

Oracle từ bản 23ai có kiểu `VECTOR`, nên có thể lưu embedding ngay trong database.

### 9.3. AI Agent khác chatbot thế nào? Rủi ro là gì?

Agent tự chọn và gọi tool theo nhiều bước để đạt mục tiêu. Rủi ro chính là prompt injection và quyền quá rộng. Cách giảm: cấp quyền tối thiểu cho từng tool, validate tham số ở phía server, yêu cầu người duyệt với thao tác không hoàn tác được, giới hạn số bước và chi phí, ghi log mọi lần gọi tool.

### 9.4. AI sinh ra một câu SQL hoặc procedure, kiểm tra gì trước khi merge?

Chạy trên dữ liệu đủ lớn và xem plan, thử với `NULL`, chuỗi rỗng và danh sách rỗng, kiểm tra hai session chạy đồng thời. AI hay trộn cú pháp T-SQL với PL/SQL và bỏ qua khác biệt `'' = NULL` (xem phần 13.8).

### 9.5. Đánh giá một hệ thống RAG thế nào?

Dựng bộ câu hỏi có đáp án và tài liệu nguồn đúng. Đo riêng hai phần: bước tìm kiếm có lấy được đúng tài liệu không (recall@k), bước trả lời có bám vào tài liệu không. Chạy lại bộ này mỗi khi đổi model, prompt hoặc cách chia đoạn. Tài liệu phải được lọc theo quyền của người hỏi **trước khi** đưa vào prompt.

---

## 10. Câu hỏi kinh nghiệm

Phần này phải là chuyện thật của bạn. Chuẩn bị mỗi câu theo khung **bối cảnh → việc bạn làm → kết quả có số liệu → bài học**.

| Câu hỏi | Người phỏng vấn muốn biết | Chuẩn bị của bạn |
|---|---|---|
| Query hoặc API chậm nhất từng tối ưu? | Có đo trước và sau không | |
| Sự cố production nghiêm trọng nhất? | Cách khoanh vùng, có ngăn tái diễn không | |
| Lần bất đồng về giải pháp kỹ thuật? | Tranh luận bằng dữ liệu hay cảm tính | |
| Quyết định kỹ thuật bạn thấy hối tiếc? | Có tự nhìn lại không | |
| Làm việc với codebase cũ thế nào? | Cải thiện từng bước hay đòi viết lại | |
| Yêu cầu mơ hồ thì xử lý ra sao? | Biết hỏi và chốt phạm vi | |
| Hướng dẫn một người ít kinh nghiệm hơn thế nào? | Giúp họ tự làm được, không làm thay | |
| Bị ép deadline không đủ để làm đúng? | Đưa ra phương án cắt phạm vi, nói rõ rủi ro | |
| Lần bạn nói "không" với một yêu cầu? | Có lý do và có phương án thay thế | |

Nếu chưa dùng công nghệ nào, hãy nói thẳng, kèm thứ tương đương đã làm và cách bạn sẽ học. Bịa kinh nghiệm thường lộ ở câu hỏi nối tiếp thứ hai.

---

## 11. Bài tập viết tay

Các câu SQL dưới đây chạy được trên database của demo.

### 11.1. Top 3 món bán chạy nhất, tính cả món đồng hạng

```sql
SELECT name, sold
FROM (
  SELECT m.name, SUM(l.quantity) AS sold,
         DENSE_RANK() OVER (ORDER BY SUM(l.quantity) DESC) AS rnk
  FROM order_line l
  JOIN menu_item m ON m.id = l.menu_item_id
  GROUP BY m.id, m.name
)
WHERE rnk <= 3
ORDER BY sold DESC;
```

Hay bị hỏi tiếp: `ROW_NUMBER` không có đồng hạng, `RANK` nhảy số sau đồng hạng, `DENSE_RANK` không nhảy số.

### 11.2. Doanh thu theo ngày và lũy kế

```sql
SELECT TRUNC(created_at) AS ngay,
       SUM(total) AS doanh_thu,
       SUM(SUM(total)) OVER (ORDER BY TRUNC(created_at)) AS luy_ke
FROM orders
WHERE status = 'PAID'
GROUP BY TRUNC(created_at)
ORDER BY ngay;
```

Điểm cộng: nhận ra `created_at` là UTC, nên báo cáo theo ngày Việt Nam phải cộng 7 giờ trước khi `TRUNC`.

### 11.3. Món chưa từng được bán

```sql
SELECT m.id, m.name
FROM menu_item m
WHERE NOT EXISTS (SELECT 1 FROM order_line l WHERE l.menu_item_id = m.id);
```

Vì sao không dùng `NOT IN`? Nếu subquery trả về một giá trị `NULL`, `NOT IN` không trả về dòng nào.

### 11.4. Bài 11.1 bằng LINQ (bỏ phần đồng hạng)

```csharp
var top = await db.Orders
    .SelectMany(o => o.Lines)
    .GroupBy(l => new { l.MenuItemId, l.MenuItem.Name })
    .Select(g => new { g.Key.Name, Sold = g.Sum(l => l.Quantity) })
    .OrderByDescending(x => x.Sold)
    .Take(3)
    .ToListAsync(ct);
```

### 11.5. Gọi nhiều API song song nhưng giới hạn số lượng

```csharp
var results = new ConcurrentBag<string>();
await Parallel.ForEachAsync(urls,
    new ParallelOptions { MaxDegreeOfParallelism = 5, CancellationToken = ct },
    async (url, token) => results.Add(await http.GetStringAsync(url, token)));
```

Vì sao không dùng thẳng `Task.WhenAll` cho 10.000 URL? Nó mở tất cả cùng lúc, dễ làm cạn kết nối và đánh sập service đích. Không dùng chung một `DbContext` trong các nhánh song song vì nó không thread-safe.

---

## 12. Câu nên hỏi lại

- Oracle và SQL Server đang chia vai trò thế nào? Nghiệp vụ nằm nhiều ở PL/SQL hay C#?
- Hệ thống còn bao nhiêu phần chạy .NET Framework, có kế hoạch chuyển đổi không?
- Các service giao tiếp chủ yếu bằng HTTP hay message broker?
- Một thay đổi đi từ merge đến production mất bao lâu?
- Team dùng công cụ AI nào, có quy định gì về dữ liệu?
- Sau ba tháng đầu, thế nào là làm tốt ở vị trí này?

---

## 13. So sánh EF Core: SQL Server và Oracle

Ví dụ SQL Server lấy từ dự án **GoFoodBeverage** (EF Core 7, 202 `DbSet`, 14 stored procedure). Phía Oracle đã chạy thử bằng `Oracle.EntityFrameworkCore` 10.23 trên database của demo. SQL của cả hai provider là SQL thật do EF Core 10 sinh ra từ cùng một model (phía SQL Server chỉ sinh câu lệnh, không chạy).

**Tóm tắt để trả lời trong 30 giây:** LINQ và cách khai báo quan hệ gần như giữ nguyên. Khác biệt nằm ở kiểu dữ liệu, tên object, chuỗi rỗng, GUID, so sánh chữ hoa/thường và mọi chỗ viết SQL thuần. Nguy hiểm nhất là những chỗ **không báo lỗi mà ra kết quả sai**, xem [13.8](#138-những-chỗ-sai-mà-không-báo-lỗi).

### 13.1. Đăng ký provider

| | SQL Server | Oracle |
|---|---|---|
| Package | `Microsoft.EntityFrameworkCore.SqlServer` | `Oracle.EntityFrameworkCore` |
| Driver | `Microsoft.Data.SqlClient` | `Oracle.ManagedDataAccess.Core` |
| Đăng ký | `o.UseSqlServer(cs)` | `o.UseOracle(cs)` |
| Connection string | `Server=.;Database=GoFood;User Id=..;Password=..` | `User Id=..;Password=..;Data Source=host:1521/FREEPDB1` |
| Chọn phiên bản database | `UseCompatibilityLevel(150)` | `UseOracleSQLCompatibility(OracleSQLCompatibility.DatabaseVersion19)` |
| Retry khi lỗi tạm thời | Có sẵn `EnableRetryOnFailure()` | Không có sẵn, phải tự viết rồi gắn qua `ExecutionStrategy(...)` |
| Nơi chứa bảng | Database, rồi schema `dbo` | Schema, chính là user đăng nhập |

```csharp
// GoFoodBeverage (SQL Server)
options.UseSqlServer(connectionString, sql => sql.AddRowNumberSupport());

// Oracle, khi database là 19c
options.UseOracle(connectionString, ora =>
    ora.UseOracleSQLCompatibility(OracleSQLCompatibility.DatabaseVersion19));
```

`AddRowNumberSupport()` đến từ gói `Thinktecture.EntityFrameworkCore.SqlServer`, chỉ dành cho SQL Server.

### 13.2. Ánh xạ kiểu dữ liệu

Cột hai và ba là kiểu mà provider tự chọn khi không khai báo `TypeName`.

| C# | SQL Server | Oracle | Lưu ý khi dùng Oracle |
|---|---|---|---|
| `Guid` | `uniqueidentifier` | `RAW(16)` | Thứ tự byte và thứ tự sắp xếp khác, xem 13.4 |
| `string` | `nvarchar(max)` | `NVARCHAR2(2000)` | **Bị giới hạn 2000 ký tự** |
| `string` + `[MaxLength(255)]` | `nvarchar(255)` | `NVARCHAR2(255)` | |
| `string` + `[MaxLength(4000)]` | `nvarchar(4000)` | `NCLOB` | Không `DISTINCT`, không `ORDER BY` được |
| `string` + `[Unicode(false)]`, 50 | `varchar(50)` | `VARCHAR2(50)` | |
| `bool` | `bit` | `BOOLEAN` (23ai trở lên), `NUMBER(1)` (19c) | |
| `int` / `long` | `int` / `bigint` | `NUMBER(10)` / `NUMBER(19)` | |
| `decimal` + `[Precision(18,2)]` | `decimal(18,2)` | `DECIMAL(18,2)` | |
| `double` | `float` | `BINARY_DOUBLE` | |
| `DateTime` | `datetime2` | `TIMESTAMP(7)` | `DATE` của Oracle có cả giờ, phút, giây |
| `DateTimeOffset` | `datetimeoffset` | `TIMESTAMP(7) WITH TIME ZONE` | |
| `DateOnly` | `date` | `NVARCHAR2(10)` | Nên khai báo `TypeName = "DATE"` và test lại |
| `TimeSpan` | `time` | `INTERVAL DAY(8) TO SECOND(7)` | |
| `byte[]` | `varbinary(max)` | `RAW(2000)` | File hoặc ảnh phải khai báo `BLOB` |
| `enum` | `int` | `NUMBER(10)` | |

Trong GoFoodBeverage, **231 trên 487** thuộc tính `string` không khai báo độ dài, ví dụ `Order.RestoreData` chứa toàn bộ dữ liệu liên quan của đơn. Trên SQL Server chúng là `nvarchar(max)`. Chuyển nguyên sang Oracle, chuỗi 2001 ký tự sẽ báo `ORA-12899: value too large for column`.

### 13.3. Khai báo entity

Nhiều annotation của GoFoodBeverage ghi thẳng kiểu của SQL Server:

```csharp
[Column(TypeName = "nvarchar(100)")]   // Oracle: ORA-03060, kiểu NVARCHAR không hợp lệ
[Column(TypeName = "ntext")]           // Oracle: ORA-00902, kiểu không tồn tại
[Column(TypeName = "varchar"), MaxLength(50)] // Oracle chấp nhận, EF ghép thành varchar(50)
```

Nên khai báo theo ý nghĩa, để provider tự chọn kiểu:

```csharp
[MaxLength(100)]                  public string Name { get; set; }  // nvarchar(100) | NVARCHAR2(100)
[Unicode(false), MaxLength(50)]   public string Code { get; set; }  // varchar(50)   | VARCHAR2(50)
[Precision(18, 2)]                public decimal Price { get; set; }
```

Phần còn lại:

| Khai báo | SQL Server | Oracle |
|---|---|---|
| `[Table("Product")]` | `[Product]` | `"Product"`, phân biệt hoa thường |
| `[DatabaseGenerated(Identity)]` trên `int` | `IDENTITY` | `GENERATED BY DEFAULT ON NULL AS IDENTITY` |
| Tự gán giá trị cho cột identity | Lỗi, trừ khi bật `IDENTITY_INSERT` | Chấp nhận, sau này có thể trùng với giá trị tự sinh |
| Default từ sequence | `HasDefaultValueSql("NEXT VALUE FOR ProductPrice_Code_SEQ")` | `HasDefaultValueSql("\"ProductPrice_Code_SEQ\".NEXTVAL")` |
| Default thời gian UTC | `GETUTCDATE()` | `SYS_EXTRACT_UTC(SYSTIMESTAMP)` |
| Concurrency token | `[Timestamp] byte[]` thành `rowversion` | Không có `rowversion`. Dùng `[ConcurrencyCheck] int Version` rồi tự tăng |
| Index có điều kiện | `HasFilter("[IsDeleted] = 0")` | Không có filtered index, thay bằng function-based index |
| Query filter `!x.IsDeleted` | `[IsDeleted] = CAST(0 AS bit)` | `NOT ("IsDeleted" <> False)` |
| Entity không khóa cho kết quả procedure | `HasNoKey().ToView(null)` | Giống nhau |

**Tên bảng và cột.** EF luôn đặt tên trong nháy kép, nên bảng `"Product"` trên Oracle **không** truy cập được bằng `SELECT * FROM Product` (Oracle hiểu là `PRODUCT` và báo `ORA-00942`). Có hai lựa chọn:

- Giữ PascalCase: ít sửa code, nhưng mọi SQL thuần phải viết nháy kép.
- Đổi sang `UPPER_SNAKE_CASE`: SQL thuần gọn, hợp quy ước Oracle. Demo trong repo này chọn cách đó.

### 13.4. GUID: khác biệt dễ gây lỗi nhất

`BaseEntity` của GoFoodBeverage sinh khóa bằng `SequentialGuidValueGenerator`. Có ba vấn đề khi sang Oracle:

1. **Thứ tự byte.** ODP.NET lưu theo `Guid.ToByteArray()`, vốn đảo các byte ở nửa đầu. `af1957ee-67f1-4021-...` nằm trong Oracle là `EE5719AFF1672140...`. Nhìn bằng SQL Developer sẽ không khớp với giá trị trong log của API.
2. **Mất tính tuần tự.** Bộ sinh này đặt phần tăng dần ở 8 byte cuối, đúng chỗ SQL Server so sánh trước. Oracle so `RAW` từ byte đầu tiên, vốn ngẫu nhiên, nên index của primary key bị chèn rải rác.
3. **So sánh với chuỗi luôn sai.** `WHERE "Id" = '<guid có gạch nối>'` trả về 0 dòng, **không báo lỗi**.

Với hệ thống viết mới, có thể xử lý (1) và (2) bằng UUID v7 lưu theo big-endian:

```csharp
public Guid Id { get; set; } = Guid.CreateVersion7();

protected override void ConfigureConventions(ModelConfigurationBuilder b) =>
    b.Properties<Guid>().HaveConversion<BigEndianGuid>().HaveColumnType("RAW(16)");

public class BigEndianGuid() : ValueConverter<Guid, byte[]>(
    g => g.ToByteArray(true), b => new Guid(b, true));
```

Chỉ dùng `CreateVersion7()` mà không có converter là chưa đủ, vì `ToByteArray()` vẫn đảo phần timestamp.

### 13.5. LINQ và SQL sinh ra

| LINQ | SQL Server | Oracle |
|---|---|---|
| `Skip(20).Take(10)` | `OFFSET @p ROWS FETCH NEXT @p0 ROWS ONLY` | `OFFSET :p ROWS FETCH NEXT :p0 ROWS ONLY` |
| `Take(5)` | `SELECT TOP(@p)` | `FETCH FIRST :p ROWS ONLY` |
| `x.IsActive` | `[IsActive] = CAST(1 AS bit)` | `"IsActive" <> False` (19c: `<> 0`) |
| `Name.Contains(key)` | `LIKE @key ESCAPE N'\'` | `LIKE :key ESCAPE '\'` |
| `Name == ""` | `[Name] = N''` | `"Name" IS NULL` |
| `A + "-" + B` | `[A] + N'-' + ...` | `"A" \|\| N'-' \|\| ...` |
| `CreatedTime.Date == d` | `CONVERT(date, [CreatedTime]) = @d` | `TRUNC("CreatedTime") = :d` |
| `CreatedTime.AddDays(7)` | `DATEADD(day, ...)` | `+ NUMTODSINTERVAL(..., 'DAY')` |
| `DateTime.UtcNow` trong query | `GETUTCDATE()` | `CAST(SYSTIMESTAMP AS TIMESTAMP(7))`, **không đổi sang UTC** |
| `string.Join` trong `GroupBy` | `STRING_AGG`, gộp tại database | Kéo từng dòng về, gộp trong bộ nhớ |
| `ids.Contains(x.Id)`, 2 phần tử | `IN (@ids1, @ids2)` | `IN (:ids1, :ids2)` |
| `EF.Functions.DateDiffDay` | `DATEDIFF(day, ...)` | Hàm riêng của SQL Server, không dịch được |
| `Any()`, `Include`, `AsSplitQuery`, `GroupBy` + `Sum` | Giống nhau về cấu trúc | Giống nhau về cấu trúc |

Điểm cần nhớ:

- `.Date ==` bọc cột trong hàm. GoFoodBeverage có khoảng 38 dòng so sánh theo `.Date` (gồm cả chỗ chạy trong bộ nhớ). Trên Oracle, `TRUNC(cột)` không dùng được index thường, nên đổi sang so sánh khoảng `>= d && < d.AddDays(1)`.
- EF Core 7 ghép giá trị của `Contains` thẳng vào câu SQL, EF Core 10 dùng tham số. Nâng EF cũng làm đổi SQL, nên cần đo riêng với việc đổi database.

### 13.6. Tìm kiếm không phân biệt hoa thường và dấu

Collation mặc định thường gặp của SQL Server là `CI` (không phân biệt hoa thường), còn Oracle mặc định phân biệt. Với dữ liệu có "Cà phê", `Name == "CÀ PHÊ"` trên Oracle không ra dòng nào.

```csharp
// GoFoodBeverage, GetBlogsRequest.cs
EF.Functions.Collate(blog.Title, "Latin1_General_CI_AI").Contains(key)

// Oracle: tên collation trên báo ORA-12746, thay bằng
EF.Functions.Collate(blog.Title, "BINARY_AI").Contains(key)
```

`BINARY_AI` bỏ qua cả hoa thường lẫn dấu, và coi `Đ` như `D`: tìm "ca phe" ra "Cà phê sữa đá", tìm "den" ra "CÀ PHÊ ĐEN". `BINARY_CI` chỉ bỏ qua hoa thường.

### 13.7. Ghi dữ liệu, SQL thuần và stored procedure

**`SaveChanges`.** SQL Server lấy giá trị tự sinh bằng `OUTPUT INSERTED`. Oracle gói trong khối PL/SQL:

```sql
BEGIN
  INSERT INTO "Product" ("Id", "Name", ...) VALUES (:p0, :p1, ...)
  RETURNING "Code", "PCode" INTO :o0, :o1;
END;
```

`ExecuteUpdateAsync`, `ExecuteDeleteAsync` và `DbUpdateConcurrencyException` hoạt động giống nhau ở cả hai bên.

**Gọi procedure trả về danh sách.** SQL Server trả thẳng kết quả của `SELECT`. Oracle thường trả qua tham số `OUT SYS_REFCURSOR`:

```csharp
// SQL Server, OrderService.cs
var rows = await _dbContext.OrderEarningPointStoredProcedure
    .FromSqlRaw("EXEC SP_GetOrderEarningPoints @StoreId, @BranchId, @StartDate, @EndDate, @TVP_Ids",
                parms.ToArray())
    .ToListAsync();

// Oracle
var cursor = new OracleParameter("p_result", OracleDbType.RefCursor, ParameterDirection.Output);
var rows = await db.OrderEarningPointStoredProcedure
    .FromSqlRaw("BEGIN sp_get_order_earning_points(:p_store_id, :p_start, :p_end, :p_result); END;",
                new OracleParameter("p_store_id", OracleDbType.Raw, storeId.ToByteArray(), ParameterDirection.Input),
                new OracleParameter("p_start", OracleDbType.TimeStamp, startDate, ParameterDirection.Input),
                new OracleParameter("p_end", OracleDbType.TimeStamp, endDate, ParameterDirection.Input),
                cursor)
    .ToListAsync();
```

Ghép thêm `Where` hay `Count` sau `FromSqlRaw` gọi procedure đều báo `InvalidOperationException` ở EF Core. Phải `ToListAsync()` trước rồi lọc trong bộ nhớ.

**Truyền danh sách ID.**

| | SQL Server (GoFoodBeverage) | Oracle |
|---|---|---|
| Vào procedure | TVP: `SqlDbType.Structured`, `dbo.TVP_Ids` | Chuỗi JSON (`CLOB`) đọc bằng `JSON_TABLE`, hoặc collection type |
| Danh sách lớn trong LINQ | Bảng tạm `#TempTableData` tạo lúc chạy, nạp bằng `SqlBulkCopy` | Global temporary table **tạo sẵn một lần**, nạp bằng `OracleBulkCopy` |
| Phạm vi dữ liệu tạm | Theo session, tự mất khi đóng | Cấu trúc tồn tại vĩnh viễn, dữ liệu riêng từng session |

Đừng chuyển `CreateTempTable` theo kiểu `CREATE TABLE` mỗi request: DDL trên Oracle tự commit và sẽ commit luôn transaction đang mở.

**Lấy N dòng đầu mỗi nhóm.** GoFoodBeverage dùng `EF.Functions.RowNumber(...)` của Thinktecture. LINQ thuần sau đây chạy trên cả hai, và đều được dịch thành `ROW_NUMBER() OVER (PARTITION BY ...)`:

```csharp
db.ProductProductCategories
  .Select(x => x.ProductCategoryId).Distinct()
  .SelectMany(id => db.ProductProductCategories
      .Where(x => x.ProductCategoryId == id).OrderBy(x => x.Id).Take(10));
```

**Bắt lỗi.**

| Lỗi | `SqlException.Number` | `OracleException.Number` |
|---|---|---|
| Trùng khóa | 2627, 2601 | 1 |
| Vi phạm khóa ngoại | 547 | 2291 (thiếu cha), 2292 (còn con) |
| Cột bắt buộc bị `NULL` | 515 | 1400 |
| Deadlock | 1205 | 60 |
| Hết hạn chờ lock | 1222 | 54, bản cũ 30006 |
| Lỗi nghiệp vụ tự ném | `THROW 50001, ...` | `RAISE_APPLICATION_ERROR(-20001, ...)`, `Number` là 20001 |

### 13.8. Những chỗ sai mà không báo lỗi

Đây là phần đáng nhớ nhất khi phỏng vấn.

| Code | Trên SQL Server | Trên Oracle |
|---|---|---|
| `DELETE ... WHERE Id IN('{guid}')` | Xóa đúng | **Xóa 0 dòng, không lỗi** |
| Lưu `""` vào cột cho phép NULL | Đọc lại là `""` | Đọc lại là `null`, `Note.Length` ném `NullReferenceException` |
| `string.IsNullOrEmpty(x.Name)` với `Name` bắt buộc | Tìm dòng rỗng | EF dịch thành `WHERE 0 = 1` |
| `Name == "CÀ PHÊ"` | Khớp "Cà phê" nếu collation là `CI` | Không khớp |
| `x.ExpiredAt < DateTime.UtcNow` trong query | So theo UTC | So theo giờ của máy chủ database, lệch 7 giờ nếu máy đặt giờ Việt Nam |
| Tự gán `Code` cho cột identity | Báo lỗi | Ghi bình thường |

Ví dụ dòng đầu tiên: `OpenApiTokenRepository.RemoveApiTokenAsync` dựng câu `DELETE ... WHERE Id = '{id}'`. Sang Oracle, API có thể báo đã thu hồi token trong khi token vẫn còn hiệu lực. Cách sửa dùng được cho cả hai database:

```csharp
await _dbContext.Set<OpenApiToken>().Where(t => t.Id == id).ExecuteDeleteAsync(cancellationToken);
```

### 13.9. Migration

| | SQL Server | Oracle |
|---|---|---|
| Migration lỗi giữa chừng | Phần lớn DDL rollback được | DDL đã chạy thì giữ lại, phải tự dọn |
| Chuyển file migration có sẵn | | Không dùng lại được: file đã ghi cứng `uniqueidentifier`, `nvarchar` |
| Hỗ trợ cả hai database | Mỗi provider một assembly migration riêng, chọn bằng `MigrationsAssembly(...)` | |
| Tạo database | `EnsureCreated` tạo được database | User/schema thường do DBA tạo trước |

---

## 14. So sánh cú pháp: T-SQL và PL/SQL

### 14.1. Bảng tra nhanh

| Việc cần làm | T-SQL | Oracle |
|---|---|---|
| Đặt tên đặc biệt | `[Order]` | `"Order"` |
| Biến, tham số | `@StoreId` | `p_store_id` trong PL/SQL, `:storeId` khi bind |
| Khai báo biến | `DECLARE @n INT = 0;` | `n NUMBER := 0;` trong phần `DECLARE` |
| Gán từ query | `SELECT @n = COUNT(*) FROM t` | `SELECT COUNT(*) INTO n FROM t` |
| Thay giá trị NULL | `ISNULL(a, 0)` | `NVL(a, 0)`, hoặc `COALESCE` ở cả hai |
| Nối chuỗi | `a + b` (`NULL` làm mất cả chuỗi) | `a \|\| b` (`NULL` được coi là rỗng) |
| Lấy N dòng | `SELECT TOP 10 ...` | `... FETCH FIRST 10 ROWS ONLY` |
| Giờ hiện tại, UTC | `GETDATE()`, `GETUTCDATE()` | `SYSTIMESTAMP`, `SYS_EXTRACT_UTC(SYSTIMESTAMP)` |
| Cộng ngày | `DATEADD(day, 7, d)` | `d + INTERVAL '7' DAY` |
| Cộng tháng | `DATEADD(month, 1, d)` | `ADD_MONTHS(d, 1)` |
| Số ngày chênh lệch | `DATEDIFF(day, a, b)` | `TRUNC(b) - TRUNC(a)` |
| Gộp chuỗi theo nhóm | `STRING_AGG(x, ',')` | `LISTAGG(x, ',') WITHIN GROUP (ORDER BY x)` |
| Join với hàm hoặc subquery | `CROSS APPLY` / `OUTER APPLY` | Có cả hai từ 12c, hoặc `LATERAL` |
| Ép kiểu số nguyên | `CAST(x AS INT)` (cắt phần thập phân) | `TRUNC(x)`, vì `CAST(x AS INT)` làm tròn |
| Lấy ID vừa tạo | `SCOPE_IDENTITY()`, `OUTPUT` | `RETURNING id INTO v_id` |
| Số dòng bị tác động | `@@ROWCOUNT` | `SQL%ROWCOUNT` |
| Khóa dòng để sửa | `WITH (UPDLOCK, ROWLOCK)` | `SELECT ... FOR UPDATE` |
| Bỏ qua dòng đang khóa | `WITH (READPAST)` | `FOR UPDATE SKIP LOCKED` |
| Bắt lỗi | `BEGIN TRY ... BEGIN CATCH` | `EXCEPTION WHEN ... THEN` |
| SQL động | `sp_executesql @sql, N'@id INT', @id` | `EXECUTE IMMEDIATE v_sql USING v_id` |
| Xuất JSON | `FOR JSON PATH` | `JSON_ARRAYAGG(JSON_OBJECT(...))` |
| Đọc JSON | `OPENJSON` | `JSON_TABLE` |
| Kết thúc khối lệnh trong script | `GO` | `/` |
| `SELECT` không có bảng | `SELECT 1` | `SELECT 1 FROM dual` (bắt buộc trước 23ai) |

### 14.2. Chuyển một procedure thật

`SP_GetOrderEarningPoints` của GoFoodBeverage, đã rút gọn: bỏ `@BranchId`, `ScheduledTime`, `DISTINCT` và `@TVP_Ids` (tham số này được khai báo nhưng không dùng):

```sql
-- T-SQL
CREATE OR ALTER PROCEDURE [dbo].[SP_GetOrderEarningPoints]
  @StoreId UNIQUEIDENTIFIER, @StartDate DATETIME2, @EndDate DATETIME2
AS
BEGIN
  SELECT o.Id AS OrderId,
         CASE WHEN lpc.EarningPointExchangeValue <= 0 THEN 0
              ELSE CAST(FLOOR((o.TotalAmount + o.LoyaltyPointDiscountAmount)
                              / lpc.EarningPointExchangeValue) AS INT)
         END AS EarningPoint
  FROM dbo.[Order] o
  JOIN dbo.LoyaltyPointConfig lpc ON lpc.StoreId = o.StoreId
  WHERE o.IsDeleted = 0
    AND (@StoreId IS NULL OR o.StoreId = @StoreId)
    AND (@StartDate IS NULL OR o.CreatedTime >= @StartDate)
    AND (@EndDate IS NULL OR o.CreatedTime <= @EndDate)
  ORDER BY o.CreatedTime;
END;
```

```sql
-- PL/SQL, giữ tên PascalCase do EF tạo, cột bool là BOOLEAN
CREATE OR REPLACE PROCEDURE sp_get_order_earning_points (
  p_store_id   IN  RAW,
  p_start_date IN  TIMESTAMP,
  p_end_date   IN  TIMESTAMP,
  p_result     OUT SYS_REFCURSOR
) AS
BEGIN
  OPEN p_result FOR
    SELECT o."Id" AS "OrderId",
           CASE WHEN lpc."EarningPointExchangeValue" <= 0 THEN 0
                ELSE FLOOR((o."TotalAmount" + o."LoyaltyPointDiscountAmount")
                           / lpc."EarningPointExchangeValue")
           END AS "EarningPoint"
    FROM "Order" o
    JOIN "LoyaltyPointConfig" lpc ON lpc."StoreId" = o."StoreId"
    WHERE NOT o."IsDeleted"
      AND (p_store_id IS NULL OR o."StoreId" = p_store_id)
      AND (p_start_date IS NULL OR o."CreatedTime" >= p_start_date)
      AND (p_end_date IS NULL OR o."CreatedTime" <= p_end_date)
    ORDER BY o."CreatedTime";
END;
/
```

Bốn thay đổi bắt buộc: tham số không có `@`, kết quả trả qua `SYS_REFCURSOR`, alias phải đặt trong nháy kép để EF khớp tên thuộc tính, và `IsDeleted = 0` đổi theo kiểu bool đã chọn (19c vẫn viết `= 0`).

### 14.3. `FOR JSON` và cái bẫy GUID

8 trong 14 procedure của GoFoodBeverage dùng `FOR JSON`:

```sql
-- T-SQL
(SELECT t.Id, t.Name FROM ProductTopping t WHERE t.ProductId = p.Id FOR JSON PATH)

-- Oracle
(SELECT JSON_ARRAYAGG(
          JSON_OBJECT('Id' VALUE t."Id", 'Name' VALUE t."Name" ABSENT ON NULL)
          RETURNING CLOB)
 FROM "ProductTopping" t WHERE t."ProductId" = p."Id")
```

- `FOR JSON` bỏ qua cột NULL, còn `JSON_OBJECT` giữ lại, nên cần `ABSENT ON NULL`.
- Không có `RETURNING CLOB` thì kết quả mặc định là `VARCHAR2(4000)`, JSON dài sẽ báo lỗi.
- GUID trong JSON thành chuỗi hex 32 ký tự: `System.Text.Json` ném `JsonException`, còn `Guid.Parse` đọc được nhưng **ra GUID khác** vì đảo byte. Phải định dạng lại trong SQL bằng một function dùng chung.

---

## 15. Kế hoạch chuyển GoFoodBeverage sang Oracle

Chỉ là kế hoạch, chưa thực hiện thay đổi nào trong dự án đó.

### 15.1. Hiện trạng

| Hạng mục | Số lượng | Mức độ | Ghi chú |
|---|---|---|---|
| Target framework | 32 project `net7.0` | Vừa | .NET 7 hết hỗ trợ từ tháng 5/2024 |
| `DbSet` trong một `DbContext` | 202 | Vừa | WebApi, POS, POSApp, OpenApi cùng dùng |
| Migration | 679 file | Nhỏ | Không chuyển, tạo baseline mới |
| Stored procedure | 14 file, 1.652 dòng | **Lớn** | 8 file dùng `FOR JSON`, 1 file dùng SQL động |
| Table type (TVP) | 3 | Vừa | `TVP_Ids`, `TVP_Order`, `TVP_ProductPrice` |
| File C# dùng trực tiếp `SqlClient` | 13 | Vừa | `SqlParameter`, `SqlBulkCopy` |
| Dòng `WhereBulkContains` (bảng tạm) | 42 | Vừa | Gom về một extension nên chỉ sửa một nơi |
| Dòng có `DELETE FROM` ghép chuỗi trong C# | 8 | Nhỏ, **rủi ro cao** | Có thể xóa 0 dòng mà không báo lỗi |
| Chuỗi không khai báo độ dài | 231 | **Lớn** | Phải quyết định từng cột |
| `EF.Functions.RowNumber` | 4 | Nhỏ | Ở 2 query sản phẩm của POS |
| `EF.Functions.Collate` | 4 | Nhỏ | Tìm kiếm blog |
| Hangfire | 1 database riêng | Nhỏ | Đang dùng SQL Server storage |

### 15.2. Nguyên tắc

1. **Mỗi lần chỉ đổi một thứ.** Nâng .NET trước, đổi database sau. Làm cùng lúc thì không biết lỗi do đâu.
2. **Gỡ phụ thuộc SQL Server khi vẫn còn chạy SQL Server.** Phần lớn việc này tự nó cải thiện code, và vẫn có giá trị nếu kế hoạch bị dừng.
3. **Chuyển database một lần cho mọi API.** Bốn ứng dụng dùng chung `DbContext` và dữ liệu, nên không thể chuyển từng API mà không đồng bộ hai chiều.

### 15.3. Các giai đoạn

**Giai đoạn 0: Quyết định có nên chuyển không**
- Chốt lý do: yêu cầu của khách hàng, hạ tầng sẵn có hay chi phí. Không có lý do rõ thì nên dừng ở đây.
- Chốt phiên bản Oracle (19c hay 23ai trở lên), vì nó quyết định kiểu `BOOLEAN` hay `NUMBER(1)`.
- Tính chi phí license và người vận hành.
- *Điều kiện qua:* có người chịu trách nhiệm ngân sách và con số cụ thể.

**Giai đoạn 1: Lập lưới an toàn**
- Viết integration test cho luồng chính: tạo đơn, thanh toán, kho, combo, điểm tích lũy.
- Lưu kết quả của 14 procedure với bộ tham số cố định để so sánh về sau.
- Ghi lại thời gian p95 và các query chạy nhiều nhất.
- *Điều kiện qua:* test chạy xanh trong CI với SQL Server thật, không dùng `InMemory` vì nó không kiểm tra SQL.

**Giai đoạn 2: Nâng lên .NET 10 và EF Core 10, vẫn dùng SQL Server**
- Kiểm tra lại các query có `Contains` với danh sách lớn, vì SQL sinh ra đã khác.
- *Điều kiện qua:* chạy ổn định trên production rồi mới sang bước tiếp theo.

**Giai đoạn 3: Gỡ phụ thuộc SQL Server**
- Đổi `DELETE` ghép chuỗi sang `ExecuteDeleteAsync`. **Làm đầu tiên**, vì đây là lỗi âm thầm.
- Đổi `TypeName = "nvarchar(...)"` sang `[MaxLength]`, và đặt độ dài cho 231 cột chuỗi dựa trên `MAX(LEN(cột))` thực tế.
- Thay `EF.Functions.RowNumber` bằng LINQ thuần, bỏ gói Thinktecture.
- Gom lời gọi procedure và bảng tạm ra sau một interface, để mỗi database có một implementation.
- Rà các `catch` nuốt lỗi. `GetAreasStatusByStoreProcedureAsync` đang trả về danh sách rỗng khi gặp exception, nên procedure hỏng trên Oracle sẽ trông như quán không có bàn nào.
- *Điều kiện qua:* `SqlClient` chỉ còn xuất hiện trong một project.

**Giai đoạn 4: Schema và procedure trên Oracle**
- Tạo project migration riêng với một migration baseline. Không chạy lại 679 file cũ.
- Chốt quy ước tên và cách lưu GUID **trước** khi nạp dữ liệu, vì sửa sau rất tốn kém.
- Chuyển 14 procedure. Bắt đầu từ `SP_GetOrderEarningPoints` (41 dòng), để `SP_CalculateCustomersBySegment` (377 dòng) sau cùng. Cái nào chỉ là `SELECT` đơn giản thì cân nhắc viết lại bằng LINQ.
- *Điều kiện qua:* cùng tham số, kết quả khớp với bản lưu ở giai đoạn 1.

**Giai đoạn 5: Chuyển dữ liệu**
- Nạp thử nhiều lần trên staging, đo thời gian từng lần.
- Đếm trước số dòng có chuỗi rỗng ở cột `NOT NULL`, vì Oracle sẽ từ chối.
- Chuyển GUID đúng thứ tự byte đã chốt, đặt lại giá trị tiếp theo cho identity và sequence.
- Đối soát: số dòng từng bảng, tổng `TotalAmount` theo cửa hàng và theo tháng, khóa ngoại mồ côi.
- *Điều kiện qua:* hai lần nạp thử liên tiếp có đối soát khớp hoàn toàn.

**Giai đoạn 6: Test tải và chuyển chính thức**
- Chạy test tải với dữ liệu cỡ production, xử lý các query chậm.
- Chọn khung giờ quán đóng cửa: khóa ghi, nạp phần còn lại, đối soát, đổi connection string.
- Giữ SQL Server ở chế độ chỉ đọc.

### 15.4. Đường lùi

Lùi lại rất dễ trước khi Oracle nhận đơn đầu tiên: chỉ cần đổi connection string. Sau đó thì khó, vì đơn mới chỉ nằm bên Oracle. Cần chốt trước một trong hai cách:

- Đặt mốc thời gian cụ thể (ví dụ 2 giờ sau khi mở lại). Trước mốc thì lùi và nhập lại số đơn ít ỏi bằng tay, sau mốc thì chỉ sửa tiếp trên Oracle.
- Đồng bộ ngược Oracle sang SQL Server bằng công cụ CDC. An toàn hơn nhưng tốn chi phí và công dựng.

### 15.5. Rủi ro chính

| Rủi ro | Cách phát hiện | Cách giảm |
|---|---|---|
| Xóa hoặc cập nhật 0 dòng mà không báo lỗi | Test kiểm tra dữ liệu sau khi gọi, không chỉ kiểm tra status code | Bỏ SQL ghép chuỗi ở giai đoạn 3 |
| `""` thành `null` gây `NullReferenceException` | Bật nullable reference types, test với chuỗi rỗng | Thống nhất dùng `null` từ giai đoạn 3 |
| Tìm kiếm thiếu kết quả do phân biệt hoa thường | Test tìm "ca phe", "CÀ PHÊ" | Dùng `BINARY_CI` hoặc `BINARY_AI` ở cột tìm kiếm |
| Lệch múi giờ | So sánh thời gian ở cả C# và SQL | Tính `DateTime.UtcNow` ra biến trước khi đưa vào query |
| Index khóa chính phân mảnh do GUID | Theo dõi tốc độ insert khi test tải | Chốt cách lưu GUID ở giai đoạn 4 |
| Transaction bị commit sớm do DDL | Tìm mọi lệnh `CREATE` hoặc `DROP` lúc chạy | Dùng global temporary table tạo sẵn |

**Hangfire** nên tách khỏi kế hoạch này: giữ nguyên trên SQL Server hoặc chuyển sang Redis. Hangfire không có storage chính thức cho Oracle, chỉ có gói của cộng đồng.

### 15.6. Nếu bị hỏi "Anh/chị sẽ bắt đầu từ đâu?"

> Tôi sẽ hỏi lý do chuyển trước. Nếu đã chốt, tôi không bắt đầu bằng việc đổi provider mà viết test cho luồng đặt đơn và lưu kết quả các procedure hiện tại. Sau đó tôi gỡ phần code chỉ chạy được trên SQL Server khi hệ thống vẫn đang dùng SQL Server. Đến lúc đổi sang Oracle, phần còn lại chủ yếu là schema, 14 procedure và dữ liệu. Điều tôi lo nhất không phải chỗ báo lỗi, mà là chỗ chạy được nhưng ra kết quả sai, như so sánh GUID với chuỗi hay chuỗi rỗng thành NULL.

---

## 16. Sự cố thực tế và cách senior xử lý

Nhà tuyển dụng thường mô tả triệu chứng rồi hỏi "Anh/chị làm gì?". Điều họ chấm là **thứ tự suy nghĩ**, không phải đoán đúng nguyên nhân ngay. Các tình huống dưới đây là kịch bản luyện tập. Đừng kể lại như kinh nghiệm của mình nếu chưa từng gặp.

Các hành vi của Oracle trong 16.1, 16.2, 16.4, 16.5, 16.6, 16.8, 16.9 và lỗi `ORA-00054` ở 16.13 đã được tái hiện trên database của demo (Oracle 26ai, ODP.NET 23.26). Phần còn lại viết từ kiến thức chung, chưa chạy thử.

### 16.0. Khung trả lời cho mọi sự cố

1. **Đánh giá ảnh hưởng:** bao nhiêu người dùng, có mất tiền hoặc sai dữ liệu không, bắt đầu từ lúc nào.
2. **Cầm máu trước:** rollback, tắt feature flag, giới hạn traffic. Không cần hiểu hết nguyên nhân mới được làm bước này.
3. **Hỏi "vừa thay đổi gì?":** deploy, cấu hình, dữ liệu, lượng truy cập, hạ tầng.
4. **Giữ bằng chứng trước khi restart:** dump, danh sách session, log. Restart xong là mất.
5. **Khoanh vùng bằng số liệu**, mỗi lần chỉ thử một giả thuyết.
6. **Báo tình hình định kỳ**, kể cả khi chưa có tin mới.
7. **Postmortem không đổ lỗi:** nguyên nhân gốc, vì sao không phát hiện sớm, việc cần làm có người nhận và có hạn.

### 16.1. API đặt món treo hàng loạt, CPU database lại thấp

**Dấu hiệu:** request chỉ treo với một vài món, database gần như rảnh. CPU thấp mà vẫn chậm nghĩa là đang **chờ**, thường là chờ lock.

**Khoanh vùng:**

```sql
SELECT w.sid AS waiter, w.event, w.seconds_in_wait,
       b.sid AS blocker, b.serial#, b.status, b.username, b.program, b.last_call_et
FROM v$session w
JOIN v$session b ON b.sid = w.blocking_session;
```

Event `enq: TX - row lock contention` cùng với blocker `INACTIVE` nghĩa là có người sửa dữ liệu rồi quên commit, hay gặp nhất là một cửa sổ SQL Developer.

**Xử lý ngay:** liên hệ người giữ session. Không được thì `ALTER SYSTEM KILL SESSION 'sid,serial#' IMMEDIATE`, chấp nhận thay đổi của họ bị rollback.

**Sửa gốc:**
- Giới hạn thời gian chờ lock ngay trong SQL: `SELECT ... FOR UPDATE WAIT 5`. Hết hạn Oracle báo `ORA-00054` (bản cũ báo `ORA-30006`), API trả 503.
- Đặt `max_idle_blocker_time` (phút) để Oracle tự ngắt session giữ lock mà bỏ không.
- Đặt `CommandTimeout` cho query chạy lâu. ODP.NET mặc định là `0`, tức chờ vô hạn.
- Không cấp quyền ghi production cho tài khoản cá nhân.
- Không gọi HTTP khi đang mở transaction.

**Bẫy đã gặp khi làm demo này:** cách sửa đầu tiên ai cũng nghĩ tới là `CommandTimeout`, nhưng nó không đủ. Đo với ODP.NET 23.26 và Oracle Free chạy trong Docker, đặt timeout 3 giây:

| Câu lệnh | Kết quả |
|---|---|
| Query tốn CPU | Bị ngắt sau 3 giây, `ORA-01013` |
| `UPDATE` đang chờ row lock | **Không bị ngắt**, vẫn treo sau 15 giây |
| `SELECT ... FOR UPDATE WAIT 3` | Báo lỗi sau 3 giây |
| Session giữ lock, `max_idle_blocker_time = 1` | Bị ngắt sau 69 giây, bên chờ chạy tiếp |

Môi trường khác có thể cho kết quả khác, nên hãy tự thử timeout với đúng tình huống bị lock. Đây cũng là bài học chung: cấu hình chống sự cố mà chưa diễn tập thì chưa thể tin.

### 16.2. `ORA-50012: Pooled connection request timed out` vào giờ cao điểm

**Dấu hiệu:** lỗi khi mở kết nối, không phải khi chạy query. Pool đã hết. Đừng nhầm với `ORA-50000: Connection request timed out`, lỗi gặp khi không kết nối được tới database. Driver cũ có thể dùng `ORA-50000` cho cả hai.

**Khoanh vùng:** phân biệt hai trường hợp bằng số session theo `status` và `sql_id` trong `V$SESSION`.

| Thấy gì | Nghĩa là |
|---|---|
| Nhiều session `ACTIVE`, cùng một `sql_id` | Query chậm giữ kết nối lâu. Sửa query |
| Nhiều session `INACTIVE` và số lượng chỉ tăng | Rò kết nối, thiếu `using` ở nhánh nào đó |
| Session ít mà vẫn lỗi | Transaction bao cả lời gọi HTTP, hoặc pool đặt quá nhỏ |

**Xử lý ngay:** restart từng pod để trả kết nối, rollback nếu mới deploy.

**Sai lầm thường gặp:** tăng `Max Pool Size`. Nếu nguyên nhân là query chậm, việc này đẩy thêm tải vào database đang quá tải.

### 16.3. Hôm qua chạy 50 ms, sáng nay 20 giây, không ai deploy

**Giả thuyết đầu tiên:** execution plan đã đổi, thường sau khi job thu thập statistics chạy ban đêm, hoặc lần hard parse đầu tiên gặp giá trị lệch.

**Khoanh vùng:** so `plan_hash_value` và `buffer_gets / executions` của cùng `sql_id` trong `V$SQL`, so với AWR nếu có license.

**Xử lý ngay:** nếu plan cũ còn trong cursor cache hoặc AWR, ghim nó bằng SQL Plan Baseline (`DBMS_SPM`). Nếu do statistics mới sai, khôi phục bản cũ bằng `DBMS_STATS.RESTORE_TABLE_STATS`.

**Sửa gốc:** tìm vì sao ước lượng sai: dữ liệu lệch cần histogram, các cột phụ thuộc nhau cần extended statistics, hoặc thiếu index phù hợp.

### 16.4. Có index, chạy tay trong SQL Developer thì nhanh, qua EF Core thì chậm

**Nguyên nhân hay gặp:** khác kiểu bind. Cột là `VARCHAR2`, còn EF mặc định gửi `string` dưới dạng `NVARCHAR2`. Oracle phải chuyển **cột** sang `NVARCHAR2`, index thường không dùng được.

**Khoanh vùng:** lấy plan thật của câu do ứng dụng chạy (`DBMS_XPLAN.DISPLAY_CURSOR` với `sql_id` đó). Phần predicate có `SYS_OP_C2C("CODE")` là trúng. `EXPLAIN PLAN` trong SQL Developer không tái hiện được vì bind khác kiểu.

**Số đo** với cùng một query EF Core, tìm theo `CODE` có unique index, bảng 300.000 dòng:

| Khai báo cột | Plan | Buffer | Thời gian |
|---|---|---|---|
| Mặc định (Unicode) | Full table scan | 7.756 | 43,7 ms |
| `Unicode(false)` | Index unique scan | 4 | 1,2 ms |

**Sửa:** khai báo đúng kiểu cột:

```csharp
[Unicode(false), MaxLength(20)]
public string Code { get; set; }
```

**Phòng ngừa:** rà mọi cột `VARCHAR2` được map bằng `string` mà thiếu `Unicode(false)` hoặc `TypeName`. SQL Server có lỗi tương tự với `varchar` và `nvarchar`.

### 16.5. Thỉnh thoảng gặp `ORA-00060: deadlock detected`

**Điểm dễ sai:** Oracle chỉ rollback **câu lệnh** gây deadlock, không rollback cả transaction. Các lock trước đó vẫn còn. Nếu code bắt lỗi rồi chạy tiếp, bên kia vẫn bị chặn và dữ liệu có thể dở dang. Phải rollback toàn bộ rồi mới retry. SQL Server thì khác: lỗi 1205 rollback cả transaction của bên bị chọn.

**Khoanh vùng:** trace file của Oracle ghi hai session và câu SQL liên quan. Tìm hai luồng khóa cùng các dòng theo thứ tự ngược nhau. Nếu deadlock graph có mode `TM`, nghi ngờ foreign key thiếu index.

**Sửa gốc:** khóa theo thứ tự cố định (demo dùng `ORDER BY item_id`), rút ngắn transaction, thêm index cho foreign key. Retry tối đa vài lần, có jitter.

### 16.6. Khách bấm một lần, hệ thống tạo hai đơn

**Nguyên nhân:** client timeout rồi tự gửi lại, trong khi request đầu đã thành công. Khóa nút trên giao diện chỉ giảm chứ không hết, vì gateway và app mobile cũng retry.

**Sửa gốc:** client sinh `Idempotency-Key` cho mỗi lần đặt. Server insert key vào bảng có unique constraint **trong cùng transaction** tạo đơn:

- Request thứ hai đến khi request đầu chưa commit: Oracle bắt nó chờ, rồi báo `ORA-00001`. Đọc lại đơn đã tạo và trả về cùng kết quả.
- Request đầu bị rollback: request thứ hai được đi tiếp bình thường.

Cách sai là `SELECT` xem key đã có chưa rồi mới `INSERT`: hai request cùng thấy chưa có. Đã thử 10 request song song cùng key với unique constraint: 1 thành công, 9 nhận `ORA-00001`.

**Xử lý dữ liệu đã trùng:** liệt kê đơn cùng khách, cùng món, cách nhau vài giây, rồi để nghiệp vụ xác nhận. Không tự xóa.

### 16.7. Khách báo đã bị trừ tiền nhưng đơn vẫn "chưa thanh toán"

**Ưu tiên:** đây là sự cố tiền bạc. Xác định ngay có bao nhiêu đơn bị, không chỉ một đơn được báo.

**Nguyên nhân thường gặp:** callback của cổng thanh toán không đến, đến nhưng xử lý lỗi, hoặc đến **trước khi** đơn được commit.

**Xử lý ngay:** gọi API tra cứu của cổng thanh toán theo mã giao dịch, cập nhật các đơn đã xác nhận thành công. Không sửa tay theo ảnh chụp màn hình của khách.

**Sửa gốc:**
- Callback chỉ xác thực chữ ký, lưu nguyên payload, trả 200 rồi xử lý qua queue.
- Xử lý idempotent theo mã giao dịch, vì cổng thanh toán sẽ gửi lại nhiều lần.
- Job đối soát định kỳ cho đơn chờ quá vài phút. Callback là kênh nhanh, **đối soát mới là kênh đảm bảo**.
- Không tin số tiền từ trình duyệt, luôn so với số tiền trong đơn.

### 16.8. Lỡ chạy `UPDATE` thiếu `WHERE` trên production

**Xử lý ngay:** chưa commit thì `ROLLBACK`. Đã commit thì dừng các job ghi vào bảng đó và **làm nhanh**, vì dữ liệu cũ chỉ còn trong undo một thời gian ngắn (demo đặt `undo_retention` là 900 giây, và Oracle không đảm bảo giữ đủ thời gian đó).

```sql
-- Lưu ngay bản cũ ra bảng riêng, chưa vội sửa
CREATE TABLE menu_item_before AS
SELECT * FROM menu_item AS OF TIMESTAMP (SYSTIMESTAMP - INTERVAL '10' MINUTE);

-- Kiểm tra xong mới khôi phục đúng cột bị sai
MERGE INTO menu_item t
USING menu_item_before s ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.price = s.price;
```

Chỉ khôi phục cột `price`. Nếu chép lại cả dòng, số tồn kho đã bán trong 10 phút đó sẽ bị ghi đè.

**Giới hạn:** flashback query không cứu được `TRUNCATE` hoặc khi undo đã bị ghi đè. Lúc đó cần Flashback Database hoặc khôi phục từ backup sang một database khác rồi chép lại.

**Phòng ngừa:** sửa dữ liệu bằng script có review, chạy `SELECT COUNT(*)` với cùng điều kiện trước, có sẵn script đảo ngược.

### 16.9. Message bị sót dù đã dùng outbox

**Nguyên nhân tinh vi:** tiến trình quét theo `id > :last_id`. ID được cấp lúc insert, nhưng thứ tự **commit** có thể khác. Transaction giữ id 11 commit sau id 12, tiến trình đã nhảy qua 12 nên không bao giờ thấy 11.

**Sửa:** quét theo trạng thái (`sent_at IS NULL`), không theo mốc ID. Khi chạy nhiều worker, dùng `SKIP LOCKED` để mỗi worker lấy phần khác nhau:

```sql
DECLARE
  CURSOR c IS
    SELECT id FROM outbox WHERE sent_at IS NULL ORDER BY id FOR UPDATE SKIP LOCKED;
  TYPE t_ids IS TABLE OF outbox.id%TYPE;
  v_ids t_ids;
BEGIN
  OPEN c;
  FETCH c BULK COLLECT INTO v_ids LIMIT 100;
  CLOSE c;
  -- gửi message, cập nhật sent_at, rồi commit
END;
```

Giới hạn số dòng bằng `LIMIT` khi fetch chạy được trên mọi phiên bản. Viết `FETCH FIRST 100 ROWS ONLY FOR UPDATE SKIP LOCKED` gọn hơn và chạy được trên 26ai, nhưng các bản cũ như 19c báo `ORA-02014`.

Đã thử ba worker cùng lúc, mỗi worker lấy 3 dòng: nhận lần lượt 1–3, 4–6, 7–9, không trùng.

Nhiều worker chạy song song thì không còn giữ đúng thứ tự gửi. Nếu cần thứ tự theo đơn, chia worker theo `order_id`.

### 16.10. Queue tồn hàng trăm nghìn message và vẫn tăng

**Khoanh vùng:** so tốc độ vào với tốc độ xử lý. Consumer chết, chậm đi, hay một message lỗi bị đưa lại đầu queue liên tục?

**Xử lý ngay:** message lỗi lặp lại thì chuyển sang DLQ. Consumer chậm thì tăng số lượng, nhưng xem database có chịu thêm được không: nếu nghẽn ở database, thêm consumer chỉ làm chậm hơn. Với Kafka, số consumer vượt số partition là vô ích.

**Khi đã chạy lại:** kiểm tra message cũ còn ý nghĩa không. Gửi thông báo "đơn đang được chuẩn bị" của ba giờ trước gây hại hơn là bỏ qua.

**Phòng ngừa:** cảnh báo theo **tuổi của message cũ nhất**, không chỉ theo số lượng.

### 16.11. Pod bị `OOMKilled` vài giờ một lần

**Khoanh vùng:** xem biểu đồ bộ nhớ. Tăng đều rồi sập là leak, tăng vọt đột ngột là một request nặng.

- **Leak:** lấy hai bản `dotnet-gcdump` cách nhau, so loại object tăng và ai đang giữ. Hay gặp: `static` collection, event không hủy đăng ký, `IMemoryCache` không đặt `SizeLimit`.
- **Tăng vọt:** tìm `ToList()` cả bảng, đọc file lớn vào `byte[]`, API không giới hạn `pageSize`.

Nếu GC heap ổn mà bộ nhớ process vẫn tăng thì vấn đề nằm ở native memory hoặc số thread.

**Xử lý ngay:** tăng memory limit tạm thời và thu dump **trước khi** pod chết. Đặt giới hạn `pageSize` là thay đổi nhỏ, hiệu quả ngay.

### 16.12. API chậm dần rồi đứng, CPU thấp, database rảnh

**Giả thuyết đầu tiên:** thread pool starvation, do `.Result`, `.Wait()` hoặc I/O đồng bộ. Thread bị giữ để chờ, runtime chỉ bổ sung thread từ từ nên không theo kịp.

**Khoanh vùng:** `dotnet-counters monitor` thấy thread count tăng đều và thread pool queue length lớn. `dotnet-stack report` cho thấy nhiều thread dừng ở cùng một chỗ.

**Xử lý ngay:** tăng `ThreadPool.SetMinThreads` để có thời gian sửa, đây chỉ là giảm đau.

**Sửa gốc:** chuyển async toàn tuyến. GoFoodBeverage có một chỗ như vậy: `WhereBulkContains` gọi `AsPageOrderedListAsync(...).Result`, và hàm này được dùng ở khoảng 40 nơi.

### 16.13. Deploy xong gặp `ORA-04068` hoặc migration treo

- **`ORA-04068: existing state of packages has been discarded`:** package có biến toàn cục được biên dịch lại trong khi session cũ trong pool còn giữ trạng thái. Lần gọi đầu của mỗi session sẽ lỗi, sau đó bình thường. Cách tránh: không để biến trạng thái trong package, hoặc dùng Edition-Based Redefinition.
- **`ORA-00054: resource busy`:** DDL cần khóa bảng mà đang có transaction chưa xong. Đặt `ALTER SESSION SET ddl_lock_timeout = 30`, chạy lúc ít tải, tạo index bằng `ONLINE`.
- **Migration chạy từ nhiều pod cùng lúc:** không gọi `Database.Migrate()` khi ứng dụng khởi động. Chạy thành một bước riêng trong pipeline, trước khi đổi phiên bản ứng dụng.

Code cũ phải chạy được với schema mới (phần 8.5), nếu không sẽ không còn đường rollback.

### 16.14. Báo cáo doanh thu lệch với số kế toán

Đi từ nguyên nhân rẻ nhất để kiểm tra:

1. **Múi giờ:** đơn từ 0 đến 7 giờ sáng bị tính vào hôm trước do lưu UTC mà cắt ngày không đổi giờ.
2. **Định nghĩa:** có tính đơn hủy, hoàn tiền, phí giao hàng, thuế không? Hai bên có thể cùng đúng theo định nghĩa khác nhau.
3. **Join nhân dòng:** join `orders` với `order_line` rồi `SUM(orders.total)` khiến đơn ba món bị cộng ba lần.
4. **Làm tròn:** làm tròn từng dòng khác với làm tròn tổng. Không dùng `double` cho tiền.
5. **Thời điểm chạy:** báo cáo chạy lúc còn đơn chưa chốt.

**Cách làm:** lấy một ngày, một cửa hàng, so **từng đơn** để tìm đúng đơn lệch. So tổng với tổng không chỉ ra được nguyên nhân.

### 16.15. Redis sập, kéo theo database sập

**Nguyên nhân:** toàn bộ request đọc cache dồn xuống database cùng lúc.

**Xử lý ngay:** giới hạn số request vào database, trả dữ liệu cũ hoặc tạm tắt tính năng phụ. Khi Redis chạy lại, cache đang trống, nên mở traffic từ từ.

**Sửa gốc:** timeout ngắn và circuit breaker cho Redis, thêm lớp cache trong bộ nhớ, gộp request trùng key. Câu cần trả lời trước khi sự cố xảy ra: hệ thống có sống được **khi không có cache** không? Nếu không, Redis là thành phần bắt buộc và phải được vận hành như database.

### 16.16. Frontend nói lỗi do API, backend nói API chạy bình thường

**Cách xử lý:** không tranh luận, lấy một request cụ thể. Xin `TraceId` hoặc file HAR, gọi lại đúng payload đó, so với contract OpenAPI.

Những chỗ hay lệch: thời gian thiếu `Z` (demo này có), số lớn hơn 2^53 bị JavaScript làm tròn, `null` và thiếu trường, enum dạng số hay chuỗi, hai response về sai thứ tự do thiếu `switchMap`.

**Sửa gốc:** sinh client TypeScript từ OpenAPI và kiểm tra breaking change trong CI, để lệch contract bị phát hiện lúc build.

---

## 17. Bài thiết kế hệ thống

### 17.1. Thiết kế hệ thống đặt món cho 500 cửa hàng

**Hỏi trước khi vẽ:** bao nhiêu đơn mỗi phút lúc cao điểm, mất mạng thì quán có bán tiếp không, có cần số tồn chính xác tuyệt đối không, dữ liệu giữ bao lâu.

**Ước lượng (giả định):** 500 quán × 2 đơn mỗi phút = 1.000 đơn mỗi phút, khoảng 17 đơn mỗi giây. Con số này **không cần** microservices hay sharding. Nói ra được điều đó là điểm cộng.

**Hướng đề xuất:**
- Modular monolith, Oracle, vài instance API phía sau load balancer.
- Menu đọc nhiều, ghi ít: cache theo cửa hàng, xóa cache khi sửa.
- Đặt món và trừ kho trong một transaction. Tranh chấp thấp vì mỗi quán có kho riêng.
- In bếp, thông báo và tích điểm đi qua outbox và queue, để máy in hỏng không chặn việc bán hàng.
- `store_id` đứng đầu trong các index chính, partition bảng đơn theo tháng khi dữ liệu đủ lớn.
- Mất mạng: POS lưu đơn cục bộ với ID sinh tại máy, đồng bộ lại theo cách idempotent.

**Khi nào tách service:** khi một phần cần scale hoặc deploy khác nhịp hẳn, hoặc có nhiều team cùng sửa một chỗ.

### 17.2. Câu hỏi đào sâu thường gặp

| Câu hỏi | Ý chính |
|---|---|
| Tải tăng 10 lần thì nghẽn ở đâu trước? | Kết nối và ghi vào database. Stateless API thì thêm instance được |
| Khuyến mãi lúc 12 giờ, mọi người cùng đặt? | Queue hoặc rate limit ở cửa vào, giữ chỗ tồn kho, trả "đang xử lý" |
| Báo cáo làm chậm việc bán hàng? | Tách sang read replica hoặc bảng tổng hợp sẵn |
| Một quán xem được dữ liệu quán khác? | Lọc `store_id` từ token ở một nơi chung, có test riêng cho việc này |
| Chứng minh hệ thống đang khỏe? | Chỉ số nghiệp vụ: số đơn mỗi phút giảm bất thường báo động sớm hơn CPU |
