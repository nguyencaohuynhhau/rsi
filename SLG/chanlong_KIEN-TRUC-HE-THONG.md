# Kiến trúc hệ thống Chân Long 2016

> Lập ngày 2026-12-23 từ mã nguồn trong thư mục này. Số liệu lúc chạy lấy từ
> `nhat-ky/emulator-8899.log` (lần chạy 2026-12-06).
> Đường dẫn trong tài liệu tính từ thư mục gốc của repo. Các tài liệu cũ ghi
> `E:\VL\CL1\` thì đó chính là thư mục gốc này trên máy phát triển.

## 1. Tổng quan

Hệ thống chạy lại client Flash gốc của game Chân Long / Thần Tiên Đạo bằng một
server mô phỏng (emulator) viết bằng Node.js. Client không bị viết lại: file SWF
chạy trong trình duyệt nhờ Ruffle (WebAssembly), Ruffle chuyển TCP socket của
Flash thành WebSocket, và emulator trả lời đúng giao thức nhị phân mà client chờ.

Ba nguyên tắc chi phối toàn bộ mã nguồn:

- **Không dùng thư viện ngoài.** Không có `package.json` hay `node_modules`.
  HTTP, WebSocket, SQLite và mã hoá đều dùng module có sẵn của Node (cần Node 24
  trở lên vì dùng `node:sqlite`).
- **Dữ liệu client gốc là bản chụp, không sửa trực tiếp.** File thay thế đặt
  trong `server-emulator/va-asset/`.
- **Mặc định chỉ nghe trên `127.0.0.1`.** Muốn mở ra mạng phải chạy riêng
  `mo-ra-mang.js`.

```mermaid
flowchart LR
  subgraph Trình duyệt
    DN[Trang đăng nhập]
    RF[Ruffle + client SWF]
    QT[Trang quản trị]
  end
  subgraph EMU["Tiến trình emulator"]
    WEB[HTTP: lib/web.js]
    WS[WebSocket: server.js]
    GAME[Handler: game/*.js]
    BOT[Bot: game/dan-cu]
    DK[Cổng điều khiển 8898]
  end
  ADM["Tiến trình webadmin :8080"]
  DB[(chanlong.db<br/>SQLite WAL)]
  FS[/chanlong-data + va-asset/]

  DN -->|"/api/* :8899"| WEB
  RF -->|"file tĩnh, route.php :8899"| WEB
  RF <-->|"gói nhị phân :8899"| WS
  WEB --> FS
  WS --> GAME
  BOT --> WS
  GAME --> DB
  WEB --> DB
  QT -->|":8080"| ADM
  ADM --> DB
  ADM -->|"/admin/*"| DK
  DK --> WS
```

## 2. Tiến trình và cổng

| Cổng | Tiến trình | File khởi động | Vai trò |
|---|---|---|---|
| 8899 | emulator | `server-emulator/server-webadmin.js` | HTTP và WebSocket của game |
| 8898 | emulator (cùng tiến trình) | `server-emulator/game/cau-noi-admin.js` | Nhận lệnh từ webadmin để đẩy sang client đang chơi |
| 8080 | webadmin | `webadmin/server.js` | Trang quản trị |

Client được cấu hình kết nối tới `127.0.0.1:8888`, nhưng không có tiến trình nào
nghe cổng này. `socketProxy` trong `server-emulator/web/choi.html` đổi địa chỉ đó
thành `ws://<host của trang>`, tức là quay về cổng 8899.

Emulator có hai file khởi động:

- `server.js`: phần lõi (HTTP, WebSocket, vòng xử lý gói tin).
- `server-webadmin.js`: đăng ký thêm các handler cần CSDL, bọc handler để lấy
  đường đẩy gói, mở cổng 8898, rồi `require('./server.js')`. **Đây là bản mặc
  định**; chạy `server.js` riêng thì phần lớn tính năng cần CSDL không hoạt động.

`server-emulator/emulator.js` là bản cũ hơn và không được script khởi động nào gọi.

## 3. Cấu trúc thư mục

| Đường dẫn | Nội dung |
|---|---|
| `server-emulator/lib/` | Hạ tầng: giao thức, CSDL, HTTP, tài khoản, giấy phép, tắt an toàn |
| `server-emulator/game/` | 154 module logic game và cầu nối webadmin |
| `server-emulator/game/dan-cu/` | 21 module bot: roster, chat, bang hội, đấu trường |
| `server-emulator/game/data/` | 81 file bảng dữ liệu, trong đó 80 file đã mã hoá |
| `server-emulator/cau-hinh/` | Cấu hình sửa được khi đang chạy (bot, thông báo, công cáo, mùa giải) |
| `server-emulator/va-asset/` | 136 file asset ghi đè lên bản chụp |
| `server-emulator/web/` | Trang đăng nhập và trang chơi |
| `server-emulator/data/` | Dữ liệu phát sinh: CSDL, giấy phép, khoá tắt (không đưa vào git) |
| `server-emulator/_tools/` | 490 script: sinh bảng (`build-*`), kiểm thử (`thu-*`), soát lỗi (`soat-*`, `soi-*`), vá SWF (`va-*`) |
| `webadmin/` | Trang quản trị; `lib/kho.js` là lớp dữ liệu dùng chung với emulator |
| `chanlong-data/` | Bản chụp CDN gốc, 6,4 GB (không đưa vào git) |
| `chanlong-client-source/` | 482 file ActionScript dịch ngược, chỉ để tra cứu |
| `chanlong-site-local/` | Bản sao tĩnh của trang web gốc, dùng cho chế độ `-Tinh` |
| `ruffle-test/` | Hai bản Ruffle: nightly (mặc định) và 0.8.0 (`?ruffle=on-dinh`) |
| `app-choi/` | Mở game trong cửa sổ riêng của Edge hoặc Chrome |
| `bang-dieu-khien/` | Mã nguồn C# của `ChanLong-Manager.exe` |
| `mac/` | Script khởi động và tắt trên macOS |

## 4. Từ đăng nhập đến vào game

1. Trang `/` gọi `POST /api/dang-nhap`. `lib/tai-khoan.js` kiểm mật khẩu
   (scrypt) và ghi token vào bảng `phien`.
2. Người chơi chọn nhân vật. Trang `/choi` nạp Ruffle và `Index.swf`, truyền token
   qua FlashVars `hash_code`.
3. Client mở WebSocket rồi gửi lệnh `[0,0] Player.login` kèm token.
4. Handler `[0,0]` tra bảng `phien`, nạp nhân vật từ CSDL vào `phien.nc` trong RAM.
5. Từ đây mọi thao tác trong game là gói nhị phân trên cùng kết nối.

FlashVars là đường duy nhất nối phiên web với kết nối WebSocket, vì cookie và
header không đi qua socket của Flash.

## 5. Giao thức và vòng xử lý gói tin

Khung gói tin theo big-endian, định nghĩa ở `lib/codec.js`:

```
int32 độ dài | int16 module | int16 action | payload
```

Bảng giao thức `protocol-table-named2.json` có 5.652 lệnh thuộc 552 module, mỗi
lệnh có kiểu dữ liệu cho request và response. `lib/protocol.js` dựa vào bảng này
để mã hoá, nên handler chỉ cần trả về object hoặc mảng.

`server.js:xuLy()` xử lý mỗi gói theo thứ tự:

1. Tra lệnh theo cặp `(module, action)`.
2. **Có handler:** gọi `fn(phien, thamSo, day, thanGoc)`, mã hoá kết quả rồi gửi.
   Hàm `day()` cho phép handler đẩy thêm gói mà client không hỏi.
3. **Chưa có handler:** trả giá trị rỗng đúng kiểu, nếu `callback-map.json` và
   `game/khong-dap.js` cho phép.
4. **Lệnh client không chờ trả lời:** không gửi gì. Gửi vào đó làm client ném
   ngoại lệ và huỷ các phản hồi còn lại trong cùng sự kiện.

| Nhóm lệnh | Số lượng (log 2026-12-06) |
|---|---|
| Có handler viết tay | 1.622 |
| Trả mặc định an toàn (theo `callback-map.json`) | 4.246 |
| Trả vào là hỏng client | 107 |
| Chặn thủ công | 26 |

Các nhóm này đếm theo tiêu chí khác nhau và có phần giao nhau, nên không cộng
lại thành 5.652.

Hai đường phụ ngoài socket chính:

- **`route.php`** (`lib/route-php.js`): một số màn hình lấy dữ liệu qua HTTP. Định
  dạng giống gói socket nhưng không có trường độ dài.
- **Socket thứ hai và thứ ba**: Tân Tiên Giới và Thánh Địa mở thêm kết nối, cũng
  quay về cổng 8899. Phiên phụ của Tân Tiên Giới không đặt `phien.nhanVatId`, để
  tránh hai phiên cùng ghi một nhân vật.

## 6. Logic game

Mỗi tính năng là một module trong `server-emulator/game/`, export hàm
`dangKyVao(dangKy)` để đăng ký handler vào một `Map` dùng chung.

**Thứ tự đăng ký quyết định kết quả:** module đăng ký sau ghi đè module trước, và
một số module bọc handler đã có. Khi thêm tính năng, đặt lời gọi:

- trong `game/handlers.js` nếu không cần túi đồ hoặc đệ tử;
- trong `server-webadmin.js`, sau `tui-do`, nếu đọc hoặc ghi túi đồ, đệ tử.

| Nhóm | Module tiêu biểu |
|---|---|
| Nhân vật và lưu trữ | `state.js`, `tien-do.js`, `kinh-nghiem.js` |
| Túi đồ, đệ tử, VIP | `tui-do.js`, `ban-dong-hanh.js` |
| Chiến đấu | `danh-nhau.js`, `tran-that.js`, `doi-hinh.js`, `doi-quai.js`, `luc-chien.js` |
| Nhiệm vụ | `quest.js`, `nhiem-vu.js` |
| Sự kiện, mùa giải | `icon-hoat-dong*.js`, `mua-*.js`, `giai-cup-*.js` |

## 7. Bot

Bot là dữ liệu do server sinh ra, không phải tiến trình client. `sinh-bot.js` tạo
roster từ `seed`; `nhip-song.js` tính trạng thái từng bot bằng hàm thuần theo
`(seed, botId, thời điểm)`, nên không cần vòng lặp cập nhật hay bảng CSDL.

`lich-trinh.js` đẩy chat và di chuyển của bot theo nhịp 1 giây. Module này chỉ gửi
khi kết nối đang im lặng, để tránh lỗi Flash #2030 khi hai gói đến chồng nhau.

## 8. Dữ liệu

### CSDL

Emulator và webadmin dùng chung `server-emulator/data/chanlong.db` (SQLite, chế độ
WAL, `busy_timeout` 3 giây). Bảng được tạo tự động khi khởi động.

| Nơi tạo | Bảng |
|---|---|
| `server-emulator/lib/csdl.js` | `tai_khoan`, `nhan_vat`, `phien` |
| `webadmin/lib/kho.js` | `vat_pham`, `de_tu`, `ma_thach`, `trang_thai_tinh_nang`, `lich_su_nap`, `nhat_ky`, `phien_admin` |
| `server-emulator/game/*.js` | `hom_thu`, `menh_cach`, `di_thu`, `linh_bao`, `linh_kien`, `do_cam`, `hai_tu`, `tu_nguyen`, `ngu_hanh_thach`, `ngu_hanh_linh`, `dong_doi_lo`, `dong_doi_thanh`, `dong_doi_bo_do`, `dong_doi_phap_tuong` |
| `server-emulator/game/dan-cu/dau-truong.js` | `bien_ban` |

- Cột của `nhan_vat` sinh từ mảng `TRUONG` trong `game/state.js`. Thêm chỉ số cho
  nhân vật thì sửa ở đó.
- `trang_thai_tinh_nang` lưu dạng khoá–giá trị theo nhân vật và module, dành cho
  tính năng không cần bảng riêng.

### Khi nào dữ liệu được ghi

Nhân vật đang chơi nằm trong RAM và được ghi xuống CSDL mỗi 30 giây, khi đóng kết
nối và khi tắt an toàn. Vì vậy sửa thẳng CSDL lúc nhân vật đang online sẽ bị ghi
đè. Webadmin tránh việc này bằng cách gọi cổng 8898 để emulator nạp lại nhân vật.

### Asset

`lib/web.js` tìm file theo thứ tự: `va-asset/`, rồi `chanlong-data/`. Ảnh bị thiếu
được thay bằng ảnh 32×32 viền hồng cánh sen, vì một ảnh lỗi 404 làm dừng cả chuỗi
nạp của client. File thiếu không phải ảnh thì trả 404. Cả hai trường hợp đều được
ghi vào `server-emulator/data/thieu-asset.txt`.

## 9. Webadmin

Trang quản trị phát vật phẩm, nạp tiền, sửa nhân vật, cấu hình bot, thông báo và
mùa giải. Mỗi thao tác ghi CSDL trước, sau đó gọi `127.0.0.1:8898/admin/*` để
emulator đẩy thay đổi sang client đang chơi. Emulator tắt thì dữ liệu vẫn được
ghi, chỉ không có bước đẩy.

Danh mục vật phẩm (6.607 món) và đệ tử (483 vai) nằm ở `webadmin/data/catalog.json`,
do `webadmin/_tools/build-catalog.js` sinh ra.

## 10. Kích hoạt và kiểm tra toàn vẹn

Bản trong thư mục này là bộ cài, có hai lớp kiểm tra:

1. **`ChanLong-KhoiDong.exe`** đối chiếu SHA-256 của 799 file với `ban-ke.txt` (có
   chữ ký số), rồi mới gọi `chay-chanlong.ps1`.
2. **`lib/chot-kich-hoat.js`** kiểm giấy phép `server-emulator/data/giay-phep.txt`.
   Giấy phép ký bằng ECDSA P-256, gắn với phần cứng (khớp ít nhất 4/5 thành phần;
   3/5 thì chạy kèm cảnh báo) và mang khoá AES-256-GCM để giải mã bảng dữ liệu.

Hệ quả khi phát triển:

- `catalog.json` và 80 file trong `game/data/` là bản mã (bắt đầu bằng `CL1E`),
  không đọc hay diff được. Không có giấy phép hợp lệ thì server không khởi động.
- Sửa bất kỳ file nào có trong `ban-ke.txt` sẽ làm lệch bản kê. Bản kê chỉ ký lại
  được bằng khoá riêng, không có trong thư mục này.
- Đổi ký tự xuống dòng cũng làm lệch hash, nên `.gitattributes` tắt việc chuyển
  đổi này cho toàn repo.

## 11. Vận hành

| Việc | Lệnh |
|---|---|
| Khởi động | `chay-chanlong.bat` |
| Tắt an toàn | `dung-chanlong.bat` (thêm `-Quet` để tắt cả server chạy tay) |
| Khởi động lại | `khoidonglai-chanlong.bat` |
| Chơi trong cửa sổ riêng | `ChanLong.vbs` hoặc `chay-loi-A-app.bat` |
| Bảng điều khiển | `ChanLong-Manager.exe` |
| Mở game cho máy khác | `node mo-ra-mang.js <cổng ngoài> 8899` |

Tắt an toàn gọi `POST /api/dung` kèm khoá trong `data/khoa-dung-<cổng>.txt`. Server
lưu mọi nhân vật đang online, gộp WAL rồi thoát. Kết thúc tiến trình bằng Task
Manager làm mất tối đa 30 giây chơi cuối.

PID và đường dẫn log của lần chạy hiện tại nằm trong `_dang-chay.json`; log nằm
trong `nhat-ky/`.

Biến môi trường để chạy bản thử tách khỏi dữ liệu thật: `CHANLONG_DB`,
`CHANLONG_BOT_CAU_HINH`, `CHANLONG_BOT_DATA`, `CHANLONG_BOT_NHIP`,
`CHANLONG_THONG_BAO`, `CHANLONG_CONG_CAO`, `CHANLONG_DOANH_CHIEN`,
`CHANLONG_CONG_DIEU_KHIEN`.

## 12. Rủi ro và giới hạn

| Vấn đề | Ảnh hưởng | Cách xử lý |
|---|---|---|
| Mật khẩu quản trị mặc định `admin123` | Người vào được cổng 8080 sửa được mọi tài khoản | Đổi ngay sau khi cài |
| Khoá cổng 8898 nằm trong `webadmin/config.json` | Lộ khoá khi chia sẻ repo | Không mở cổng 8898 và 8080 ra mạng |
| Hai emulator dùng chung một CSDL | Bản RAM cũ ghi đè dữ liệu mới | Chỉ chạy một bản, hoặc đặt `CHANLONG_DB` riêng |
| Emulator chạy một luồng, truy vấn SQLite đồng bộ | Một lệnh chậm làm chậm mọi người chơi | Giữ truy vấn trong handler thật ngắn |
| Tính năng chưa có handler | Màn hình mở ra trống | Xem mục "lenh CHUA CO HANDLER" trong log khi đóng kết nối |

## 13. Tài liệu liên quan

- `server-emulator/DOC-TRUOC.md`: giao thức và nhật ký dò lỗi client
- `server-emulator/DOC-TAI-KHOAN-2026-11-25.md`: tài khoản và đăng nhập
- `webadmin/README.md`: trang quản trị và bot
- `app-choi/README.md`, `bang-dieu-khien/README.md`, `mac/README-MACOS.md`
