# Điểm cần cải thiện của bản tlbb_lee_c++

Lập 06/12/2026 theo khung `E:\games\tlbb_draft\tlbb372\3.72\docs\DIEM_CAN_CAI_THIEN.md`. Gộp từ `tlbb_src\docs\PROJECT_STATUS.md` mục 5, 7c, 7d, `M10_NGHIEM_THU.md`, `HUONG_DAN_template.md` (việc chỉ chủ làm được) và những gì đo được khi giải nén 06/12. Ưu tiên từ trên xuống.

> ⚠️ **NGUỒN RẤT QUÝ.** Trước mọi việc dưới đây: làm trên bản sao, giữ nguyên `*.tar.gz` / `CLIENT.rar`, ghi lại vào `CHANGELOG.md`.

## 1. Tóm tắt: việc nên làm tiếp

| # | Việc | Vì sao | Trạng thái |
|---|---|---|---|
| 1 | Sao lưu thêm một bản `E:\games\tlbb_lee_c++\*.tar.gz` + `CLIENT.rar` ra ổ khác | Nguồn duy nhất ở máy này; mất là mất | chưa làm |
| 2 | Lấy thư mục `analysis\` và git bundle từ tác giả (`E:\HJ_sourcecode\15p source`) | Tài liệu trỏ tới hàng trăm báo cáo `analysis/server/m*/…` không có trong gói; thiếu lịch sử git | chưa có |
| 3 | Giải nén lại `tlbb_src.tar.gz` trên Linux và build thử (`cmake` + `make`) | Chưa ai build ở máy này; trên Windows 4 thư mục bị đổi tên `~case2` | chưa làm |
| 4 | Dựng stack trên một VM riêng (không dùng chung `192.168.200.128` đang chạy tlbb372/TTL) từ `tlbb15p2910\tlbbsrc` + `tlbbdbHJ.sql` | Xác nhận gói chạy được độc lập | chưa làm |
| 5 | Xác định thứ tự 3 REV (`36ab5d2` nguồn, `6df3b38` gói 29/10, `66249b8` update 31/10) | Mã nguồn có thể không khớp đúng binary đang chạy | chưa kiểm |
| 6 | Chạy phiếu `docs/M10_NGHIEM_THU.md` bằng client thật | Chưa mục nào được thử bằng client thật | chưa làm |
| 7 | Thử tải H3 (500 client × 24 h) | Tiêu chuẩn go-live của tác giả | chưa làm |

## 2. Chưa nghiệm thu bằng client thật

Theo `M10_NGHIEM_THU.md` (15/10) và `PROJECT_STATUS.md` mục 5:
- Mới đánh thử phái 15; các phái khác chưa đánh thử trong client thật.
- M7 xã hội: lập đội 2 nhân vật, đi theo, kết bạn + thông báo online, gửi thư, lập bang (trừ 500.000, trùng tên thì hoàn), liên minh, danh hiệu, kết hôn, nhận đồ đệ, kết bái.
- M9: hoạt động tuần, phó bản (thoát giữa chừng, hết hạn), thành thị, bang chiến, nhà ngục, bảng xếp hạng tiêu phí, Phượng Hoàng Cổ Thành.
- M10: khoá đồ, mật khẩu cấp 2 (khoá cả ngày sau 5 lần sai), két sắt, độ bền, kỹ năng sống, chỉ số HJ, lôi đài, cưỡi đôi, tìm đường thú.
- Golden tổ hợp AI thú theo từng loại (K13) chưa bắt; golden C7-xx trên server gốc chưa làm (M7 chứng minh bằng sandbox 2 World).

## 3. Lỗi / việc treo đã biết

| Việc | Chi tiết | Nguồn |
|---|---|---|
| `6096.lua` học sách kỹ năng thú | Bị từ chối thì giữ tiền nhưng **mất sách** (script xoá sách trước) | PROJECT_STATUS 5 |
| HP tối đa tụt sau khởi động lại | NgocLe1: 234.740 → 220.000, nghi buff có hạn không khôi phục khi đăng nhập | PROJECT_STATUS 5 |
| `format(...)` có `%` trơn | Lỗi khi chạy; danh sách `data/live_script_fixes/20261009/report_format_percent.tsv` | PROJECT_STATUS 5 |
| Script 998633 | Người chơi tự nhận danh hiệu bất kỳ → phải chạy `title_guard_overlay.py` sau mỗi lần cài | OA-2 |
| Phụ kiện | Dịch x/y/z chưa hiện hình; khung 3D cửa sổ kích hoạt bị đen | PROJECT_STATUS 5 |
| Test nhạy thời gian | `m6_petlife`, `test_gs_idle_sandbox` khi máy tải nặng | PROJECT_STATUS 5 |
| 11 hàm `Obj_Human` xếp DEAD | Có thể được gọi qua vtable, không có trong dump | 7c "Rủi ro đã biết" |
| Gói GC/GW chưa thấy chỗ gửi | Cột `sent` = `not sent`/`referenced` (32 + 54 lớp) | `docs/GS_COVERAGE.md` mục 2 |
| 13 + 5 assert client gửi được | Làm sập GS gốc; bản mới giữ là từ chối có log | 7d H2 |
| Quyết định chờ chủ | Thư quan hệ cũ tới muộn kết thúc quan hệ mới ở một phía; `b_disengage` mỗi lần giải 1 huynh đệ (giữ như gốc) | PROJECT_STATUS 5 |
| Tu Tiên Cảnh Giới | Đang tạm dừng; server thử miễn EXP (`E2E_REALM_FREE_EXP=1`); vật phẩm Cảnh Giới làm client chưa vá văng | PROJECT_STATUS 4 |
| Kho 160 | Client chỉ có 140 ô; giữ `BankMaxSlots=140` tới khi vá client | HUONG_DAN_template |

## 4. Toàn vẹn dữ liệu

- Chỉ tắt bằng `stop.sh`; `kill -9` / reboot khi có người chơi có thể nhân đồ (SR-15, SR-16; H7.3 đã vá giao dịch hoán đổi và phối thú bằng sổ begin/end).
- Áp `20261009_strict_defaults.sql` trước khi chạy trên DB mới.
- Sửa `t_char` khi nhân vật đang online sẽ bị ShareMemory ghi đè.
- Không để vật phẩm phụ kiện (`38003xxx`) / Cảnh Giới tới người chơi chưa vá client (client văng `Inv…`).
- Bảng và script là VISCII: sửa bằng trình UTF-8 sẽ hỏng.

## 5. Vận hành và hạ tầng

| Việc | Ghi chú |
|---|---|
| OA-1 chặn cổng 777 từ ngoài | `iptables -A INPUT ! -i lo -p tcp --dport 777 -j DROP` |
| OA-5 | Xác nhận `license-server` (cổng 8888) và unit `tlbb-guard-*` trên VPS có phải của chủ |
| OA-7 con cái | Hình con cái của server cũ nằm ở `ServerBD/XiuLian/<psid>.dat` dword 0 (đè trần tu luyện mật tịch 0): cần quyết chuyển dữ liệu |
| Mật khẩu | Gói chạy chứa mật khẩu thật (`config.yaml`, `odbc.ini`, `*.ini`, `DLQ_Config.ini`): đổi trước khi dùng nơi khác, không công khai |
| Bộ vận hành | Cài `tools/vps_ops` (tự bật lại khi sập, dump DB hằng ngày, logrotate, báo động) |
| Ổ đĩa | Build ASan đầy đủ từng phình 60 GB; giữ ≥ 30 GB trống khi build/test |

## 6. Tài liệu đi kèm cần đọc khi sửa

`KIEN_TRUC_HE_THONG.md`, `HUONG_DAN_SU_DUNG.md`, `THAM_CHIEU_DEV.md` (thư mục này); trong mã nguồn: `docs/PROJECT_STATUS.md`, `docs/LIVE_SWITCH.md`, `docs/CONFIG.md`, `docs/M10_NGHIEM_THU.md`, `docs/HARNESS_SAFETY.md`.

## 7. Giới hạn của bản phân tích này

Đọc file và tài liệu, đếm dòng/bảng; **không** build, **không** chạy server, **không** vào game. Trạng thái tính năng lấy theo tài liệu của tác giả (15–20/10/2026), chưa tự xác minh.
