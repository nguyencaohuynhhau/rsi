# Changelog tlbb_lee_c++

Mỗi mục ghi: ngày, việc đã làm, cách kiểm, file bị đổi, cách hoàn nguyên, và "Agent đọc lại dễ hiểu sai" (theo quy ước của `E:\games\tlbb_draft\tlbb372\3.72\docs\CHANGELOG.md`). Lịch sử phát triển của tác giả (09–10/2026) nằm trong `tlbb_src\tlbb_src\docs\PROJECT_STATUS.md` và `ROADMAP.md`, không chép lại ở đây.

Quy tắc: đây là **nguồn rất quý**. Không sửa/xoá các file gốc `*.tar.gz`, `CLIENT.rar`, `tlbbdbHJ.sql`; mọi thay đổi làm trên bản sao và ghi vào đây.

## Mốc của tác giả (tóm tắt để định vị)

| Ngày | Mốc | REV / bằng chứng |
|---|---|---|
| 25/09/2026 | Login viết lại (M0–M6, L6b), FUD 191.608 B khớp byte | `ROADMAP.md` |
| 27/09 | World W0–W14: 96/96 kịch bản 0 khác | main `86a96e1` |
| 08/10 | GS M6 thú cưng xong; Tu Tiên Cảnh Giới qua 11 cảnh trong client thật | nhánh `gs/realm` `6202d0c` |
| 09/10 | M7 xã hội; sửa 53 script lỗi cú pháp trên server thật | `data/live_script_fixes/20261009` |
| 10/10 | M8 thương mại; rà 131 bản vá Serverhook | `30f6c94`, verify 226/226 |
| 13/10 | M9 phó bản/hoạt động/thành thị/bang chiến | `6b4c67a` |
| 14/10 | M10a: 100% hàm gốc | `6abae59` |
| 15–20/10 | M10b: H7.3, H8, H1 (ASan/UBSan), H2 (fuzz), H3 (soak) gộp main | `4ca609c`, `45bca28`, `6405a45`, `3948fe6`, `8b641bb` |
| 29/10 | Gói chạy `tlbb15p2910` (binary) | REV `6df3b38` |
| 31/10 | Gói cập nhật `tlbbsrc_update` (binary) và ảnh chụp mã nguồn `tlbb_src` | REV `66249b8` / `36ab5d2` |

## 06/12/2026 — Giải nén 3 file `.tar.gz` trên Windows

- **Việc:** giải nén `tlbb_src.tar.gz`, `tlbb15p2910.tar.gz`, `tlbbsrc_update.tar.gz` vào thư mục cùng tên (mỗi file một thư mục) bằng script Python tự viết (`untar_win.py`, nằm ở scratchpad phiên Claude), thay cho `tar` để tránh mất file.
- **Xử lý:** 4 thư mục trùng tên khác hoa/thường trong `tlbb_src/src` (`World`/`world`, `Login`/`login`, `Common`/`common`, `ShareMemory`/`sharememory`) → thư mục gặp sau đổi thành `…~case2`; symlink `tlbbsrc/run/current` → file `current.symlink.txt`; từ chối ghi đè; kiểm cỡ từng file.
- **Kiểm:** 2.288/2.288, 10.962/10.962, 126/126 file; 33 tên file chữ Hán giữ đúng. Ghi chú ở `_EXTRACT_NOTES.txt` mỗi thư mục.
- **File bị đổi:** chỉ tạo mới `tlbb_src\`, `tlbb15p2910\`, `tlbbsrc_update\`. Không đụng file nén.
- **Hoàn nguyên:** xoá 3 thư mục đó.
- **Agent đọc lại dễ hiểu sai:** `src/login~case2`, `src/world~case2` mới là **code thật** (CMake build chúng dưới tên `src/login`, `src/world`); `src/Login`, `src/World` chữ hoa là **bản nháp cũ**. Build từ thư mục Windows này sẽ hỏng: giải nén lại trên Linux. Quyền chạy (`chmod +x`) không giữ được trên NTFS.

## 06/12/2026 — Lập bộ tài liệu `docs\`

- **Việc:** viết `KIEN_TRUC_HE_THONG.md`, `HUONG_DAN_SU_DUNG.md`, `THAM_CHIEU_DEV.md`, `DIEM_CAN_CAI_THIEN.md`, `CHANGELOG.md` theo khung tài liệu của tlbb372; thêm `STT 37` vào `E:\games\TLBB\TLBB hoixua\docs\{DANH_SACH_SERVER_TLBB,TINH_NANG_SERVER,BUILD_TIEU_DAO_LIST_SERVER}.md`.
- **Kiểm:** số liệu đếm trực tiếp trên file giải nén (dòng mã, số bảng, số Lua, mã hoá VISCII, PE header Game.exe, md5 billing); trạng thái tính năng lấy từ tài liệu tác giả.
- **File bị đổi:** chỉ tạo mới trong `docs\`.
- **Hoàn nguyên:** xoá các file trong `docs\`.
- **Agent đọc lại dễ hiểu sai:** (1) `docs/ARCHITECTURE.md`, `PROGRESS.md` của mã nguồn mô tả **bản nháp tháng 09** (cổng 6577, "22 handler"): số liệu thật ở `PROJECT_STATUS.md`. (2) Cổng thật của gói chạy: Login **7384**, GS **3001**, World 777, billing 12680. (3) "100% hàm" là độ phủ theo ma trận của tác giả, **không** có nghĩa đã nghiệm thu bằng client thật. (4) Thư mục `analysis\` mà tài liệu trỏ tới **không có** trong gói. (5) Đừng ghi mật khẩu trong gói chạy vào tài liệu công khai.

## 06/12/2026 — Thêm `SO_SANH_TLBB372_CPP.md`

- **Việc:** so sánh chi tiết mã C++ của bản này với mã C++ của tlbb372 (`E:\games\tlbb_draft\tlbb372\3.72\GameServer\home\{Server,Common}`): nguồn gốc mã, số dòng từng server, luồng, Lua, gói tin, DB, bot, test, vận hành, module theo mảng, việc học được từ nhau.
- **Kiểm:** đếm dòng bằng `find | wc -l` (bỏ `build*`), đọc `FoxLuaStub.cpp`, `ODBCInterface.cpp`, lớp thread của 3.72; không build.
- **File bị đổi:** tạo mới `docs\SO_SANH_TLBB372_CPP.md`.
- **Hoàn nguyên:** xoá file đó.
- **Agent đọc lại dễ hiểu sai:** 3.72 là mã gốc của hãng port sang Linux, lee là mã viết lại từ dịch ngược; hai bản khác giao thức và layout dữ liệu, không chép handler qua lại. Số dòng 3.72 gồm cả file `.before-*`.
