# Kiến trúc hệ thống

Tài liệu mô tả source hiện tại hoạt động thế nào. Muốn sửa mã thì đọc tiếp [`AGENTS.md`](AGENTS.md) (quy trình) và phần đầu [`offline/lua/rtoff/server.lua`](offline/lua/rtoff/server.lua) (quy ước viết lệnh).

## 1. Tổng quan

Game gốc là client Cocos2d-x viết bằng Lua, bình thường nói chuyện với máy chủ qua HTTP (đăng nhập, cập nhật) và TCP (mọi hành động trong game). Dự án thay hai đường này bằng một server viết bằng Lua, chạy **trong cùng máy ảo Lua với client**. Không có tiến trình riêng, không có cổng mạng, không có cơ sở dữ liệu ngoài.

```
┌──────────────────────────── Ứng dụng game (một máy ảo Lua) ────────────────────────────┐
│                                                                                        │
│  CLIENT GỐC                              SERVER OFFLINE (offline/lua/rtoff)            │
│  Màn hình (Mediator)                                                                   │
│     │ bấm nút                                                                          │
│  Facade ──► Service ──► net.send ──────► boot.lua ──► server.lua S.rpc(số lệnh, JSON)  │
│     ▲                   NetManager ────► (thay HTTP)      │                            │
│     │                                                     ├─► S.h[số lệnh] ở <module>  │
│     │ câu trả lời JSON: data, d, extra                    ├─► S.state(): trạng thái    │
│     └─────────────────────────────────────────────────────┘        │ S.save()          │
│                                                                     ▼                  │
│  Bản vá online (rtoff/va/) sửa giao diện, cấu hình client     rtoff_save.json          │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

Chia việc giữa hai bên:

| Client giữ | Server offline giữ |
|---|---|
| Hình ảnh, giao diện, hướng dẫn tân thủ | Tiền, vật phẩm, tướng, tiến độ, nhiệm vụ |
| Công thức chỉ số và lực chiến | Điều kiện, giá, số lượt, xác suất, phần thưởng |
| **Diễn biến trận đánh**, báo lại thắng/thua và số tướng chết | Mở trận, kiểm tra đã vào trận chưa, tính sao, trả thưởng |

Server tin kết quả trận do client báo. Đây là game chơi một mình nên không cần chống gian lận.

## 2. Từ lúc mở game tới sảnh

1. `main.lua` của client gọi `require "dev.devConfig"`. File này đã được thay bằng `offline/lua/dev/devConfig.lua`; bản gốc đổi tên thành `devConfigOrig.lua` và vẫn chạy trước.
2. `devConfig.lua` nạp `rtoff/boot.lua`:
   - thay `NetManager.doTask` (HTTP) và `net.send`, `net.connect`… (TCP) để mọi lời gọi đi vào server trong game;
   - đặt cờ `GameStatic` để tắt những phần chưa làm hoặc cần nhiều người chơi;
   - ghi lỗi Lua của client vào log, nạp `dev.lua` (chế độ thử), rồi nạp `server.lua`.
3. `server.lua` nạp lần lượt các module. Module chỉ đăng ký hàm, chưa đọc bản lưu.
4. Client hỏi phiên bản (`checkVersion`). Server nhân lúc này chạy `patches.lua`: đặt công tắc tính năng rồi nạp các bản vá online theo đúng thứ tự của bản online.
5. Client đăng nhập. Lệnh `11027` trả về toàn bộ nhân vật; mỗi module ghi thêm phần của mình qua `S.onLogin`. Lần gọi đầu tiên trong ngày chạy các việc của ngày mới (`S.onNewDay`).
6. Màn nạp gọi thêm lệnh của những tính năng đã đủ cấp (Tiểu sử, Thị Trấn…). Lệnh nào thiếu hoặc trả thiếu trường ở bước này sẽ làm game **đứng ở màn nạp**.

## 3. Một lệnh đi như thế nào

Ví dụ: người chơi cường hóa trang bị.

1. Màn hình gọi `EquipService`, gửi lệnh `13020` kèm mã tướng và mã trang bị.
2. `boot.lua` xếp lệnh vào khung hình kế tiếp rồi gọi `S.rpc(13020, json)`.
3. `S.rpc` tìm `S.h[13020]` (ở `equip.lua`) và chạy trong `xpcall`:
   - kiểm tra điều kiện bằng `assert(điều_kiện, "chữ cho người chơi")`;
   - trừ chi phí bằng `S.pay`, sửa trạng thái, báo sự kiện bằng `S.emit(141)`, ghi file bằng `S.save()`.
4. `S.rpc` gắn thêm nhiệm vụ vừa đổi tiến độ vào `d.taskProgress`, đổi ra JSON và ghi log.
5. Facade của client nhận câu trả lời, đồng bộ `d` vào model rồi vẽ lại màn hình.

Dạng câu trả lời:

| Trường | Ý nghĩa |
|---|---|
| `resCode` | 200 là xong. 69000 là bị từ chối, client hiện dòng chữ kèm theo |
| `data` | Dữ liệu riêng của lệnh, Facade đọc trực tiếp |
| `d` | Phần nhân vật đã đổi, cùng dạng với `11027`: `player`, `heroMap`, `bag.packMap`… Giá trị `"$nil"` nghĩa là xóa |
| `extra`, `rewards` | Danh sách thưởng để hiện bảng "Chúc mừng nhận" |

Ba tình huống lỗi: điều kiện không đạt thì người chơi thấy đúng câu trong `assert`; mã server lỗi thì hiện "Lỗi server offline" và log có `ERR_HANDLER`; lệnh chưa viết thì hiện "Bản offline chưa có tính năng này" và log có `MISS`. Lỗi giữa chừng **không hoàn tác**, nên mọi handler kiểm tra xong hết rồi mới sửa.

## 4. Các lớp của server

```
boot.lua          thay mạng, đặt cờ client
  dev.lua         chế độ thử: bản lưu riêng, chạy Lua từ máy tính
  server.lua      trạng thái, lưu file, điều phối lệnh, đếm theo ngày
    task.lua      bộ đếm sự kiện, điều kiện, nhiệm vụ
    reward.lua    bốc thưởng, cộng, trừ, thể lực, kinh nghiệm
    sign, login, team, block, recruit, hero, bag, equip     lõi: luôn nạp
    module tính năng (mục 7)                                nạp sau, độc lập với nhau
  patches.lua     nạp bản vá online trong va/, đặt công tắc
  check.lua       tự kiểm tra; check/<module>.lua cho từng module
```

Các module nói chuyện với nhau qua bảng `S`, không `require` lẫn nhau:

- **Thưởng** – `S.roll(mã_gói)` bốc theo bảng `RewardConfig` ra danh sách `{ type, code, amount }`; `S.give(danh_sách, d)` cộng vào nhân vật; `S.pay(danh_sách, d)` trừ, thiếu một món thì không trừ gì. Kho riêng của một tính năng đăng ký cách nhận bằng `S.givers[loại]`.
- **Sự kiện** – tính năng báo việc đã làm bằng `S.emit(số, n)`. `task.lua` giữ hai bộ đếm: từ trước tới nay và trong ngày. Nhiệm vụ, thành tựu và sự kiện đều hỏi tiến độ qua `S.cond(điều_kiện)` nên tính năng không cần biết nhiệm vụ nào đang chờ mình.
- **Theo ngày** – `S.daily(tên, n)` là bộ đếm tự về 0 lúc 0 giờ. Số lượt đánh, lượt mua, thưởng ngày đều dùng nó, không cần hẹn giờ.
- **Cấu hình** – `S.cfg(bảng, id)` đọc qua lớp đọc cấu hình của client, nên thấy luôn các thay đổi do bản vá online tạo ra.

## 5. Dữ liệu

Trạng thái là một bảng Lua duy nhất, lưu ở `/data/data/com.rtsc.huyenthoai/files/`:

| File | Nội dung |
|---|---|
| `rtoff_save.json` | Nhân vật thật. Ghi ra `.tmp` rồi mới đổi tên, giữ một bản `.bak` |
| `rtoff_test.json` | Nhân vật thử của `dev.sh`, tách hẳn nhân vật thật |
| `rtoff.log` | Log của lần mở gần nhất |

Trường chính: `player` (cấp, tiền, thể lực), `heroMap` (tướng, kèm trang bị và kỹ năng), `bag`, `teams`, `wpgs`/`ewpgs`/`nwpgs` (ải Chính/Tinh Anh/Ác Mộng), `times` (bộ đếm tích lũy), `day` (bộ đếm trong ngày), `task` (nhiệm vụ đã nhận), `cd` (cờ riêng của client). Module thêm trường bằng `S.new.tên`; bản lưu cũ tự được bổ sung khi mở.

File lưu hỏng thì đọc `.bak`; cả hai hỏng thì file cũ đổi tên thành `.hong` và tạo nhân vật mới.

## 6. Bản vá online

Bản online cập nhật bằng cách gửi thêm các file Lua sửa client. 112 bản lấy từ LDPlayer nằm ở `source_raw/`; Android dùng 100 bản, chép vào `rtoff/va/`. Chúng làm ba việc: sửa lỗi client, đổi cấu hình (tướng, trần cấp 200…), thêm màn hình mới của bản online.

- `va/00_rtsc_hook_bus.lua` gom các lần bọc hàm của mọi bản vá vào một chỗ. Đây là bản vá duy nhất bị sửa so với bản online, để game khởi động nhanh hơn.
- Máy chủ online bật/tắt tính năng bằng biến `__RTSC_…` trong câu trả lời `checkVersion`. Ở đây `patches.lua` đặt thay: **mặc định ẩn**, module nào viết xong thì tự bật bằng `S.features`.
- Ảnh và hoạt ảnh đi kèm (106 MB) nằm trong `source_raw/files/release/`, `deploy.py` chép vào máy ảo một lần.

## 7. Module tính năng

Mỗi module là một file trong `rtoff/`, kèm bài kiểm tra cùng tên trong `rtoff/check/`. Cột cuối là mức đã kiểm tới 23/12/2026: **chơi thử** là đã làm trọn một lượt trong game (đánh, nhận thưởng), **mở màn** là màn hình hiện đúng, **PC** là mới qua kiểm tra tự động.

| Module | Tính năng | Đã kiểm |
|---|---|---|
| `block` | Ải Chính, Tinh Anh, Ác Mộng | Chơi thử |
| `recruit` | Triệu hồi x1, x10, x100, bảo hiểm | Chơi thử |
| `hero`, `equip`, `bag` | Tướng, trang bị, túi đồ; thuộc tính riêng của tướng 7 sao | Chơi thử |
| `task`, `achieve` | Nhiệm vụ, thành tựu, quà theo mốc | Chơi thử |
| `shop`, `vip` | Cửa hàng, nạp miễn phí, VIP, Vinh Danh | Chơi thử nạp, quà VIP, bán đồ; các gian còn lại mở màn |
| `activity`, `minigame` | Phúc Lợi, sự kiện, 2048, vòng quay, Cờ Tỷ Phú | Cờ Tỷ Phú chơi thử; còn lại mở màn |
| `challenge` | PB Vàng, EXP, Saiya, Ảo Ảnh, Hạn Giờ | Chơi thử, trừ Ảo Ảnh (mở màn) |
| `tower`, `climb` | Thí Luyện Cực Hạn, Tháp Thời Không | Chơi thử |
| `talent`, `artifact` | Thiên Phú, Hảo Cảm, Trùng Sinh, Bát Môn, Rồng Thần | Chơi thử; Trùng Sinh mở màn |
| `esoteric` | Chiêu Thức | Chơi thử |
| `guard`, `emblem`, `rune`, `skin` | Hộ Vệ, Chi Viện, Huy Hiệu, Tinh Lực, Phù Văn, trang phục, Hộp Hồn | Chi Viện, Huy Hiệu, Tinh Lực, Phù Văn chơi thử; còn lại mở màn |
| `weapon`, `treasure`, `tactics`, `race`, `noel` | Vũ Khí, Bảo Vật, Thẻ Chiến Thuật, đua nạp, Giáng Sinh | Thẻ Chiến Thuật chơi thử; còn lại mở màn |
| `home` | Thị Trấn | Mở màn |
| `biography` | Tiểu Sử, Sảnh Mô Hình, Quản Gia, Thư Tình | Tiểu Sử chơi thử; Sảnh Mô Hình, Quản Gia mở màn |
| `arena` | Đấu Trường, Đấu Cấp Bậc, đội máy | Chơi thử |
| `crosssports` | Đấu Trường Liên Server, hai đội | Chơi thử |
| `tkof` | Mạnh Nhất Vũ Trụ: báo danh, 10 vòng, chung kết, đặt cược | Chơi thử trọn một ngày giải |
| `mining` | Thám Hiểm Hành Tinh: đào, giữ mỏ, cướp | Chơi thử |
| `social` | Thư, bạn bè, xếp hạng, Huấn Luyện VR, So Lực Chiến | Huấn Luyện VR, So Tài chơi thử; còn lại mở màn |
| `boss` | Boss Thế Giới (cuối tuần), Clone Chiến | Chơi thử |
| `guild` | Guild, PB Guild, Đại Tiệc | PB Guild chơi thử; còn lại mở màn |
| `clubwar` | Guild Chiến: báo danh, xếp đội theo luật từng ngày, giải cả tuần với guild máy, chung kết Thứ 7 | Chơi thử |
| `gm`, `gm_ui` | Nút GM: cấp tiền, exp, tướng, vật phẩm, qua ải; nhiều tài khoản | Chơi thử |

Chưa viết lệnh của các giải đấu nhiều người: Tranh Đoạt Chiến (CrossWar), Mạnh Nhất Vũ Trụ liên server (ISTKOF), Guild Chiến liên server (CSClubBattle), PK thời gian thực. ZodiacWar cũng chưa có, nhưng client không có màn hình nào cho nó. Bản vá 68–71 để bốn giải liên server ở mức mặc định tắt, chủ máy chủ bật từ trang quản trị; chưa rõ bản online có đang bật không. Các sự kiện mà máy chủ online tự bật tắt (vòng quay kho đá, đập trứng, cào thẻ, ăn bánh, cây ước nguyện, tiệm đúc, quà lên cấp, mời bạn, lì xì…) cũng chưa có lệnh; server offline không bật chúng nên client không hiện nút. "Vòng Quay May Mắn" ở sảnh là sự kiện khác và đã có. Đổi nền sảnh và danh sách báo cáo trận Boss Thế Giới chưa làm. Bấm trúng lệnh như vậy thì game báo "Bản offline chưa có tính năng này" và log ghi `MISS`.

## 8. Đưa mã vào game

**Android.** `offline/tools/play.sh` làm trọn chuỗi: dừng game → chặn mạng → nạp mã → mở game → chờ tới sảnh (game tự đăng nhập, không qua màn chọn server). Phần nạp mã là `deploy.py`:

1. Mã hóa từng file Lua theo định dạng của game (XXTEA) và chép vào `files/vitest/rtoff/`.
2. Client tìm file qua danh mục `vi.lib.pb` (SQLite). `deploy.py` thêm vào đó một dòng cho mỗi file của dự án, và đổi tên dòng `devConfig` gốc. APK không bị sửa.
3. Chặn mạng bằng `iptables` theo mã người dùng của app. Lệnh chặn mất khi máy ảo khởi động lại, nên luôn mở game bằng `play.sh`.

**iOS.** `ios/offline/build.py` chép cùng thư mục `offline/lua/` vào IPA. Chỉ chạy khi cần ra bản iOS.

## 9. Kiểm tra

| Mức | Lệnh | Kiểm được | Không kiểm được |
|---|---|---|---|
| PC | `python ios/offline/test.py [module]` | Toàn bộ luật server với cấu hình thật, đăng nhập, lưu, mở lại | Giao diện, trận đánh, bản vá Android |
| Trong game | `bash offline/tools/check.sh` | Cùng bộ kiểm tra, chạy trên client thật với đủ bản vá | Giao diện |
| Bằng mắt | `bash offline/tools/dev.sh`, `seq.sh`, `lua.sh` | Màn hình và trận đánh, trên nhân vật thử | |

`lua.sh 'mã'` chạy Lua ngay trong game đang mở; `lua.sh +hero` nạp lại một module vừa sửa mà không phải mở lại game; `seq.sh` bấm lần lượt và ghép ảnh chụp.

## 10. Thư mục

| Thư mục | Vai trò | Game có đọc không |
|---|---|---|
| `offline/lua/` | Server và bản vá, dùng chung Android và iOS | Có |
| `offline/tools/` | Nạp mã, mở game, thử, sao lưu | Không |
| `ios/offline/` | Đóng gói IPA, bộ kiểm tra trên PC | Không |
| `source_raw/` | Bản cập nhật online: bản vá gốc, ảnh, hoạt ảnh | Chỉ phần ảnh, sau khi `deploy.py` chép vào |
| `phan-tich/client-lua/` | Mã nguồn client để tra cứu | Không |
| `phan-tich/config-json/` | 297 bảng cấu hình gốc, mỗi dòng một bản ghi | Không, game dùng bản trong bộ cài |
| `backup-db/` | Bản sao lưu nhân vật | Không |
