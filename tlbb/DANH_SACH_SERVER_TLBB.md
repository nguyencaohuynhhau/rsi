# BẢNG TỔNG HỢP DANH SÁCH CLIENT & GAME SERVER TLBB
> Sắp xếp theo trình tự năm phát triển & niên đại phiên bản (2006 → 2026) — **34 bộ Client & Server** kèm đo lường chính xác **Trạng thái Việt Hóa (UI/Item, Hội thoại Nhiệm vụ & Hình ảnh)** và tổng kết **Mã hóa `.packed`**

---

## 1. Bảng Đối Soát 34 Bộ Client & Game Server (Xếp Theo Trục Thời Gian)

| STT | Năm | Đường dẫn Client | Đường dẫn Game Server | Phiên bản (Build) | Kiến trúc | Trạng thái Việt Hóa (UI/Item, Hội thoại NV & Hình ảnh) | Điểm đặc trưng & Cấu hình nổi bật |
| :---: | :---: | :--- | :--- | :---: | :---: | :--- | :--- |
| **01** | **2006 – 2007** | `E:\games\TLBB\TLBB026_Offline\Client` | `E:\games\TLBB\TLBB026_Offline\tlbb026` | 0.26<br>*(0.17.0.0)* | **Client:** x86 · **Server:** ELF 32-bit<br>**Server:** ELF 32-bit Linux 69 MB, còn tên hàm; lõi Sohu 0.26 gốc + `FoxScriptEngine.so`/`LuaLib.so`; billing Python<br>**Client:** `Bin\Game.exe` x86 v0.17.0.0, build 2007/10, 0,9 MB — Ogre + CEGUI + LuaPlus, D3D9 | 🟨 **Việt hóa Text 100% — Ảnh CN 0%**<br>• **UI/Item:** Client `99.8%` / Server `99.9%` VN<br>• **Hội thoại NV:** Client `100%` / Lua `99.4%` VN (`3.650` file)<br>• **Hình ảnh (`Material.axp`):** `0%` VN (Bản đồ `天龍八部`, địa danh `tga_minimap_icon` & nút `鉴` đều nguyên bản Tiếng Trung) | **Bản Alpha/Closed Beta 0.26 nguyên thủy**: 9 phái cổ điển, 12 ô trang bị cơ bản, chưa có Trùng Lâu & chưa có ngọc Giảm kháng; đỉnh trang bị là Thần Khí 98 & Đồ chế 9x 8★. |
| **02** | **2008 – 2009** | `E:\games\TLBB\0.85 Original\TLBB_0858130_Win10_11\客户端` | `E:\games\TLBB\0.85 Original\TLBB_0858130_Win10_11\tlbb` | 0.85<br>*(0.85.8130)* | **Client:** x86 · **Server:** Windows x64<br>**Server:** **Windows** `Server.exe` x64 8,5 MB (build 2026) + `FoxScriptEngine.dll`; `Billing.exe`<br>**Client:** `Bin\Game.exe` x86 v0.31.0.0, build 2009/03, 2,4 MB, đã gỡ vỏ — Ogre + CEGUI + LuaPlus, D3D9 | 🇨🇳 **Nguyên bản Tiếng Trung (0% VN)**<br>• **UI/Item:** Client `0%` / Server `0.2%` VN (`100%` GBK)<br>• **Hội thoại NV:** Client `0%` / Lua `0%` VN (`4.244` file CN)<br>• **Hình ảnh (`Material.axp`):** `0%` VN (`100%` ảnh gốc SOHU Tiếng Trung) | **Bản gốc SOHU 0.85 chuẩn**: 9 phái chuẩn thời FPT (Ngọc C9 Thuần Tịnh, Thần Khí 102, Ám khí `Băng Phách Thần Châm`, cặp Nhẫn/Phù Trùng Lâu, Đồ chế 11x). |
| **03** | **2008 – 2010** | `E:\games\TLBB\TLBB hoixua\CLIENT` | `E:\games\TLBB\TLBB hoixua\tlbb` | 0.85<br>*(0.31.0.0)* | **Client:** x86 · **Server:** ELF 32-bit<br>**Server:** ELF 32-bit 86 MB, còn tên hàm; lõi Sohu 0.85 gốc (1.139 hàm `LuaFn*`) + `FoxScriptEngine.so`; billing riêng<br>**Client:** `Bin\Game.exe` x86 v0.31.0.0, build 2009/03, 1,2 MB, nén ASPack — Ogre + CEGUI + LuaPlus, D3D9, 7 DLL `Plugin_*` | 🇻🇳 **Việt hóa Toàn Diện (~95% – 100%)**<br>• **UI/Item:** Client `100%` / Server `99.8%` VN<br>• **Hội thoại NV:** Client `100%` / Lua `80.8%` VN (`4.494` file)<br>• **Hình ảnh (`Material.axp`):** **Đã VH 100%** (Địa danh bản đồ `Hoàng Long Phủ, Lạc Dương...`, nút `GIÁM`, `TRẬN/HOẠT`, `Sự kiện đặc sắc`) | **Bản 0.85 Custom (Workspace hiện tại)**: Mở rộng Thần Khí 102 `Phù Sinh` (9★, 10 dòng), trọn bộ 10 món `(Thần) Trùng Lâu` kích Set 184/185, `Kim Sí Linh Vũ` & `Ngự Dao Bàn`.<br>**Hiện trạng 19/11/2026:** đã port bot client của HJ 64 (`STT 34`) — cấu hình 50 bot: 10 sạp ở Lạc Dương, 20 bot đi dạo, 4 đội train × 5 (commit `e6d7850`); server chạy Docker trên máy hieu-pc (container Ubuntu 10.04 i386 `tlbb-server` + container Python `tlbb-botd`), triển khai từ repo dev bằng `docker-10.04/deploy.py`. Đã chạy 50 bot liền 24 giờ (RSS `Server` đứng ở 1.928–1.943 MB, không tự khởi động lại); thử tăng dần 75 → 175 bot, giữ 15 phút mỗi mức, không chạm ngưỡng dừng nào (CPU `Server` 37 → 55 %). Chi tiết: `SPIKE_BOT_CLIENT.md`. Client gom vào thư mục `CLIENT\`, nhãn đổi sang `tl.xua.vn` (18/11). |
| **04** | **2008 – 2010** | `E:\games\TLBB\FullQuest\Client` | `E:\games\TLBB\FullQuest\TLBB` | 0.85<br>*(0.31.0.0)* | **Client:** x86 · **Server:** ELF 32-bit<br>**Server:** ELF 32-bit 86 MB, còn tên hàm; lõi Sohu 0.85 gốc (giống bản 03)<br>**Client:** `Bin\Game.exe` x86 v0.31.0.0, build 2009/03, 1,2 MB, nén ASPack — Ogre + CEGUI + LuaPlus, D3D9 | 🇻🇳 **Việt hóa Toàn Diện (~90% – 100%)**<br>• **UI/Item:** Client `100%` / Server `99.8%` VN<br>• **Hội thoại NV:** Client `100%` / Lua `72.6%` VN (`4.985` file)<br>• **Hình ảnh (`Material.axp`):** **Đã VH 100%** (Địa danh bản đồ `tga_minimap_icon1..2`, nút `GIÁM`, `TRẬN/HOẠT`, bảng `Sự kiện đặc sắc`) | **Bản Full Nhiệm vụ 0.85**: Kích hoạt 100% nhiệm vụ cốt truyện/môn phái từ cấp 1–100; trang bị chế `Tân - ...` (Lv96–102), Thần Khí `(Thần) Đại Tống Quân Sầm` & Trang sức chế 115. |
| **05** | **2009 – 2010** | `E:\games\tlbb_draft\GS-020\02-一键客户端-020` | `E:\games\tlbb_draft\GS-020\020` | 0.85<br>*(0.31.0.0)* | **Client:** x86 · **Server:** chưa rõ (VMDK chưa mở)<br>**Server:** Server đóng gói trong máy ảo VMware (`.vmdk`), chưa mở<br>**Client:** `Bin\Game.exe` x86 v0.31.0.0, build 2009/03, 1,2 MB, nén ASPack — Ogre + CEGUI + LuaPlus, D3D9 | 🇨🇳 **Nguyên bản Tiếng Trung (0% VN)**<br>• **UI/Item:** Client `0%` / Server VMDK `0%` VN (`100%` GBK)<br>• **Hội thoại NV:** Client `0%` / Lua `0%` VN (`100%` CN)<br>• **Hình ảnh (`Material.axp`):** `0%` VN (`100%` ảnh Tiếng Trung) | **Bản 0.85 Custom Long Văn (GS-020)**: Mở rộng Ngọc Kép C9·C9 (+180 Giảm kháng, +400 Kháng), Thần Khí 16 dòng, Full 10 món `Chân·Trùng Lâu` (11–16 dòng), `Long Văn +9` & `Võ Hồn [Hỏa]`. |
| **06** | **2010 – 2012** | `E:\games\TLBB\69DO\Client` | `E:\games\TLBB\69DO\tlbb` | 0.85 EN<br>*(0.90.0680)* | **Client:** x86 · **Server:** ELF 32-bit<br>**Server:** ELF 32-bit **507 MB**, còn tên hàm; lõi mở rộng **XYJ** (16 hàm `XYJ_*`, 1.243 hàm `LuaFn*`) — cùng họ với Mạn Đà/TLBBV2<br>**Client:** `Bin\Game.exe` x86 v0.85.0.0, build 2009/03, 1,1 MB, nén UPX — Ogre + CEGUI + LuaPlus, D3D9, 6 DLL `Plugin_*` | 🇬🇧 **Tiếng Anh (EN) Lai Việt Hóa & Ảnh VN**<br>• **UI/Item:** Client `59.7%` EN + `40.3%` VN / Server `83.6%` EN + `16.4%` VN<br>• **Hội thoại NV:** Client `100%` EN / Lua `85.8%` EN + `14.2%` VN (`4.928` file)<br>• **Hình ảnh (`Material.axp`):** **Đã VH 100%** (Dùng bộ ảnh Tiếng Việt: `Hoàng Long Phủ, Đại Lý, Trận/Hoạt, H.Đ Hôm Nay`) | **Bản Quốc Tế 69 Dragon Oath**: Giới hạn Ngọc Kép C7·C7 (+90 Giảm kháng, +290 Kháng); hệ thống trang bị `[69 Dragon] Legendary` 13 dòng chia riêng theo từng hệ thuộc tính (Ice/Fire/Light/Poison). |
| **07** | **2011 – 2013** | `E:\games\tlbb_draft\GS-468\468-GS·游享网-商业服打金复古服-一键客户端` | `E:\games\tlbb_draft\GS-468\468-GS·游享网-商业服打金复古服-一键服务端` | Phục Cổ 2.0<br>*(0.85.0.0)* | **Client:** x86 · **Server:** chưa rõ (VMDK chưa mở)<br>**Server:** Server đóng gói trong máy ảo VMware (`.vmdk`), chưa mở<br>**Client:** `Bin\Game.exe` x86 v0.85.0.0, build 2009/03, 1,3 MB, nén RLPack — Ogre + CEGUI + LuaPlus, D3D9, 11 DLL `Plugin_*` | 🇨🇳 **Nguyên bản Tiếng Trung (0% VN)**<br>• **UI/Item:** Client `0%` / Server VMDK `0%` VN (`100%` GBK)<br>• **Hội thoại NV:** Client `0%` / Lua `0%` VN (`100%` CN)<br>• **Hình ảnh (`Material.axp`):** `0%` VN (`100%` ảnh Tiếng Trung) | **Bản Phục Cổ Đả Kim 10 Phái (GS-468)**: 10 phái (có Mộ Dung), Thần Khí 15 dòng, Full bộ `Chân·Trùng Lâu` & `Trùng Lâu·Phản/Triệu/Quy` 16 dòng, `Kiều Phong Chi Hồn` & `Hào Hiệp Ấn`. |
| **08** | **2012 – 2014** | `E:\games\TLBB\winner\CLIENT` | `E:\games\TLBB\winner\TLBB` | 0.85 Winner<br>*(1.00.00)* | **Client:** x86 · **Server:** ELF 32-bit<br>**Server:** ELF 32-bit 86 MB, còn tên hàm; lõi Sohu 0.85 gốc (giống bản 03)<br>**Client:** `Bin\Game.exe` x86 v0.31.0.0, build 2009/03, 1,2 MB, nén ASPack — Ogre + CEGUI + LuaPlus, D3D9 | 🇻🇳 **Việt hóa Toàn Diện (~95% – 100%)**<br>• **UI/Item:** Client `100%` / Server `99.8%` VN<br>• **Hội thoại NV:** Client `100%` / Lua `81.6%` VN (`4.456` file)<br>• **Hình ảnh (`Material.axp`):** **Đã VH 100%** (Địa danh bản đồ `Hoàng Long Phủ, Lạc Dương...`, nút `GIÁM`, `TRẬN/HOẠT`, `Sự kiện đặc sắc`) | **Bản 0.85 Winner 9 Phái**: Client giải nén sẵn toàn bộ thư mục `Data\Config.axp\` & `Interface.axp\`; tích hợp Thần Khí `(Thần)` & Full 10 món `(Thần) Trùng Lâu` (9★, 9 dòng). |
| **09** | **2013 – 2015** | `E:\games\TLBB\TLBB chuyen sinh\Client` | `E:\games\TLBB\TLBB chuyen sinh\tlbb` | Chuyển Sinh<br>*(2.00.0000)* | **Client:** x86 · **Server:** ELF 32-bit<br>**Server:** ELF 32-bit 86 MB, còn tên hàm; lõi Sohu 0.85 gốc; billing Java (`Billing_Clear.jar`)<br>**Client:** `Bin\Game.exe` x86 v0.31.0.0, build 2009/03, 1,2 MB, nén ASPack — Ogre + CEGUI + LuaPlus, D3D9, 13 DLL `Plugin_*`, hook `EasyHook.dll` | 🇻🇳 **Việt hóa Toàn Diện (~92% – 100%)**<br>• **UI/Item:** Client `100%` / Server `99.7%` VN<br>• **Hội thoại NV:** Client `100%` / Lua `77.5%` VN (`5.185` file)<br>• **Hình ảnh (`Material.axp`):** **Đã VH 100%** (Địa danh bản đồ `tga_minimap_icon1..2`, nút `GIÁM`, `TRẬN/HOẠT`, `Sự kiện đặc sắc`) | **Bản Chuyển Sinh Siêu Cấp**: Ngọc Kép C9·C9 (+32.000 Kháng, +250 Giảm kháng); bộ `Siêu Cấp.Song Long Trùng Lâu +15` (16 dòng, **+170.000 HP & +13.000 4 hệ/món**) và `Hoàng Kim Bá Vương`. |
| **10** | **2015 – 2018** | `E:\games\TLBB\TGS\CLIENT` | `E:\games\TLBB\TGS\tlbb` | Túy Giang Sơn<br>*(XueWu 1.1222)* | **Client:** x86 · **Server:** ELF 32-bit<br>**Server:** ELF 32-bit 17 MB, **nén UPX** (không đọc được tên hàm) + `FoxScriptEngine.so`<br>**Client:** `Bin\Game.exe` x86 v0.85.0.0, build 2009/03, 3,0 MB, đã gỡ vỏ (LoveBoom) — Ogre + CEGUI + LuaPlus, D3D9, 9 DLL `Plugin_*` | 🟧 **Việt hóa UI/Ảnh 100% — Lua Server 14.7%**<br>• **UI/Item:** Client `99.9%` / Server `99.7%` VN<br>• **Hội thoại NV:** Client `100%` VN / Lua `14.7%` VN (`5.097` file, chỉ dịch script NPC chính, script nền còn CN)<br>• **Hình ảnh (`Material.axp`):** **Đã VH 100%** (Địa danh bản đồ, `Trận/Hoạt`, `Phù Lục`, `Hoạt động ngày`) | **Bản Túy Giang Sơn MaxLv 255**: 10 phái, Vũ khí Cấp 150 (19★), Full bộ `Chân-Trùng Lâu` & `Phản/Triệu/Quy`, `Long Văn` (+50% HP), `Anh Đào Bố Đinh` (+20% HP) & `Hào Hiệp Ấn`. |
| **11** | **2017 – 2019** | `E:\games\TLBB\TLBB 3.6 OFFLINE\Client TLBB` | `E:\games\TLBB\TLBB 3.6 OFFLINE\tlbb` | Cầm Long 3.61<br>*(3.61.6603)* | **Client:** x86 · **Server:** ELF 32-bit<br>**Server:** ELF 32-bit 86 MB, còn tên hàm; lõi Sohu 0.85 gốc (giống bản 03)<br>**Client:** `Bin\Game.exe` x86 v0.31.0.0, build 2010/03, 1,3 MB, nén ASPack — Ogre + CEGUI + LuaPlus, D3D9 | 🇻🇳 **Việt hóa Toàn Diện (~98% – 100%)**<br>• **UI/Item:** Client `100%` VN / Server `38.3%` VN (Item dùng phải/trang bị dịch 100%, chú thích cột phụ để CN)<br>• **Hội thoại NV:** Client `100%` / Lua `97.6%` VN (`5.381` file)<br>• **Hình ảnh (`Material.axp`):** **Đã VH 100%** (Địa danh bản đồ, `Trận/Hoạt`, `Thuấn Ảnh Phù Lục`, `Đặc biệt hôm nay`) | **Bản Cầm Long Thức 3.61**: Có TK `Mã Nhã Chi Linh` (**+1.500 4 hệ**), Ngọc Kép C9·9 (**+1.020 Hỏa, +320 Thể, +162 Giảm kháng**) & 5 món `Chân·Trùng Lâu` (`Seg=4243`). |
| **12** | **2017 – 2019** | `E:\games\TLBB\TLBB 3D OFFLINE 3.63\Thien Long 3D\Thien Long Gate` | `E:\games\TLBB\TLBB 3D OFFLINE 3.63\tlbb` | Thiên Long 3D<br>*(3.63.0823)* | **Client:** x86 · **Server:** ELF 32-bit<br>**Server:** ELF 32-bit 10 MB, **nén UPX** + `FoxScriptEngine.so`; billing riêng<br>**Client:** `Bin\Game.exe` x86 v0.31.0.0, build 2010/03, 1,3 MB, nén ASPack — Ogre + CEGUI + LuaPlus, D3D9 | 🇻🇳 **Việt hóa Toàn Diện (~86% – 100%)**<br>• **UI/Item:** Client (nhúng `OgreMain.dll`) `~99%` VN / Server `63.1%` VN<br>• **Hội thoại NV:** Client `~99%` VN / Lua `85.9%` VN (`5.875` file)<br>• **Hình ảnh (`Material.axp`):** **Đã VH 100%** (Đồng bộ 100% bộ ảnh Tiếng Việt với `STT 11`: Địa danh bản đồ, `Trận/Hoạt`, `Phù Lục`, `Hoạt động`) | **Bản Thiên Long 3D Gate 3.63**: Trần Ngọc C7 (`Hồng Bảo Thạch C7` **+534 Thể lực**, Ngọc Kép C7-7 +290 Hỏa & +90 Giảm kháng), 6 món `Chân·Trùng Lâu` (`Seg=4321`, +200 4 hệ) kích 2 Set ẩn (+20% HP, +4.799 Né, +5.277 CX, +89 Hội), `Kim Lan Lệnh` (**+66% HP**). |
| **13** | **2018 – 2020** | `E:\games\tlbb_draft\TLBB_manda\TLBB\Client` | `E:\games\tlbb_draft\TLBB_manda\TLBB\filetlbb\tlbblãou` | Mạn Đà 3.3<br>*(1.00.000)* | **Client:** x86 · **Server:** ELF 32-bit<br>**Server:** ELF 32-bit **427 MB**, đã strip; lõi mở rộng **XYJ** (13 hàm `XYJ_*`, 1.239 hàm `LuaFn*`); billing riêng<br>**Client:** `Bin\Game.exe` x86 v0.85.0.0, build 2021/07, 3,0 MB, đã gỡ vỏ (LoveBoom) + vỏ `.Silvana` — Ogre + CEGUI + LuaPlus, D3D9, 12 DLL `Plugin_*` | 🟧 **Việt hóa Client & Ảnh 100% — Server CN**<br>• **UI/Item:** Client `99.9%` VN / Server `0.2%` VN (Server giữ bảng CN gốc)<br>• **Hội thoại NV:** Client `100%` VN / Lua `2.4%` VN (`4.641` file, chỉ Việt hóa NPC sự kiện chính)<br>• **Hình ảnh (`Material.axp`):** **Đã VH 100%** (Địa danh bản đồ `Hoàng Long Phủ, Đại Lý...`, `Trận/Hoạt`, `Hoạt động đặc biệt`) | **Bản Mod Mạn Đà Sơn Trang**: Nền 3.3 mở khóa bộ `Chân·Trùng Lâu` 16 dòng (`Seg=2152`, +260 4 hệ, +80 Giảm kháng, +600 tiềm năng/món) và `Trùng Lâu·Phản/Triệu/Quy` (`Seg=2153`, +280 4 hệ). |
| **14** | **2019** | `E:\games\TLBB\TLBB 3.78\Client` | `E:\games\TLBB\TLBB 3.78\tlbb` | Tinh Kiếm 3.78<br>*(3.78.5000)* | **Client:** x86 · **Server:** ELF 32-bit<br>**Server:** ELF 32-bit 86 MB, còn tên hàm; lõi Sohu 0.85 gốc + `libmyodbc3.so` (không có `FoxScriptEngine.so`)<br>**Client:** `Bin\Game.exe` x86 v0.31.0.0, build 2009/03, 1,2 MB, nén ASPack — Ogre + CEGUI + LuaPlus, D3D9 | 🇻🇳 **Việt hóa Text ~99% — Ảnh Bán Việt Hóa (~60%)**<br>• **UI/Item:** Client (`.packed` trong `Config.axp`) `~99%` / Server `98.7%` VN<br>• **Hội thoại NV:** Client `99.5%` / Lua `89.1%` VN (`4.632` file)<br>• **Hình ảnh (`Material.axp`):** **Bán VH** (Địa danh bản đồ `tga_minimap_icon1..2` & vòng `Trận/Hoạt` đã VH, nhưng chữ `瞬影符箓` & nút `今日特殊活动` còn CN) | **Bản TLBB 3.78 Tinh Kiếm Việt Hóa**: Ngọc Kép C9-9 (+350 Hỏa & +150 Giảm kháng), `Long Văn Cấp 80 Max` (**+629 Hỏa công, +50% HP, +38 Giảm kháng**), `Ngự Dao Bàn` (**+50% HP/MP, +160 4 Giảm kháng**), `Thái Cổ Phiêu Vũ` (+50% HP) & Đồ chế 150. |
| **15** | **2019 – 2021** | `E:\games\TLBB\TLBB 3.6\client` | `E:\games\TLBB\TLBB 3.6\tlbb` | TLBB 3.6 VH<br>*(3.60.0000)* | **Client:** x86 · **Server:** ELF 32-bit<br>**Server:** ELF 32-bit 10 MB, **nén UPX** + `FoxScriptEngine.so`<br>**Client:** `Bin\Game.exe` x86 v0.31.0.0, build 2009/03, 1,2 MB, nén ASPack — Ogre + CEGUI + LuaPlus, D3D9 | 🇻🇳 **Việt hóa Toàn Diện (~90% – 100%)**<br>• **UI/Item:** Client `99.9%` / Server `99.8%` VN<br>• **Hội thoại NV:** Client `100%` / Lua `72.7%` VN (`5.890` file)<br>• **Hình ảnh (`Material.axp`):** **Đã VH 100%** (Địa danh bản đồ, `Trận/Hoạt`, `Thuấn Ảnh Phù Lục`, `Mộ Dung Thế Gia`, `Đặc biệt hôm nay`) | **Bản TLBB 3.6 Việt Hóa (12 Phái)**: Ngọc C9 Buff cao (**+420 Hỏa/Độc, +513 Thể lực, +33.080 HP**), khảm ngọc vào cả `Bách Bảo Nang/Rương` 20 dòng; TK 102 `Phù Sinh` 9★ 16 dòng (`Seg=3009`) & 11 món `Chân-Trùng Lâu`. |
| **16** | **2020 – 2022** | `E:\games\tlbb_draft\TLBB_hj_ko_pack\TLBB\客户端\怀旧源端客户端` | `E:\games\tlbb_draft\TLBB_hj_ko_pack\TLBB\手工端\手工端\tlbb` | Hoài Cựu Gốc<br>*(0.05.3334)* | **Client:** x86 · **Server:** ELF 64-bit<br>**Server:** ELF **64-bit** 7,9 MB, còn tên hàm; build lại từ mã nguồn + `libFoxScriptEngine.so`<br>**Client:** `Bin\Game.exe` x86 v1.0.0.0, build 2022/12, 5,2 MB — Ogre + CEGUI + LuaPlus, D3D9 | 🇨🇳 **Nguyên bản Tiếng Trung (0% VN)**<br>• **UI/Item:** Client `0%` / Server `0.2%` VN (`100%` GBK)<br>• **Hội thoại NV:** Client `0%` / Lua `0%` VN (`4.717` file CN)<br>• **Hình ảnh (`Material.axp`):** `0%` VN (`100%` ảnh gốc ChangYou Hoài Cựu Tiếng Trung) | **Bản ChangYou Hoài Cựu Gốc (XJL7796)**: 9 phái chuẩn Hoài Cựu, `Config.axp` 99% văn bản thô; có Bộ 3 món `Thiên Giám` (Slot 19–21), `Chân-Trùng Lâu Liên & Ngọc` 13 dòng (+83 4 hệ). |
| **17** | **2022 – 2023** | `E:\games\TLBB\TLBB-HJ\TLBB2010Origin` | `E:\games\TLBB\TLBB-HJ\tlbb-docker` | Hoài Cựu 2010<br>*(0.05.3334)* | **Client:** x86 · **Server:** ELF 64-bit<br>**Server:** ELF **64-bit** 7,9 MB, còn tên hàm; build lại từ mã nguồn + hook `PiPi.so`; billing riêng<br>**Client:** `Bin\Game.exe` x86 v1.0.0.0, build 2022/12, 5,2 MB — Ogre + CEGUI + LuaPlus, D3D9 | 🇻🇳 **Việt hóa Toàn Diện (~98% – 100%)**<br>• **UI/Item:** Client `99.2%` / Server `97.0%` VN<br>• **Hội thoại NV:** Client `98.4%` / Lua `100.0%` VN (`4.726` file)<br>• **Hình ảnh (`Material.axp`):** **Đã VH (~85%)** (Đã VH `Trận/Hoạt`, `Đặc biệt hôm nay`, ẩn chữ Hán trên `tga_minimap_icon` bản đồ) | **Bản Hoài Cựu 2010 Origin Việt Hóa**: Đồng bộ cấu trúc dữ liệu với `STT 16` nhưng đã Việt hóa hoàn chỉnh giao diện 2010, vận hành kèm hệ thống `Thiên Giám`, `Võ Ý` & `Thú Hồn`. |
| **18** | **2022 – 2023** | `E:\games\TLBB\暗黑群服HoaiNiem\暗黑群服` | `E:\games\TLBB\暗黑群服HoaiNiem\tlbb` | Ám Hắc 12P<br>*(3.x Mod)* | **Client:** x86 · **Server:** ELF 32-bit<br>**Server:** ELF 32-bit 2 MB, **nén UPX**; thư mục `ServerBD/` chứa dữ liệu hệ thống mở rộng (Thú hồn, Ngoại trang, 3v3…)<br>**Client:** `Bin\Game.exe` x86 v0.85.0.0, build 2021/07, 3,0 MB, đã gỡ vỏ (LoveBoom) + vỏ `.Silvana` — Ogre + CEGUI + LuaPlus, D3D9, 16 DLL `Plugin_*` | 🇨🇳 **Nguyên bản Tiếng Trung (0% VN)**<br>• **UI/Item:** Client `0%` / Server `0.2%` VN (`100%` GBK)<br>• **Hội thoại NV:** Client `0%` / Lua `0%` VN (`4.764` file CN)<br>• **Hình ảnh (`Material.axp`):** `0%` VN (`100%` ảnh Tiếng Trung) | **Bản Ám Hắc Quần Phục (21 Ô Trang Bị)**: 12 phái, mở **6 ô Thiên Giám Linh Vũ (Slot 19–24)** + `Bách Bảo Nang/Rương` 20 dòng + **5 món `Chí Tôn·Trùng Lâu` (`Seg=5004`, +493 4 hệ, +160 Giảm kháng)** + **5 món `Chân·Trùng Lâu` (`Seg=2152`, +600 tiềm năng)**. |
| **19** | **2022 – 2024** | `E:\games\tlbb_lee\CLIENT` | `E:\games\tlbb_lee\tlbb-docker\tlbbsrc1510\tlbbsrc` | ChangYou 3.72<br>*(0.05.3336)* | **Client:** x86 · **Server:** ELF 64-bit<br>**Server:** ELF **64-bit** 15,6 MB, còn tên hàm; build từ mã nguồn `tlbbsrc1510` (1.652 hàm `LuaFn*`, 3 hàm `XYJ_*`); billing riêng<br>**Client:** `Bin\Game.exe` x86 v1.0.0.0, build 2022/12, 5,6 MB — Ogre + CEGUI + LuaPlus, D3D9, 5 DLL `Plugin_*`, hook `VERSION.dll` | 🇻🇳 **Việt hóa Toàn Diện (~95% – 100%)**<br>• **UI/Item:** Client (`Data\Config\`) `100%` / Server `78.5%` VN<br>• **Hội thoại NV:** Client `100%` / Lua `99.7%` VN (`5.256` file)<br>• **Hình ảnh (`Material4.axp`):** **Đã VH 100%** (Gói `Material4.axp` nạp đè bản đồ Tiếng Việt `Hoàng Long Phủ, Đại Lý...`, `Trận/Hoạt`, `Phù Lục`, `Mộ Dung`) | **Bản 129 ChangYou 3.72 Mở Rộng (`tlbb_lee`)**: 11 phái (có Quỷ Cốc), TK Luyện Hồn `Phù Sinh Quan Khích`, Mũ `Siêu Cấp Tai Thỏ` 9★, mở thêm `Chân-Trùng Lâu Uyển/Thủ/Ngoa` (`Seg=5007`, **+320 4 hệ/món**), `Tụ Nghĩa Lệnh` (+50% HP). |
| **20** | **2022 – 2024** | `E:\games\tlbb_draft\tlbb129\2.Client` | `E:\games\tlbb_draft\tlbb129\tlbb` | ChangYou 3.72<br>*(0.05.3336)* | **Client:** x86 · **Server:** ELF 64-bit<br>**Server:** ELF **64-bit** **462 MB**, đã strip (1.360 hàm `LuaFn*`) + hook `Serverhook.so`, `libmysqlclient.so`<br>**Client:** `Bin\Game.exe` x86 v1.0.0.0, build 2022/12, 5,6 MB — Ogre + CEGUI + LuaPlus, D3D9, 5 DLL `Plugin_*` | 🇻🇳 **Việt hóa Toàn Diện (~90% – 99%) — đang hoàn thiện, đo lại 07/11/2026**<br>• **UI/Item:** Client (`Data\Config\`) `95.1%` dòng bảng không còn chữ Hán (327 bảng, 50 bảng còn dòng Hán) / Server (`Public/Config`) `77.6%` dòng (`51.149/228.305` dòng còn chữ Hán, 98/199 bảng — nhiều nhất `CommonItem`, `DiaowenInfo`, `ZongmenTalent`, `MenpaiMifaData`)<br>• **Hội thoại NV:** Client Lua giao diện `99.9%` chuỗi VN (806 file, 6 file còn Hán) / Server Lua `99.7%` chuỗi VN (`5.195` file, 15 file còn Hán)<br>• **Hình ảnh:** vá trực tiếp vào `Material*.axp` & `Scene.axp` bằng `tools/axppatch.py` (`3.379` ảnh trong `tools/vh_textures`, gồm bản đồ `Lạc Dương`, `Thúc Hà Cổ Trấn`); **không** dùng `Material4.axp` nạp đè (client không ưu tiên file rời). Còn ảnh chứa chữ Hán chưa vẽ lại: ảnh hướng dẫn/sự kiện, 8 nhóm bản đồ, ~84 ảnh nền đăng nhập | **Bản 129 ChangYou 3.72 Chuẩn (`tlbb129`) — repo phát triển riêng (GitHub private `nguyencaohuynhhau/tlbb129`, VM CentOS 9; server chạy trên VM ở máy hieu-pc, client nối qua Tailscale, cổng `7385/3732` từ 18/11 vì Docker hoixua giữ `7384/3731`)**: 11 phái, 6 món `Chân·Trùng Lâu` kích **2 Bộ Ẩn Trùng Lâu: `Thiên Thương` (Set 183: Liên/Giới/Ngọc) & `Thiên Hựu` (Set 208: Giáp/Kiên/Đai)**, Đồ Chế 116–126 ở Uyển/Thủ/Hài, Mũ `Siêu Cấp Tai Thỏ`; kèm launcher/GM tool Việt hóa. |
| **21** | **2024** | `E:\games\TLBB\TLBB PB14P2024\Client14P2024` | `E:\games\TLBB\TLBB PB14P2024\tlbb` | 14 Phái 2024<br>*(1.4.11.12)* | **Client:** x86 · **Server:** ELF 32-bit<br>**Server:** ELF 32-bit **427 MB** (`Server1111`), còn tên hàm; lõi mở rộng **XYJ** — cùng họ TLBBV2<br>**Client:** `Bin\Game.exe` x86 v0.31.0.0, build 2009/03, 3,0 MB, đã gỡ vỏ (LoveBoom) + vỏ `.Silvana` — Ogre + CEGUI + LuaPlus, D3D9, 24 DLL `Plugin_*` | 🟧 **Việt hóa Client & Ảnh 100% — Server CN**<br>• **UI/Item:** Client `100%` VN / Server `0.1%` VN (Server giữ nguyên bảng CN)<br>• **Hội thoại NV:** Client `100%` VN / Lua `5.2%` VN (`5.705` file, chỉ Việt hóa NPC chức năng chính)<br>• **Hình ảnh (`Material.axp`):** **Đã VH 100%** (Địa danh bản đồ `Hoàng Long Phủ, Đại Lý...`, `Trận/Hoạt`, `Phù Lục`, `Đặc biệt hôm nay`) | **Bản 14 Môn Phái Hoàn Chỉnh 2024**: Đầy đủ 14 phái, Ngọc Tinh Khiết C9 (+350 Hỏa/Độc), 5 món `Chân·Trùng Lâu` (`Seg=4323`/`4324`, +221 4 hệ), bộ `Trùng Lâu·Phản/Triệu/Quy` (+100 4 hệ) & Đồ chế 150 (`Seg=1142..1150`). |
| **22** | **2024 (10/2024)** | `E:\games\TLBB\4.TLBB HJ64\1. Client LL 2.7` | `E:\games\TLBB\4.TLBB HJ64\3. Source\1. tlbb1` | Hoài Cựu v2.7<br>*(0.07.7507)* | **Client:** x64 (cả `Bin` lẫn `Bin64`) · **Server:** ELF 64-bit<br>**Server:** ELF **64-bit** `Server1` 16 MB, đã strip; logic nằm ở `libNewServer.so`/`libNewWorld.so`/`libNewLogin.so`… (1.557 hàm `LuaFn*`); mã nguồn gốc trong `tlbb.tar.gz`<br>**Client:** `Bin\Game.exe` x64 v1.0.0.0, build 2024/10, 7,7 MB — Ogre + CEGUI + LuaPlus, D3D11 + D3D9 | 🟨 **Việt hóa Text 100% — Ảnh Bản Đồ Còn CN (~50%)**<br>• **UI/Item:** Client (`Data\Config\`) `99.9%` / Server `99.7%` VN<br>• **Hội thoại NV:** Client `100%` / Lua `99.4%` VN (`5.097` file)<br>• **Hình ảnh (`Material.axp`):** **Bán VH** (`Trận/Hoạt` & `Đặc biệt hôm nay` đã VH, nhưng địa danh bản đồ `tga_minimap_icon1..2` còn nguyên chữ Hán `黄龙府, 苏州, 大理, 洛阳`) | **Bản Hoài Cựu 64-bit Lưu Quang (9 Phái)**: Cả Client (`Bin64`) và Server đều chạy Native 64-bit; có 5 món `Chân-Trùng Lâu` 9★, `Phiến Đúc 140` (`Seg=399`) & Bộ 3 món `Thiên Giám`. |
| **23** | **2024 (10/2024)** | `E:\games\TLBB\TLBB-HJ-10P-64bit\CLIENT` | `E:\games\TLBB\TLBB-HJ-10P-64bit\tlbb\tlbb1` | Hoài Cựu 10P<br>*(0.07.7507)* | **Client:** x64 (cả `Bin` lẫn `Bin64`) · **Server:** ELF 64-bit<br>**Server:** ELF **64-bit** `Server1` 16 MB + `libNew*.so` (giống bản 22) + hook `libtlbb_hook.so`<br>**Client:** `Bin\Game.exe` x64 v1.0.0.0, build 2024/10, 7,7 MB — Ogre + CEGUI + LuaPlus, D3D11 + D3D9 | 🇻🇳 **Việt hóa Toàn Diện (~99% – 100%)**<br>• **UI/Item:** Client (`Data\Config\`) `100%` / Server `99.8%` VN<br>• **Hội thoại NV:** Client `100%` / Lua `97.9%` VN (`5.084` file)<br>• **Hình ảnh (`Material.axp`):** **Đã VH 100%** (Đã Việt hóa cả địa danh bản đồ `Hoàng Long Phủ, Tô Châu, Đại Lý, Lạc Dương`, `Trận/Hoạt` & `Đặc biệt hôm nay`) | **Bản Hoài Cựu 64-bit 10 Phái (Mộ Dung)**: Nâng cấp từ nhánh v2.7 64-bit lên 10 môn phái, mở thêm vũ khí `150 Chú Tạo` (`Seg=400`), 5 món `Chân - Trùng Lâu` & Bộ 3 món `Thiên Giám`. |
| **24** | **2024 (10/2024)** | `E:\games\TLBB\tlbb2.7-vh\CLIENT` | `E:\games\TLBB\tlbb2.7-vh\tlbb2.7-24.10\home\tlbb1` | Hoài Cựu v2.7<br>*(0.07.7507)* | **Client:** x64 (cả `Bin` lẫn `Bin64`) · **Server:** ELF 64-bit<br>**Server:** ELF **64-bit** `Server1` 16 MB + `libNew*.so` (giống bản 22)<br>**Client:** `Bin\Game.exe` x64 v1.0.0.0, build 2024/10, 7,7 MB — Ogre + CEGUI + LuaPlus, D3D11 + D3D9 | 🇻🇳 **Việt hóa Toàn Diện (~98% – 100%)**<br>• **UI/Item:** Client (`Data\Config\`) `97.1%` / Server `97.4%` VN<br>• **Hội thoại NV:** Client `100%` / Lua `99.7%` VN (`5.172` file)<br>• **Hình ảnh (`Material123456.axp`):** **Đã VH 100%** (Địa danh bản đồ `tga_minimap_icon1..2`, `Trận/Hoạt` & `Đặc biệt hôm nay` đều đã Việt hóa) | **Bản Hoài Cựu 64-bit v2.7 Việt Hóa (`24.10`)**: Việt hóa toàn diện giao diện, dữ liệu và hình ảnh của nhánh Hoài Cựu 64-bit v2.7 trên cả thư mục `Data\Config` và `Material123456.axp`. |
| **25** | **2024 (10/2024)** | `E:\games\TLBB\tlbb-10p-vogioi\CLIENT` | `E:\games\TLBB\tlbb-10p-vogioi\tlbb1\tlbb1` | 10P Vô Giới<br>*(0.07.7507)* | **Client:** x86 (`Bin`) + x64 (`Bin64`) · **Server:** ELF 64-bit<br>**Server:** ELF **64-bit** `Server1` 16 MB + `libNew*.so` (giống bản 22) + plugin `PluginServer.so`/`PluginWorld.so`/`PluginLogin.so`<br>**Client:** `Bin\Game.exe` x86 v1.0.0.0, build 2024/10, 6,8 MB; `Bin64\Game.exe` x64 v1.0.0.0, build 2024/10, 7,7 MB — Ogre + CEGUI + LuaPlus, D3D11 + D3D9, 3 DLL `Plugin_*` | 🟨 **Việt hóa Text ~99% — Ảnh CN 0%**<br>• **UI/Item:** Client (`Data\Config\`) `99.0%` / Server `97.8%` VN<br>• **Hội thoại NV:** Client `100%` / Lua `97.7%` VN (`5.035` file)<br>• **Hình ảnh (`Material1.axp`):** `0%` VN (Bản đồ `黄龙府, 苏州, 大理`, vòng `珍/活` và nút `今日特殊活动` đều còn nguyên chữ Hán) | **Bản Hoài Cựu 10 Phái Vô Giới**: Nâng cấp `Seg=100` giúp 5 món `Trùng Lâu` thường mở **13 dòng (+32.221 HP, +110 4 hệ/món)** mạnh hơn cả bản Chân 9 dòng, kèm Bộ `Tịch Diệt Ảo Phật`. |
| **26** | **2024 – 2025** | `E:\games\TLBB\tlbb-origin-skyway\TLBBOrigin` | `E:\games\TLBB\tlbb-origin-skyway` | Origin Skyway<br>*(0.05.3334)* | **Client:** x86 · **Server:** không có server<br>**Server:** Không có server (chỉ có client + bộ cài)<br>**Client:** `Bin\Game.exe` x86 v1.0.0.0, build 2022/12, 1,2 MB, **làm rối tên section** — Ogre + CEGUI + LuaPlus, D3D9 | 🇻🇳 **Việt hóa Thương Mại (Gói Bảo Vệ `TLBBOrigin`)**<br>• **UI/Item & Quest:** Nhúng & mã hóa trong `Bin\OgreMain.dll` (`78.6 MB`, đã Việt hóa giao diện thương mại)<br>• **Hình ảnh (`Material*.axp`):** Màn hình đăng nhập Việt hóa (`Thiên Long Bát Bộ / Game4You`), gói `Material1.axp` mã hóa header `TLBBOrigin` | **Bản Origin Skyway**: Client ẩn/đóng gói `Config.axp` & `Interface.axp` vào `OgreMain.dll`; Server mở Quạt chế 100 `Ngoạ Long` (`Seg=100`, +83 4 hệ) & `Chân-Trùng Lâu Liên/Ngọc` 13 dòng. |
| ~~**27**~~ | **2026 (08 → 31/10)** | ~~`E:\games\TLBB\Skynet_bot_ai\CLIENT`~~ *(đã xoá hẳn 15/11)* | ~~`E:\games\TLBB\Skynet_bot_ai\ubuntu`~~ *(đã xoá hẳn 15/11)* | Skynet Bot AI<br>*(0.08.0207, chụp 31/10)* | **Client:** x86 (`Bin`) + x64 (`Bin64`) · **Server:** 64-bit (skynet)<br>**Đã gộp vào STT 28 và xoá hẳn toàn bộ thư mục `E:\games\TLBB\Skynet_bot_ai` (client, VM, server) ngày 15/11/2026.** Cùng VM với STT 28 nhưng chụp sớm hơn (31/10). So md5 trước khi xoá: **client** không có file nào chỉ bản 27 có (trừ log), khác 3 file `StrDictionary.txt`, `BeHit.txt`, `VDA_M.font` (STT 28 sửa 03/11); **server** `ubuntu` không có file nào riêng, 25 file khác đều là bản cũ của các sửa 03/11 và 18/20 file còn nguyên trong STT 28 dưới dạng `.truoc-*-20261103` (2 file còn lại: `GameServer/CLAUDE.md` chỉ thiếu phần ghi 03/11, `test_brain_p19.lua` khác 2 dòng). Bản gốc 08/2026 (`ubuntu.tar.gz`, bot thử nghiệm) đã lưu ở `Skynet-bot\server_backup\ubuntu.tar.gz` | — | Bot Phase 21 (`bot_brain` v20) + Việt hóa server, **chưa có** các sửa 03/11. Xem STT 28. |
| **28** | **2026 (03/11)** | `E:\games\TLBB\Skynet-bot\CLIENT` | `E:\games\TLBB\Skynet-bot\ubuntu` *(= `/home/ubuntu` của VM Skynet, IP `192.168.200.128`; khớp md5 100% ngày 15/11. Từ 15/11 VM chạy trên máy hieu-pc, bản VM `SERVER-Skynet` ở máy dev đã tắt; repo là nguồn chính, đẩy lên VM bằng `tools/deploy.py`)* | Skynet Bot AI<br>*(0.08.0207, chụp 03/11)* | **Client:** x86 (`Bin`) + x64 (`Bin64`) · **Server:** 64-bit (skynet)<br>**Server:** Framework **skynet** 64-bit (Lua 5.4) trên Ubuntu 22.04, không phải lõi Sohu; 5 tiến trình `GameServer/framework/*_tlbb_N` (Game 2: cổng 5733 login, 5734 game, 6002 console; Manager 8, DataCenter 9, Tool 6, Span 4), MongoDB (`tlbb.character`) + MQTT; vẫn còn khoá `luaclib/llicense.so`. Cùng VM với STT 27, chụp sau. Repo git: `github.com/nguyencaohuynhhau/Skynet-bot` (private); sao lưu gs + MongoDB ở `Skynet-bot\server_backup`, kèm bản gốc 08/2026 (`Skynet-bot\server_backup\ubuntu.tar.gz`). STT 27 (bản chụp 31/10) đã gộp vào đây<br>**Client:** `Bin\Game.exe` x86 v1.0.0.0, build 2001/08 (dấu thời gian giả), 9,0 MB; `Bin64\Game.exe` x64 v1.0.0.0, build 2026/04, 10,4 MB — Ogre + CEGUI + LuaPlus, D3D11 + D3D9, 2 DLL `Plugin_*`; `Game.exe` và `UI_CEGUI.dll` trùng md5 STT 27. Khác STT 27 ở 3 file sửa ngày 03/11: `StrDictionary.txt` (chữ PK), `BeHit.txt` + `VDA_M.font` (font kỹ năng) | 🟧 **Việt hóa Text Client 100% — Server đang Việt hóa — Ảnh CN 0%**<br>• **UI/Item:** Client (`Data\Config\`) `99.9%` VN / Server: tên NPC/quái, trân thú, tên bot, chat bot đã VN (gửi VISCII qua `viet_text`), bảng `configs\` phần lớn còn CN<br>• **Hội thoại NV:** Client `100%` VN / `Game_2\Script`: mới VN một số NPC (Tả/Hữu Hộ Pháp, Truyền Tống, GM tool)<br>• **Hình ảnh (`Material.axp`):** `0%` VN (Địa danh bản đồ `黄龙府, 苏州`, `珍/活` & `今日特殊活动` nguyên bản Tiếng Trung) | **STT 27 + các sửa ngày 03/11 (Bot Phase 21, `bot_brain` v22)**: ~200–270 bot tự sinh lúc khởi động (`services/robot/bot_autostart.lua`), chia vai trò train/reserve/gate/market/war; tự cày đúng bãi theo cấp, bám cấp/đồ/ngọc người chơi thật, nhận mời tổ đội (chỉ người thật), theo đội, phản đòn PK, chat tổ đội tiếng Việt, đi phụ bản, săn boss thế giới, chuyển vùng theo cấp, bang chiến Kính Hồ, bày sạp Lạc Dương. Tên bot 50% kiếm hiệp tiếng Việt. Thêm so với STT 27: người chơi khiêu chiến bot ở lôi đài Lạc Dương (phó bản lôi đài thật, đánh tới chết), bot PK đánh xa (giữ khoảng cách, thả diều), 3 phái mới 10 Mán Đà / 11 Ác Nhân Cốc / 12 Cô Tô Mộ Dung (24 bot đã đổi phái), người chơi mới không bị cấp guid trùng dải bot, `run.sh` chờ Tool6 sẵn sàng rồi mới bật Game. Code bot `services/robot/bot_*.lua` 12 file, ~10.500 dòng; ghi chép `ubuntu\GameServer\CLAUDE.md` (1.149 dòng). Server so với STT 27: 25 file khác, 34 file thêm (bản lưu `.truoc-*`, test, json), không thiếu file nào. **Sau bản chụp 03/11:** repo vẫn phát triển (181 commit tới 18/11/2026): tách `bot_steps.lua` / `bot_common.lua`, bot bỏ quái khi máu dưới 25 %, dùng thuốc thật, khống chế và chiêu đánh lan theo phái, bộ test `tests/` + `tools/bottest.py`. Các số đo trong hàng này vẫn là của bản 03/11. |
| **29** | **2026 (Mới nhất)** | `E:\games\TLBB\Level Up Games\Thien Long Origin` | `E:\games\tlbb_lee\tlbb-docker\tlbbsrc1510\tlbbsrc` | Origin Official<br>*(0.03.0830)* | **Client:** x86 · **Server:** ELF 64-bit<br>**Server:** Dùng chung server `tlbbsrc1510` của bản 19 (ELF 64-bit 15,6 MB)<br>**Client:** `Bin\Game.exe` x86 v1.0.0.0, build 2026/09, 4,6 MB — Ogre + CEGUI + LuaPlus, D3D9 | 🇻🇳 **Việt hóa Toàn Diện (~98% – 100%)**<br>• **UI/Item:** Client (`.packed`) `~100%` / Server `78.5%` VN<br>• **Hội thoại NV:** Client (`.packed`) `~100%` / Lua `99.7%` VN (`5.256` file)<br>• **Hình ảnh (`Material.axp`):** **Đã VH 100% (Bản đồ HD mới)** — Vẽ trực tiếp chữ Tiếng Việt có dấu (`Lâu Lan, Đại Uyển, Tinh Túc Hải, Đôn Hoàng...`) lên toàn bộ 20 mảnh `jpg_WorldMap00..19.dds`, kèm `Trận/Hoạt` & `Đặc biệt hôm nay` | **Bản Thương Mại Level Up Games (Thien Long Origin)**: Client mã hóa `.packed` (238 file trong `Config.axp` & 464 file trong `Interface.axp`); cấu trúc trang bị đồng bộ với nhánh ChangYou 3.72 Mở Rộng (`STT 19`). |
| **30** | **2025 – 2026 (Chính Thức VNG)** | `E:\games\TLBB\TanThienLong` | *Chính thức VNG (Client-only / Kết nối máy chủ VNG hoặc Server 3.7x)* | Tân Thiên Long 3D<br>*(3.71.5720)* | **Client:** x86 (`Bin`) + x64 (`Bin64`) · **Server:** không có server<br>**Server:** Không có server (client chính thức VNG)<br>**Client:** `Bin\Game.exe` x86 v0.85.0.0, build 2026/10, 15,1 MB; `Bin64\Game.exe` x64 v0.85.0.0, build 2026/10, 17,2 MB — Ogre + CEGUI + LuaPlus, D3D11 + D3D9 | 🇻🇳 **Việt hóa Chính Thức VNG 100% Cả 3 Tầng**<br>• **UI/Item:** Client `100%` VN (`CodePage=1258`, bảng DBC chuẩn VNG thương mại)<br>• **Hội thoại NV:** Client `100%` VN (Nhiệm vụ, sự kiện, NPC môn phái chính thức)<br>• **Hình ảnh (`Material*.axp`):** **100% VN** (Toàn bộ bản đồ, logo, UI, banner sự kiện của VNG) | **Client Chính Thức VNG Tân Thiên Long 3D (Duy Nhất 15 Môn Phái)**: Client bản quyền thương mại VNG với cả 2 phiên bản chạy `Game.exe` 32-bit (`15.8 MB`) và 64-bit (`18.0 MB`); sở hữu trọn bộ **15 Môn Phái** (Ác Nhân Cốc `menpai15`, Tuyệt Tình Cốc `hongming`/`menpai14`, Đào Hoa Đảo, Quỷ Cốc, Đường Môn, Mộ Dung...); Full **43 ID Trùng Lâu/Chân-Trùng Lâu 10 vị trí** (`Khôi, Ngoa, Thủ, Giáp, Uyển, Kiên, Đới, Liên, Giới, Ngọc`) kèm Impact độc quyền (Bạo kích +10%, x5 bạo kích 3%, Sát thương +15%, Miễn khống chế 5s...); Thần Khí 9★ `Trường Tuyệt` (`Seg=4151`); Trang bị Thiên Mệnh (`EquipBase_TM.txt`); Thú Cưỡi Đỉnh Cấp / Thượng Cổ Thần Thú (`Seg=2207..2213`); Bí Bảo Trấn Phái (Slot 23), Hào Hiệp Ấn (Slot 21), Giang Hồ Lệnh (Slot 20), Long Văn (Slot 19), Võ Hồn (Slot 18), Ám Khí (Slot 17). |
| **31** | **2022 – 2026** | `E:\games\TLBB\Client - SV 16phai1\TLBBV2` | `E:\games\TLBB\Client - SV 16phai1\TLBBV2\Server\tlbb` | Mạn Đà 16 Phái<br>*(Patch `1.00.41`)* | **Client:** x86 · **Server:** ELF 32-bit<br>**Server:** ELF 32-bit **427 MB**, đã strip; lõi mở rộng **XYJ** (15 hàm `XYJ_*`, 1.235 hàm `LuaFn*`) — gần như trùng file Server Mạn Đà 3.3 (lệch ~3 KB); `billing_go` 1.3.3<br>**Client:** `Bin\Game.exe` x86 v0.85.0.0, build 2009/03, 3,0 MB, đã gỡ vỏ (LoveBoom) — Ogre + CEGUI + LuaPlus, D3D9, 9 DLL `Plugin_*`, hook `EasyHook.dll` | 🟨 **Việt hóa Văn Bản & Hội Thoại Cao (~91% – 99%) — Ảnh chữ chưa kiểm**<br>• **UI/Item:** Client bảng hiển thị `98.2% – 99.8%` VN (`EquipBase`, `CommonItem`, `StrDictionary`, `SceneDefineEx`); tính cả `2.131` bảng `Config.axp` chỉ `46.0%` vì `ActionSet/*`, `CharModelEx`, `ItemVisual*`, `SkillData_V1` giữ tên nội bộ tiếng Trung / Server `65.2%` trên `123` bảng (`EquipBase` `98.6%`, `GemInfo` `99.7%`, `XinFa_V1`/`SceneAttr` `100%`; `SkillData_V1` `36.1%`, `ImpactSEData_V1` `3.4%`)<br>• **Hội thoại NV:** Client Lua giao diện `96.4%` / Server Lua `90.8%` VN (`5.311` file)<br>• **Hình ảnh:** 20 mảnh `jpg_WorldMap00..19.dds` (nằm trong `Interface2.axp`) là ảnh nền **không có chữ**; ảnh chứa chữ trong `Material*.axp` **chưa kiểm** | **Bản Mạn Đà 16 Môn Phái (`tlmanda.com`) — nhiều phái nhất trong 34 bản**: 9 phái cổ điển + Mộ Dung (10), Đường Môn (11), Quỷ Cốc (12), Đào Hoa Đảo (13), Tuyệt Tình Cốc (14), **Mạn Đà (15)**, **Ác Nhân Cốc (16)** (`ScriptGlobal.lua`: `MP_MANTUO = 15`, `MP_ERG = 16`; `XinFa_V1` có tâm pháp phái 0–8, 10–16); MaxLv **255**; lõi script `XYJ` + `Q546528533` + `XiaoXiang_` cùng họ với `STT 10 (TGS)` & `STT 13 (TLBB_manda)`; **24 ID Trùng Lâu Full 10 vị trí** (`10553100..118` + `Phản/Triệu/Quy` + cặp `Huệ Bổ`); Thần Khí 102 `Phù Sinh` (`Seg=3009`); Ngọc Kép `Hồng Minh Tinh Thạch C9·9` (+410 Hỏa, +150 Giảm kháng Hỏa); client 14 gói AXP (~15 GB), plugin riêng `Plugin_KyushuDisaster`, `Plugin_EquipEnchanceEx`, `ReverseHanging.dll`. |
| **32** | **2020** | `E:\games\TLBB\TLBB PRIVATE 2020\醉江山` | `E:\games\TLBB\TLBB PRIVATE 2020\tlbb` | Túy Giang Sơn 13 Phái<br>*(Game.exe 2020-08-12)* | **Client:** x86 · **Server:** ELF 32-bit<br>**Server:** ELF 32-bit 17 MB (`ServerTest`), **nén UPX**<br>**Client:** `Bin\Game.exe` x86 v0.85.0.0, build 2009/03, 3,0 MB, đã gỡ vỏ (LoveBoom) — Ogre + CEGUI + LuaPlus, D3D9, 8 DLL `Plugin_*` | 🇨🇳 **Nguyên bản Tiếng Trung (~0% – 5% VN)**<br>• **UI/Item:** Client `EquipBase`/`CommonItem` `0%`, `StrDictionary` `1.6%` VN (cả `2.133` bảng `Config.axp`: `15.2%` do tên `ActionSet`) / Server `2.0%` VN trên `120` bảng<br>• **Hội thoại NV:** Client Lua giao diện `5.0%` / Server Lua `2.5%` VN (`5.068` file)<br>• **Hình ảnh (`Material.axp`):** ảnh bản đồ `tga_MiniMap_Icon*` không chứa chữ; ảnh chứa chữ khác **chưa quét** | **Bản Túy Giang Sơn (醉江山) 2020 đóng gói rar + VMware XP**: 13 phái (0–8 + Mộ Dung 10, Đường Môn 11, Quỷ Cốc 12, Đào Hoa Đảo 13), MaxLv **255**; lõi `XYJ` + `XiaoXiang_` + `sanshen` cùng họ `STT 10 (TGS)`; `15` ID Trùng Lâu (`Phản/Triệu/Quy` Set `182`, `Chân` Set `198`/`199`, cặp Giới/Ngọc `废除` bị loại); Long Văn, Võ Hồn, Chân Nguyên (`PneumaInfo`), Hào Hiệp Ấn, Võ Đạo, Chiến Lệnh, 7 bảng `SuperWeapon*`; kèm `README.txt` ghi chú 39 mục sửa lỗi (bảo giám, trang bị thời trang, Con Cái). Có `U键端` (máy ảo kèm `Windows XP Professional.vmdk`). |
| **33** | **2014 – 2021** | `E:\games\TLBB\cliend-sever-2007\KyUCFPT` | `E:\games\TLBB\cliend-sever-2007\tlbb` | KyUCFPT (FPT Launcher)<br>*(Game.exe 2014-06-05, server 2021-07-07)* | **Client:** x86 · **Server:** ELF 32-bit<br>**Server:** ELF 32-bit 86 MB, còn tên hàm; lõi Sohu 0.85 gốc + `libmyodbc3.so`<br>**Client:** `Bin\Game.exe` x86 v0.31.0.0, build 2009/03, 1,2 MB, nén ASPack — Ogre + CEGUI + LuaPlus, D3D9 | 🇻🇳 **Việt hóa Toàn Diện (~90% – 99%)**<br>• **UI/Item:** Client `EquipBase` `99.2%`, `CommonItem` `97.7%`, `StrDictionary` `99.8%` VN (cả `1.768` bảng `Config.axp`: `67.4%`) / Server `69.3%` trên `92` bảng (`EquipBase` `99.2%`, `GemInfo` `98.8%`; `SkillData_V1` `35.2%`)<br>• **Hội thoại NV:** Client Lua giao diện `90.3%` / Server Lua `69.7%` VN (`5.270` file)<br>• **Hình ảnh (`Material.axp`):** `tga_MiniMap_Icon2.dds` đã vẽ địa danh Tiếng Việt (`PHIÊU MIỄU, ĐẠI LÝ, LẠC DƯƠNG...`) | **Bản FPT Launcher (`Launch.ini` trỏ `45.119.82.89`, `AutoDownload.exe`) kèm Hướng dẫn 'TLBB OFFLINE 2007' (Ubuntu 18 x64 + MySQL)**: 10 phái (0–8 + Mộ Dung `10`), MaxLv **255**; bộ script `Makute7413` + `myLua` + `Sadlove123` + `MyNew` + hệ `city0_*` (cùng họ `STT 03 (hoixua)` & `STT 04 (FullQuest)`); `EquipBase` **26.114** dòng; `12` món **`(Thần) Trùng Lâu`** `Seg=100` (HP +12.520, không kích Set); Đồ chế `150 Cấu Tạo`, Ngọc `Hồng Minh Tinh Thạch-Thông Bảo C9·9`. Không có Long Văn/Chân Nguyên/Hào Hiệp Ấn trong bảng server. |
| **34** | **2024 – 2026 (bot 11/2026)** | `E:\games\tlbb_draft\HJ 64 Ver3\Client Ver3.0` | `E:\games\tlbb_draft\HJ 64 Ver3\home\tlbb1` *(bản sao `/home/tlbb1` của VM VMware `Server Ver3.0\TLBB.vmx`, CentOS Stream 9, IP `192.168.200.128`; `home\tlbb`, `home\tlbb1.9` là server cũ không chạy)* | HJ 64 Ver3 (LL2.7)<br>*(`(version)` `0.07.0000`, `LoginServer.txt` tên `HJ64`)* | **Client:** x64 (cả `Bin` lẫn `Bin64`) · **Server:** ELF 64-bit<br>**Server:** ELF **64-bit** `Server1` 17,2 MB, **trùng md5 với `Server1` của STT 22**; logic ở `libNew*.so` (`libNewServer.so` đã vá nhị phân 01/11/2026, cạnh đó còn bản `.backup-20261026-*` và `.vn-disclaimer-failed`), Lua qua `libFoxScriptEngine.so`; MySQL 8.0.45 + Redis 6.2.20; billing viết bằng Go<br>**Client:** `Bin\Game.exe` x64, build 2024/10, 7,7 MB (**trùng md5 STT 22**); `Bin64\Game.exe` x64, build 2024/10, 7,7 MB — Ogre + CEGUI + LuaPlus, D3D11 + D3D9 + GL, 6 DLL `Plugin_*`; vào game qua launcher `Launcher\TLBB单机登陆器.exe` (proxy `127.0.0.1:21201`) | 🟨 **Việt hóa Text ~100% — Ảnh Bản Đồ Còn CN**<br>• **UI/Item:** Client (`Data\Config\`) `EquipBase` `100%`, `CommonItem` `99.9%`, `StrDictionary` `100%` VN (tính cả `367` bảng chỉ `54.2%` vì có bản sao Hán `EquipBase1`/`StrDictionary1`/`CommonItem1`/`SkillData_V11` và `SkillData_V1` `36.4%`) / Server (`Public/Config`) `EquipBase` `100%`, `CommonItem` `99.9%`, `MonsterAttrExTable` `100%`; bảng kỹ năng/ngọc còn Hán (`SkillData_V1` `4.2%`, `ImpactSEData_V1` `7.8%`, `GemInfo` `0%`); cả `222` bảng `53.4%`<br>• **Hội thoại NV:** Client Lua giao diện `96.0%` (`1.146` file, 17 file còn Hán) / Server Lua `99.8%` VN (`5.121` file, 38 file còn Hán)<br>• **Hình ảnh (`Material.axp`):** `tga_MiniMap_Icon*`, `tga_Menpaishuxing`, `tga_ButtonCampaign*` **trùng md5 STT 22** — địa danh bản đồ còn chữ Hán (đã xem `tga_MiniMap_Icon.dds`) | **Bản HJ 64 Ver3 — bản chụp sau của nhánh `STT 22`, kèm bot AI chạy thật**: 12 phái theo dữ liệu (`XinFa_V1` phái 0–8 + 10 Mạn Đà, 11 Ác Nhân Cốc, 12 Cô Tô; bot chỉ dùng 0–9, phái 10–12 chưa vào game xác nhận), MaxLv **150** (`PlayerExpLevel`); `EquipBase` thêm 68 ID so với STT 22 (6 món **`Chí Tôn-Trùng Lâu`** `Seg=116`, Thần Khí `103xxxxx`, trang sức `Lạc Hồng`…); **bot headless** = client giả Python 3.9 (`home\botd`, 52 file ~23.100 dòng, cùng mã `TLBB Support Tool 1.10.26` có ở `4.TLBB HJ64\3. Source\3. Tool Bot`) chạy 3 dịch vụ systemd, **400 nhân vật `pbot001–400`, ~286 online** (đo 18/11/2026), addon server `mylua/BotCosmeticServer.lua` (script `049999`); GM: `GMList.ini` 5 GUID + `event/GMTools/GMTool*.lua`. Tài liệu: `HJ 64 Ver3\docs\KIEN_TRUC_HE_THONG.md`. |
| **35** | **2026 (port 08–11/2026)** | `E:\games\tlbb_draft\tlbb372\3.72\Client` | `E:\games\tlbb_draft\tlbb372\3.72\GameServer\home\tlbb` *(bản giải nén `home.tgz` = `/home` của VM VMware `ServerVM\TLBB.vmx`, CentOS Stream 9, IP `192.168.200.128`; mã nguồn C++ ở `home\Server` + `home\Common`)* | 3.72 一键端 ChangYou 经典<br>*(`(version)` `3.72.0683`, `Launch.ini` trỏ `tlbbjdupdate.changyou.com/xtlbb-jd`)* | **Client:** x86 + x64 · **Server:** ELF 64-bit<br>**Server:** ELF **64-bit** **dựng lại từ mã nguồn C++** (5 dự án `BillingServer/GameServer/LoginServer/ShareMemory/WorldServer` + `Common`, ~422.000 dòng `.cpp/.h`, còn `.svn`/`.vcproj`, build bằng `CMakeLists.txt` + bản `build-asan`); `GameServer` 7,6 MB; MySQL (`tlbbdb`, `web`) + MongoDB + Mosquitto; 5 dịch vụ systemd `tlbb.target`; web GM gunicorn `:18088` (`tlbb-local-gm`, `tlbb-gm-broker`)<br>**Client:** `Bin\Game.exe` x86 15,7 MB và `Bin64\Game.exe` x64 17,9 MB, cả hai build **2026-11-09**; `Launch.ini` chạy `Bin64\Game.exe`; 23 gói AXP (Data 21 GB, cả client 22 GB) | 🇨🇳 **Nguyên bản Tiếng Trung** *(đo mẫu 23/11/2026)*<br>• **UI/Item:** `StrDictionary`, `CommonItem`, `EquipBase`, `XinFa_V1` client lẫn server đều chữ Hán; chưa đo % từng bảng<br>• **Hội thoại NV:** Server Lua `6.782` file, chữ Hán (chưa đo %)<br>• **Hình ảnh:** chưa kiểm | **Bản một-click 3.72 ChangYou 经典 có mã nguồn server, port sang Linux 64-bit**: 16 phái theo dữ liệu (`MENPAI_ATTRIBUTE` 0–8, 10–16: +Mộ Dung, Đường Môn, Quỷ Cốc, Đào Hoa Đảo, Tuyệt Tình Cốc, Ác Nhân Cốc, **Côn Lôn**; chưa vào game xác nhận), MaxLv **150**; dữ liệu gần trùng VNG `STT 30` (`EquipBase` 24.989 dòng, 24.063 ID chung với VNG; `Seg=100`, `Seg=4151` cùng số); 41 ID Trùng Lâu (22 thường + 19 `Chân·`); C++ có module Tinh Trận (`XingZhen`), Con Cái, Chân Nguyên, Long Văn, Võ Hồn, Nội Giáp (`UnderArmour`), Hào Hiệp Ấn, Thần Đỉnh, Thần Khí, Tinh Thông…; **robot trong server** `Robot/RobotManager.cpp` (F276: nhân vật `t_char` vào cảnh không cần socket); hàng chục bản sao `GameServer.before-f050…f152-*` cho thấy được port/sửa liên tục 08–11/2026. Kèm VMware 17.6.3, `一键启动.cmd`, `Control.ps1`. |
| **36** | **2024 – 2026 (gói 11/2026)** | `E:\games\tlbb_draft\TLBB HJ64 15P\1. Client HJ64` | máy ảo VMware `TLBB HJ64 15P\2. Server HJ64\TLBB.vmx` *(CentOS Stream 9, hostname `luoluo`, IP `192.168.200.128`; `/home/tlbb1` đang chạy, `/home/tlbb`, `/home/tlbb1.9` là server cũ)*. Backup `TLBB HJ64 15P\Server HJ64 Backup` | HJ64 15P (LL2.7)<br>*(`(version)` `0.07.0000`, Login `HJ64`)* | **Client:** x64 (cả `Bin` lẫn `Bin64`) · **Server:** ELF 64-bit<br>**Server:** `Server1/World1/Login1` 64-bit + `libNew*.so` + `libFoxScriptEngine.so` (cùng nhánh STT 34); cổng Game `5500` / Login `6500` / World `7777`; MySQL 8 (`tlbbdb_main` 55,6 MB, `tlbbdb_10`, `web`) + Redis 6 (`requirepass`); billing Go `:12345`; bot 3 dịch vụ systemd `botd`/`botd-train`/`botd-codinh`<br>**Client:** `Bin\Game.exe` và `Bin64\Game.exe` đều x64, build 2024-10 — Ogre + CEGUI + LuaPlus; vào game qua **bảng điều khiển `Chay Game.exe`** (1-click) hoặc `VaoGame.bat` nối thẳng Login `:6500` (không qua launcher Hán như STT 34); `Config.axp` ~246 MB (STT 34 ~472 MB) | 🟨 **Việt hóa Text ~100% — Ảnh Bản Đồ Còn CN** *(giống STT 34)*<br>• **UI/Item:** `EquipBase`/`CommonItem`/`StrDictionary` client tên tiếng Việt (~100%); `SkillData_V1`/`GemInfo`/`ImpactSEData_V1` server còn Hán; server `Public/Config` `222` bảng<br>• **Hình ảnh:** địa danh bản đồ còn chữ Hán (cùng nhánh STT 22/34) | **Bản đóng gói mới của `STT 34` (HJ 64 Ver3) — 15 phái + bộ 1-click**: 15 phái theo dữ liệu (`XinFa_V1` 0–8, 10–15; **thêm 3 hệ 13/14/15** so với 12 phái của STT 34; chưa xác định tên, chưa vào game xác nhận), MaxLv **150**; `EquipBase` **20.505** dòng (**+546 ID** so với STT 34: Thần Khí `1030xxxx` +198, thú cưỡi `1014xxxx` +153, `1012xxxx` +141, `1011xxxx` +36, Trùng Lâu +18), giữ 6 món **`Chí Tôn-Trùng Lâu`** `Seg=116`; 108/376 bảng `Data\Config` khác STT 34. Kèm `Chay Game.exe` (bật/tắt server + bot + game, đăng ký TK) và **Tool Bot** web (3 nhóm bot, cấu hình bày hàng/đi dạo/train/PK/phó bản/lôi đài). Backup đầy đủ gs+bot+DB+redis 30/11/2026. |
| **37** | **2026 (viết 09–10/2026, gói 29–31/10/2026)** | `E:\games\tlbb_lee_c++\CLIENT` *(giải nén từ `CLIENT.rar` 6,5 GB)* | **Server chuẩn:** `E:\games\tlbb_lee_c++\tlbb15p2910\tlbbsrc` *(gói chạy đủ: `Server/` + `Public/` + billing + `start.sh`/`stop.sh`; file chạy trong `Server/srcbin`)*. **Mã nguồn C++:** `E:\games\tlbb_lee_c++\tlbb_src\tlbb_src`. Binary mới hơn: `tlbbsrc_update\srcbin` | HJ 15p (Hoài Cựu 15 phái, client 32-bit)<br>*(source `REV 36ab5d2`, binary gói `6df3b38` 29/10, update `66249b8` 31/10)* | **Client:** x86 · **Server:** ELF 64-bit<br>**Server:** **viết lại bằng C++17** (không dùng `Server` gốc + `Serverhook.so`): `srcbin/Server` 16,4 MB, `Login` 18,2 MB, `ShareMemory` 17,4 MB, `World` 4,5 MB; `Server/Server`, `Login`, `World`, `ShareMemory` chỉ là script gọi `srcbin/*`; billing Go (`billinggo`, `config.yaml` cổng `12680`, DB `webhj`); MySQL/MariaDB `tlbbdbHJ` (`tlbbdbHJ.sql` kèm theo)<br>**Client:** `Bin\Game.exe` x86, build 2022-12-29, 5,8 MB — Ogre + CEGUI + LuaPlus, hook `Bin\VERSION.dll` (ngoại trang), `Plugin_WaiGua*.dll`; thêm gói `DataMoiVN*.axp`, `ExteriorHJ64.axp`, `OrnamentsHJ64.axp`, `TrungLauVNG.axp`, `RealmFX.axp` | 🟩 **Việt hóa Text ~99% (VISCII)** *(đo 06/12/2026)*<br>• **UI/Item server:** `EquipBase` 20.050/20.124 dòng VN, `CommonItem` 12.886/12.898, `SkillData_V1` 100%<br>• **Hội thoại NV:** Lua `5.257` file, chỉ 7 file còn Hán<br>• **Client:** `Data\Config` 840 file CP1258 + `Interface_VN`, `StrDictionary_safe4` 4.185 dòng<br>• **Hình ảnh:** chưa kiểm | **Server Hoài Cựu 15 phái viết lại hoàn toàn bằng C++17 từ dịch ngược, khớp từng byte với server gốc** (so bằng gói bắt từ VPS): ~250.000 dòng nguồn (`src/gs` 502 file / 195.562 dòng; `world` 13.386; `login`; `sharememory` 5.406; `billing` 5.921); ma trận phủ hàm: 39.011 hàm GameServer gốc + 1.332 hàm `Serverhook.so` = **100% đã làm hoặc không cần**, LuaFn 1.625/1.647, script chạy được 5.252/5.252; 626 file test (golden 0 diff, census chống nhân bản, sandbox 2 World); sửa nhiều lỗi gốc có ghi chú `[GsFix]`. 15 phái theo dữ liệu (`XinFa_V1` 0–8, 10–15), MaxLv **150** theo `PlayerExpLevel`. Thêm hệ **Tu Tiên Cảnh Giới** 11 cảnh (nhánh `gs/realm`, đang tạm dừng). |

> **Cột Kiến trúc (cập nhật 15/11/2026):** dòng đầu ô ghi riêng kiến trúc **Client** (`Bin\Game.exe` / `Bin64\Game.exe`, đọc header PE) và **Server** (file chạy chính, đọc header ELF/PE); trước đây ô chỉ ghi một số bit của client nên dễ hiểu nhầm là server. Dòng **Server** đo trực tiếp trên file chạy: loại file, dung lượng, còn tên hàm hay đã strip/nén, thư viện hook và billing đi kèm. Dòng **Client** đo trên `Game.exe`: x86/x64, phiên bản, dấu thời gian build, vỏ nén, số DLL `Plugin_*` và hook. "Lõi mở rộng XYJ" là họ server có bộ hàm `XYJ_*` (TLBBV2, Mạn Đà 3.3, 69DO, PB14P2024). Bản nén UPX không đọc được tên hàm khi chưa giải nén.

---

## 2. Tổng Kết Trạng Thái Mã Hóa `.packed` (34 Bộ Client & Server)

- **Phía Server (`34/34` bản):** Toàn bộ Server đều lưu bảng cấu hình ở dạng **Plain Text TSV** (không mã hóa `.packed`). Riêng **`STT 11 (TLBB 3.6 OFFLINE)`** dùng kỹ thuật **tráo tên bảng trong `Public/Config`** để chống tool đọc tự động (`EquipBase.txt` thật nằm ở `ImpactCol.txt`, `EquipSetAttr.txt` nằm ở `ItemRule.txt.bak`, `SkillTemplate_V1.txt` nằm ở `PtandardImpactab.txt`, `StandardImpact.txt` nằm ở `boxdroplist_zu.txt`).
- **Phía Client — Chỉ có `6/34` bản có Mã Hóa `.packed` / Nhúng DLL Bảo Vệ Gói AXP:**
  1. **`STT 11 (TLBB 3.6 OFFLINE)`:** Mã hóa `.packed` **2.958 file** trong `Data\Config.axp` & **10 file** trong `Data\Interface.axp`.
  2. **`STT 12 (TLBB 3D OFFLINE 3.63)`:** Nhúng/mã hóa `Config.axp` & `Interface.axp` vào `Bin\OgreMain.dll` (`94.7 MB`) và `Bin\ccore.dat` (`6.1 MB`).
  3. **`STT 14 (TLBB 3.78)`:** Giấu tên file chuẩn nhưng mã hóa `.packed` phần ruột (`\x84\xcc\xfa\x75`) của `EquipBase.txt`, `CommonItem.txt`, `StrDictionary.txt` bên trong `Data\Config.axp` và chia gói `16.dat..20.dat`.
  4. **`STT 26 (tlbb-origin-skyway)`:** Nhúng `Config.axp` & `Interface.axp` vào `Bin\OgreMain.dll` (`78.6 MB`), đổi magic header các file `.axp` thành `0x20260203` (`\x03\x02& `) và mã hóa riêng `Material1.axp` / `Scene1.axp` bằng header `TLBBOrigin`.
  5. **`STT 29 (Level Up Games - Thien Long Origin)`:** Mã hóa `.packed` **238 file** trong `Data\Config.axp` & **464 file** trong `Data\Interface.axp`.
  6. **`STT 30 (TanThienLong - VNG Official)`:** Mã hóa `.packed` bằng header `\x84\xcc\xfa\x75` (96-byte header + 128-byte repeating XOR key) cho **701 bảng cấu hình DBC** (677 ở gốc + 24 trong thư mục con) trong `Data\Config.axp` (`EquipBase.txt`, `ItemSegValue.txt`, `EquipSetAttr.txt`, `GemInfo.txt`, `CommonItem.txt`...) và **1.910 file Lua + 1.911 cửa sổ `layout.xml`** trong `Data\Interface.axp`.
- **Phía Client — `STT 35 (3.72 一键端)`** *(thêm 23/11/2026)*: `Data\Config.axp` có **751 bảng `.packed`** trên 1.916 file, giải được bằng `TanThienLong\ttl-server\tools\tables\packed.py` (cùng định dạng `STT 30`). Server là TSV thường.
- **Phía Client — `28/34` bản còn lại Không Mã Hóa `.packed`** *(gồm `STT 31`, `STT 32`, `STT 33`, `STT 34`: `Config.axp`/`Interface.axp` là AXP thường, đọc thẳng được `EquipBase.txt`, `StrDictionary.txt`)*: Trong đó **10 bản** (`STT 08, 19, 20, 22, 23, 24, 25, 27, 28, 34`; STT 27 đã xoá 15/11) đã giải nén sẵn thư mục `Data\Config` & `Data\Interface` ra ngoài đĩa cứng, và các bản còn lại đóng gói `Config.axp` chuẩn SOHU/ChangYou (`DBC` `\x00\xcc\xbb\xdd` + Plain Text TSV, `0` file `.packed`).

---

## 3. Tổng Kết Phân Loại Trạng Thái Việt Hóa Toàn Diện (34 Bộ Client & Server)

Kết quả đo kiểm độc lập trên cả 3 tầng dữ liệu (**Bảng cấu hình UI/Item**, **Script Hội thoại Nhiệm vụ Lua**, và **Texture hình ảnh chứa chữ trong `Material*.axp`**) phân tách 34 bộ Server thành **6 nhóm rõ rệt**:

1. **🇻🇳 Nhóm Việt Hóa Toàn Diện Cả 3 Tầng (UI/Item + Hội Thoại NV + Hình Ảnh Bản Đồ/UI) — `16/34` bản:**
   - Gồm: **`STT 03` (`TLBB hoixua`)**, **`STT 04` (`FullQuest`)**, **`STT 08` (`winner`)**, **`STT 09` (`TLBB chuyen sinh`)**, **`STT 11` (`TLBB 3.6 OFFLINE`)**, **`STT 12` (`TLBB 3D OFFLINE 3.63`)**, **`STT 15` (`TLBB 3.6`)**, **`STT 17` (`TLBB-HJ`)**, **`STT 19` (`tlbb_lee`)**, **`STT 20` (`tlbb129`)**, **`STT 23` (`TLBB-HJ-10P-64bit`)**, **`STT 24` (`tlbb2.7-vh`)**, **`STT 26` (`tlbb-origin-skyway`)**, **`STT 29` (`Level Up Games`)**, **`STT 30` (`TanThienLong`)**, **`STT 33` (`KyUCFPT` — Server Lua `69.7%`, thấp hơn mốc 72.6% nhưng đủ cả 3 tầng)**.
   - **Đặc điểm:** Cả chữ giao diện/trang bị, hội thoại nhiệm vụ Lua trên Server (`72.6% – 100%` VN) lẫn ảnh địa danh bản đồ (`tga_minimap_icon1..2.dds` hoặc vẽ thẳng lên `jpg_WorldMap00..19.dds` ở `STT 29`) và nút giao diện (`Trận/Hoạt`, `Đặc biệt hôm nay`) đều đã được Việt hóa đồng bộ. Riêng `STT 19` đặt bộ ảnh Việt hóa trong gói mở rộng `Material4.axp` (còn `STT 20` vá thẳng vào `Material*.axp`/`Scene.axp`), còn `STT 24` đặt trong `Material123456.axp`.
2. **🟨 Nhóm Việt Hóa 100% Văn Bản & Hội Thoại NV Nhưng Chưa Việt Hóa Ảnh (Hoặc Thiếu Ảnh Bản Đồ / Ảnh Chưa Kiểm) — `6/34` bản:**
   - **`STT 01` (`TLBB026_Offline`) & `STT 25` (`tlbb-10p-vogioi`):** Đã Việt hóa `97.7% – 100%` bảng Config và hội thoại Lua trên cả Client lẫn Server, nhưng gói ảnh `Material.axp` / `Material1.axp` vẫn giữ nguyên **100% chữ Hán** (`黄龙府, 苏州, 大理`, vòng `珍/活`, nút `鉴` / `今日特殊活动`).
   - **`STT 14` (`TLBB 3.78`):** Đã Việt hóa `~99%` văn bản và địa danh bản đồ `tga_minimap_icon1..2.dds`, nhưng ảnh `tga_MenPaiShuXing.dds` mới dịch vòng `Trận/Hoạt` (còn chữ Hán `瞬影符箓`) và nút hoạt động ngày `tga_ButtonCampaign1.dds` còn chữ Hán.
   - **`STT 22` (`4.TLBB HJ64`):** Đã Việt hóa `99.4% – 100%` văn bản, hội thoại Lua và ảnh `Trận/Hoạt` + `Đặc biệt hôm nay`, nhưng 2 file ảnh địa danh bản đồ thế giới (`tga_minimap_icon.dds` & `tga_minimap_icon2.dds`) vẫn còn nguyên chữ Hán (`黄龙府, 苏州, 大理, 洛阳`).
   - **`STT 34` (`HJ 64 Ver3`):** Bảng hiển thị `EquipBase`/`CommonItem`/`StrDictionary` `99.9% – 100%`, Lua server `99.8%`, Lua giao diện `96.0%`; ảnh bản đồ trùng md5 STT 22 nên địa danh còn chữ Hán. Bảng kỹ năng phía server (`SkillData_V1`, `ImpactSEData_V1`) và `GemInfo` server còn Tiếng Trung.
   - **`STT 31` (`Client - SV 16phai1\TLBBV2`):** Bảng hiển thị Client/Server `98% – 100%` VN, Lua server `90.8%`, Lua giao diện `96.4%`; bản đồ thế giới là ảnh nền không chữ, còn ảnh chứa chữ trong `Material*.axp` **chưa quét** nên tạm xếp nhóm này.
3. **🟧 Nhóm Việt Hóa Client & Ảnh 100% Nhưng Server Giữ Bảng Config / Script Lua Tiếng Trung — `3/34` bản:**
   - Gồm: **`STT 10` (`TGS`)** (Server Config đã VH `99.7%` nhưng Lua chỉ dịch `14.7%` các NPC chính), **`STT 13` (`TLBB_manda`)** (Client & Ảnh VH `100%`, Server Config `0.2%` VN & Lua `2.4%` VN), **`STT 21` (`TLBB PB14P2024`)** (Client & Ảnh VH `100%`, Server Config `0.1%` VN & Lua `5.2%` VN).
4. **🟧 Nhóm Chỉ Việt Hóa Văn Bản Client (`Data\Config\`) — Server & Ảnh `Material.axp` Còn Nguyên Tiếng Trung — `2/34` bản:**
   - Gồm: **`STT 28` (`Skynet-bot`)**; `STT 27` (`Skynet_bot_ai`) đã gộp vào STT 28 và xoá 15/11 — thư mục `CLIENT\Data\Config\` đã Việt hóa `99.9% – 100%`, nhưng ảnh bản đồ/giao diện trong `Material.axp` (`0%` VN) và bảng `configs` / script `Game_2` trên server skynet phần lớn vẫn là Tiếng Trung. Đã bắt đầu Việt hóa server (tên NPC/quái/trân thú/bot, chat bot, vài NPC) như nhau.
5. **🇬🇧 Nhóm Phiên Bản Tiếng Anh Quốc Tế Lai Việt Hóa — `1/34` bản:**
   - **`STT 06` (`69DO - 69 Dragon Oath`):** Văn bản trang bị, nhiệm vụ và hội thoại Lua chủ đạo bằng Tiếng Anh (`83.6% – 100%` EN) pha một số NPC/chuỗi thông báo Tiếng Việt (`14.2% – 40.3%` VN), nhưng tái sử dụng gói ảnh `Material.axp` đã Việt hóa 100% (`Hoàng Long Phủ, Đại Lý, Trận/Hoạt, H.Đ Hôm Nay`).
6. **🇨🇳 Nhóm Nguyên Bản Tiếng Trung 100% (`0% VN` Cả Văn Bản, Hội Thoại NV & Hình Ảnh) — `6/34` bản:**
   - Gồm: **`STT 02` (`0.85 Original`)**, **`STT 05` (`GS-020`)**, **`STT 07` (`GS-468`)**, **`STT 16` (`TLBB_hj_ko_pack`)**, **`STT 18` (`暗黑群服HoaiNiem`)**, **`STT 32` (`醉江山` Túy Giang Sơn 2020 — còn ~0–5% VN)**, **`STT 35` (`3.72 一键端`, đo mẫu, chưa đo %)**.

---

## 4. Ghi Chú Cập Nhật & Phạm Vi Kiểm Chứng (08/11/2026)

**Đã kiểm tra lại lần này:**
- **Đường dẫn:** cả 30 Client/Server trong bảng §1 đều tồn tại trên đĩa (thêm `STT 30` `E:\games\TLBB\TanThienLong` — Client bản quyền VNG Tân Thiên Long 3D v3.71.5720).
- **Số liệu nhóm:** tổng các nhóm §3 = `15 + 4 + 3 + 2 + 1 + 5 = 30` bản.
- **STT 30 (`TanThienLong`):** Đã giải mã cipher `.packed` `\x84\xcc\xfa\x75` trong `Config.axp` (701 bảng DBC nhị phân) và trích xuất trực tiếp: 15 môn phái (`menpai15` Ác Nhân Cốc, `menpai14` Tuyệt Tình Cốc, Đào Hoa Đảo, Quỷ Cốc...); 43 ID Trùng Lâu full 10 vị trí dùng chuẩn `Seg=100` kết hợp Impact đặc biệt (Bạo kích +10%, Sát thương +15%, Miễn khống chế 5s); TK 9★ `Trường Tuyệt` (`Seg=4151`); Trang bị Thiên Mệnh (`EquipBase_TM.txt`); Thú Cưỡi Đỉnh Cấp / Thượng Cổ Thần Thú thuộc tính (`Seg=2207..2213`).
- **STT 20 (`tlbb129`):** Đo lại từ dữ liệu thật, repo dev riêng trên VM CentOS 9 (`192.168.200.128`).
- **`BUILD_TIEU_DAO_LIST_SERVER.md`:** Đồng bộ trọn vẹn 30 bản Tiêu Dao End-Game build.
- **Task khó (hook `.so`, chuỗi cứng trong `Game.exe`, gói `.axp`/`.packed`, giao thức):** xem [Reverse-Engineering-craft-anything.md](Reverse-Engineering-craft-anything.md) — công cụ phân tích ngược và cách đã áp dụng cho các bộ trong bảng này.

**Cập nhật 14/11/2026 — thêm `STT 31` (`E:\games\TLBB\Client - SV 16phai1\TLBBV2`):**
- **Số liệu nhóm:** tổng các nhóm §3 = `16 + 5 + 3 + 2 + 1 + 6 = 33` bản *(sau khi thêm `STT 31` rồi `STT 32`, `STT 33`)*.
- **Cách đo % Việt hóa:** đếm từng ô bảng (bỏ 2 dòng tiêu đề) và từng chuỗi `"..."` trong Lua có byte ngoài ASCII; ô được tính VN nếu phần lớn là chữ Latin (TCVN3/1258), tính CN nếu giải mã GBK ra chữ Hán. Client đọc trực tiếp từ `Config.axp`/`Interface.axp` (không `.packed`).
- **Đã đo:** 16 phái (`ScriptGlobal.lua`, `XinFa_V1`, `StrDictionary` `XYJ_MENPAI_*`), MaxLv 255 (`PlayerExpLevel`), 24 ID Trùng Lâu + `Seg=100`/`4001`, Thần Khí `Phù Sinh` `Seg=3009`, ngọc mạnh nhất trong `GemInfo` (`2.693` dòng), `504` cửa sổ `layout.xml`.
- **STT 32/33 (14/11/2026):** `STT 32` (`TLBB PRIVATE 2020`) đã đối chiếu `tlbb.tgz` với thư mục `tlbb` (cùng `EquipBase.txt`, bản gốc Tiếng Trung — `README.txt` nói 'Việt hóa' nhưng dữ liệu thực đo không thấy); `STT 33` (`cliend-sever-2007`) đã đối chiếu `tlbb.tar.gz` với thư mục `tlbb` (trùng khớp). Chưa chạy client/server của cả hai; chưa quét ảnh chữ ngoài `MiniMap_Icon*`.
- **Chưa kiểm (STT 31):** chưa chạy server/client; chưa quét ảnh chứa chữ trong `Material*.axp`; tên 2 phái mới chỉ lấy từ hằng số script (`MP_MANTUO`, `MP_ERG`), chưa vào game xác nhận.

**Cập nhật 18/11/2026 — thêm `STT 34` (`E:\games\tlbb_draft\HJ 64 Ver3`):**
- **Số liệu nhóm:** tổng các nhóm §3 = `16 + 6 + 3 + 2 + 1 + 6 = 34` bản.
- **Nguồn:** `HJ 64 Ver3\docs\KIEN_TRUC_HE_THONG.md` (đọc tĩnh + SSH vào VM ngày 18/11) và đo lại trên thư mục `Client Ver3.0`, `home\tlbb1`, `home\botd`. Tài liệu kiến trúc ghi `Bin\Game.exe` là x86, nhưng header PE đo được là x64.
- **Quan hệ với `STT 22`:** trùng md5 `Server1`, `Bin\Game.exe`, `ItemSegValue`/`EquipSetAttr`/`GemInfo` và các ảnh `tga_MiniMap_Icon*`; khác ở `libNewServer.so` (đã vá), `EquipBase` (+68 ID), Lua (`5.121` so với `5.096` file) và `BotCosmeticServer.lua`. `Public/Config` của STT 22 có thêm 67 mục, đều là bản sao `.bak`.
- **Cách đo % Việt hóa:** như STT 31 (ô/chuỗi có byte ngoài ASCII; CN nếu ≥60% byte cao và giải mã GBK ra ≥2 chữ Hán).
- **Chưa kiểm (STT 34):** chưa vào game bằng client này; chưa xác nhận phái 10–12 chơi được; chưa đếm hàm `LuaFn*` (chỉ biết `Server1` trùng STT 22); chưa kiểm vá gì trong `libNew*.so`; chưa đọc `run.sh`/`stop.sh`/`rc.local` (binary shc); chưa quét ảnh chữ ngoài `MiniMap_Icon*`.

**Cập nhật 19/11/2026 — rà lại ba tài liệu `DANH_SACH_SERVER_TLBB.md`, `TINH_NANG_SERVER.md`, `BUILD_TIEU_DAO_LIST_SERVER.md`:**
- **Đường dẫn:** mọi đường dẫn Client/Server trong §1 còn tồn tại, trừ `STT 27` đã xoá. `STT 03` đổi đường dẫn client sang `CLIENT\` (gom ngày 18/11). `BUILD_TIEU_DAO_LIST_SERVER.md` có 20 đường dẫn cũ không còn trên đĩa, đã sửa theo §1.
- **`STT 03` (hoixua):** bot client đã qua khung 24 giờ với 50 bot và bài thử tăng tới 175 bot (xem hàng 03 ở §1). Đo lại bảng server: 88 bảng `.txt` trong `Public/Config`, `PlayerExpLevel` 255 cấp, 4.489 file Lua.
- **`STT 28` (Skynet-bot):** `BUILD_TIEU_DAO_LIST_SERVER.md` và `TINH_NANG_SERVER.md` §3 từng xếp `STT 28` vào nhánh ChangYou 3.72 (11 phái, Tinh Trận / Tông Môn). Số đó đo trên thư mục `Skynet-bot\tlbb`: lõi Sohu 3.72 trùng `tlbb129`, đã xoá khỏi repo 16/11. Server thật là `ubuntu\` (Skynet, nền Hoài Cựu 64-bit): `define.lua` có phái 0–8 và 10–12, `ubuntu\configs` không có bảng `XingZhen*` / `Zongmen*`. Đã sửa cả hai tài liệu.
- **Nơi chạy server (kiểm trên hieu-pc tối 19/11):** chỉ Docker hoixua đang chạy (`tlbb-server`, `tlbb-botd`); không có VM nào bật, tức server `tlbb129`, Skynet-bot và `TLBBV2` đều đang tắt. Chuyển tiếp cổng trên hieu-pc: `7301/3701` → VM `.99` (TLBBV2), `5733/5734` → VM `.128` (Skynet-bot), `7385/3732` → VM `.128` (tlbb129, hai VM dùng chung IP nên không bật cùng lúc); Docker hoixua giữ `7384/3731`.
- **Số đếm:** các chỗ còn ghi "30 bản" / "31 bản" đã đổi theo 34 bản. Riêng mục 5B giữ "30 bản" vì là số đo ngày 08/11.
- **Chưa kiểm lần này:** % Việt hóa, số cửa sổ UI và số bảng Config của các bản khác `STT 03`; chỉ số trang bị trong `BUILD_TIEU_DAO_LIST_SERVER.md` (chỉ kiểm ID còn tồn tại cho `STT 03` và `STT 28`).

---

## 5. Phân Loại Toàn Bộ 34 Bản Client & Game Server Theo 4 Hệ Chuẩn Lịch Sử TLBB

Dựa trên cấu trúc engine (32-bit / 64-bit), niên đại mã nguồn, hệ thống môn phái (9, 10, 11, 12, 14, 15, 16 phái), giao thức mạng, và đặc trưng trang bị/hệ thống tính năng, toàn bộ **34 bộ Client & Server** được phân loại chính xác vào **4 dòng lịch sử chính của Thiên Long Bát Bộ**:

```mermaid
flowchart TD
    ROOT["34 BỘ CLIENT & GAME SERVER TLBB (2006–2026)"] --> N1["1. FPT Online (2007–2014)<br><b>10 Bản (STT 01..09, 33)</b>"]
    ROOT --> N2["2. VNG - Tân Thiên Long 3D (2014–nay)<br><b>2 Bản (STT 12, 30)</b>"]
    ROOT --> N3["3. ChangYou Classic 3.x (2013–2024)<br><b>9 Bản (STT 10, 11, 13, 14, 15, 18, 21, 31, 32)</b>"]
    ROOT --> N4["4. ChangYou Hoài Cựu - Origin (2020–nay)<br><b>13 Bản (STT 16, 17, 19, 20, 22..29, 34)</b>"]

    N1 -.-> F1["STT 01: TLBB026_Offline (Alpha 0.26 2007)<br>STT 02: 0.85 Original (Gốc SOHU 2009)<br>STT 03: TLBB hoixua (Workspace 0.85 Custom)<br>STT 04: FullQuest (0.85 Cốt truyện FPT)<br>STT 05: GS-020 (0.85 Mod Long Văn)<br>STT 06: 69DO (0.85 EN Quốc tế)<br>STT 07: GS-468 (0.85 Mod Mộ Dung)<br>STT 08: winner (0.85 Winner 9P)<br>STT 09: TLBB chuyen sinh (Chuyển Sinh 2.0)<br>STT 33: KyUCFPT (FPT Launcher 10P)"]

    N2 -.-> F2["STT 12: TLBB 3D OFFLINE 3.63 (Gate Tân Thiên Long 3D)<br>STT 30: TanThienLong (VNG Official 3.71.5720 - 15 Phái)"]

    N3 -.-> F3["STT 10: TGS (Túy Giang Sơn 3.1 MaxLv 255)<br>STT 11: TLBB 3.6 OFFLINE (Cầm Long Thức 3.61)<br>STT 13: TLBB_manda (Mạn Đà Sơn Trang 3.3)<br>STT 14: TLBB 3.78 (Tinh Kiếm 3.78 Việt Hóa)<br>STT 15: TLBB 3.6 (3.6 Việt Hóa 12 Phái)<br>STT 18: 暗黑群服HoaiNiem (Ám Hắc 12P 21 Slot)<br>STT 21: TLBB PB14P2024 (Bản 14 Môn Phái 2024)<br>STT 31: TLBBV2 (Mạn Đà 16 Môn Phái)<br>STT 32: Túy Giang Sơn 2020 (13P, TQ)"]

    N4 -.-> F4["STT 16: TLBB_hj_ko_pack (Hoài Cựu Gốc XJL7796)<br>STT 17: TLBB-HJ (Hoài Cựu 2010 Origin VH)<br>STT 19: tlbb_lee (ChangYou 3.72 Mở Rộng 11P)<br>STT 20: tlbb129 (ChangYou 3.72 Chuẩn 11P)<br>STT 22: 4.TLBB HJ64 (Hoài Cựu 64-bit 9P Lưu Quang)<br>STT 23: TLBB-HJ-10P-64bit (Hoài Cựu 64-bit 10P)<br>STT 24: tlbb2.7-vh (Hoài Cựu 64-bit 2.7 VH)<br>STT 25: tlbb-10p-vogioi (Hoài Cựu 10P Vô Giới)<br>STT 26: tlbb-origin-skyway (Origin Skyway Thương Mại)<br>STT 27: Skynet_bot_ai (đã xoá, gộp vào STT 28)<br>STT 28: Skynet-bot (Hoài Cựu 64-bit, server Skynet + Bot AI)<br>STT 29: Level Up Games (Origin Official Thương Mại)<br>STT 34: HJ 64 Ver3 (Hoài Cựu 64-bit + Bot Python)"]
```

---

### 5.1. Dòng 1: FPT Online (Giai Đoạn 2007–2014) — `10 Bản`

- **Đặc trưng nhận diện:**
  - Nền tảng Client 32-bit sơ khai: từ bản Alpha/CB `0.26` (2007) qua hoàng kim `0.85` (2008–2010) đến chuyển giao `2.0` (2011–2013).
  - Giữ vững lối chơi **9 Môn Phái cổ điển** (Thiếu Lâm, Minh Giáo, Cái Bang, Võ Đang, Nga My, Tinh Túc, Thiên Long, Thiên Sơn, Tiêu Dao).
  - Không có (hoặc chỉ mới sơ khai) các hệ thống mở rộng sau này như Điêu Văn, Chân Nguyên, Tinh Thông, Thần Đỉnh, hay Long Văn.
  - Trùng Lâu giữ chuẩn **0 – 3 vị trí trang sức cổ điển** (`Liên, Giới, Ngọc`), dùng `Seg=100` (9 dòng, không cộng thuộc tính 4 hệ).
- **Danh sách 10 bản thuộc dòng FPT Online:**
  1. **`STT 01` (`TLBB026_Offline`)**: Bản Alpha/Closed Beta 0.26 nguyên bản nhất năm 2007 (chưa có Trùng Lâu, chưa có ngọc Giảm kháng).
  2. **`STT 02` (`0.85 Original`)**: Bản đối chiếu chuẩn gốc SOHU 0.85 thời FPT 2008–2009 (Thần Khí 102, Băng Phách Thần Châm, cặp Nhẫn/Phù Trùng Lâu).
  3. **`STT 03` (`TLBB hoixua` - Workspace)**: Bản 0.85 hoài niệm FPT 2010 với bộ script `mylua` chống auto, Băng Điêu Long, 12 Con Giáp.
  4. **`STT 04` (`FullQuest`)**: Bản 0.85 phục dựng 100% nhiệm vụ cốt truyện từ cấp 1–100 chuẩn thời FPT.
  5. **`STT 05` (`GS-020`)**: Bản nền 0.85 thời FPT được mod thêm Long Văn và Ngọc Kép.
  6. **`STT 06` (`69DO`)**: Bản quốc tế hóa tiếng Anh trên nền 0.85 FPT (khóa cấp 69/119, bộ đồ Legendary).
  7. **`STT 07` (`GS-468`)**: Bản 0.85 phục cổ đả kim (mở rộng phái Mộ Dung).
  8. **`STT 08` (`winner`)**: Bản 0.85 giải nén sẵn file Config/Interface thời kỳ FPT 2012.
  9. **`STT 09` (`TLBB chuyen sinh`)**: Bản mod chuyển sinh siêu cấp xây dựng từ nền tảng FPT v2.0.
  10. **`STT 33` (`KyUCFPT`)**: Client dùng FPT Launcher (2014) + server 2021 mở 10 phái, MaxLv 255, họ script `Makute7413`/`myLua`; Việt hóa 3 tầng.

---

### 5.2. Dòng 2: VNG — Tân Thiên Long 3D (Giai Đoạn 2014–nay) — `2 Bản`

- **Đặc trưng nhận diện:**
  - Năm 2014, VNG chính thức tiếp quản quyền phát hành TLBB tại Việt Nam từ FPT Online và đổi tên thành **Tân Thiên Long 3D**.
  - Đột phá nâng cấp engine đồ họa 3D hiện đại, đổi mới toàn diện giao diện người dùng (UI), sử dụng bảng mã `CodePage = 1258` (Windows-1258 tiếng Việt chuẩn VNG).
  - Mở rộng quy mô môn phái lên cao nhất lịch sử: từ 11 phái qua 14 phái đến **15 Môn Phái** (với sự xuất hiện của Tuyệt Tình Cốc và Ác Nhân Cốc).
  - Tích hợp các hệ thống độc quyền thương mại của VNG: **Hệ thống Trang bị Thiên Mệnh (`EquipBase_TM.txt`)**, **Môn Phái Tiến Giai (`menpaijinjie`)**, **Bí Bảo Trấn Phái (Slot 23)**, **Hào Hiệp Ấn (Slot 21)**, **Bang Hội Lệnh Bài (Slot 20)**, **Long Văn (Slot 19)**, **Thú Cưỡi Đỉnh Cấp / Thượng Cổ Thần Thú thuộc tính (`Seg=2207..2213`)**, và trọn bộ **43 ID Trùng Lâu/Chân-Trùng Lâu full 10 vị trí** với hiệu ứng Impact khống chế/bạo kích cực mạnh.
  - Hỗ trợ công nghệ **Dual Native 32-bit (`Bin\Game.exe`) & 64-bit (`Bin64\Game.exe`)**.
- **Danh sách 2 bản thuộc dòng VNG Tân Thiên Long 3D:**
  1. **`STT 12` (`TLBB 3D OFFLINE 3.63` - Thien Long Gate)**: Bản Gate offline chuyển giao thời kỳ đầu của Tân Thiên Long 3D VNG (nhúng `OgreMain.dll`, mở 12 phái, mini-game dân gian Việt Nam).
  2. **`STT 30` (`TanThienLong` - E:\games\TLBB\TanThienLong)**: **Client Chính Thức VNG Tân Thiên Long 3D Bản Quyền Mới Nhất (Version `3.71.5720`, 2025–2026)** — Bản duy nhất trong 34 bản đạt mốc **15 Môn Phái**, chạy dual native 32/64-bit, trọn vẹn dữ liệu Thiên Mệnh, Bí Bảo Trấn Phái và 43 ID Trùng Lâu VNG.

---

### 5.3. Dòng 3: ChangYou Classic 3.x (Giai Đoạn 2013–2026) — `10 Bản`

- **Đặc trưng nhận diện:**
  - Phát triển từ mã nguồn ChangYou 3.x nội địa Trung Quốc (thời kỳ Thần Binh Hải Vực, Đại Tống, Mạn Đà, Thiên Kiếp Lâu).
  - Quy mô môn phái từ **10 đến 16 Phái** (Mộ Dung, Đường Môn, Quỷ Cốc, Đào Hoa Đảo, Tuyệt Tình Cốc, Mạn Đà, Ác Nhân Cốc).
  - Hệ thống bổ trợ đồ sộ bậc nhất: **Long Văn + Võ Hồn + Điêu Văn + Chân Nguyên + Tinh Thông + Thần Đỉnh + Lệnh Bài + Hào Hiệp Ấn + Con Cái (Tử Nữ) + Xuyên Thấu/Xuyên Thích + KVK Liên Server**.
  - Trùng Lâu thường mở rộng từ 6 vị trí chuẩn lên **full 10 vị trí**, hoặc bung mạnh 16 dòng thuộc tính và % máu.
- **Danh sách 10 bản thuộc dòng ChangYou Classic 3.x:**
  1. **`STT 10` (`TGS - Túy Giang Sơn`)**: Bản 3.1 10 phái mở MaxLv 255, phó bản Tam Thần Huyễn Cảnh, Thương Ngô Bí Cảnh.
  2. **`STT 11` (`TLBB 3.6 OFFLINE`)**: Bản 3.61 Cầm Long Thức (12 phái, 108 anh hùng Lương Sơn, tráo tên bảng server chống leak).
  3. **`STT 13` (`TLBB_manda`)**: Bản 3.3 Mạn Đà Sơn Trang (vũ khí huyễn sắc, Sơn Hải Chiến Lệnh).
  4. **`STT 14` (`TLBB 3.78`)**: Bản Tinh Kiếm 3.78 Việt Hóa (Long Văn cấp 80 max +629 Hỏa công, Ngự Dao Bàn +50% HP, lễ hội VN).
  5. **`STT 15` (`TLBB 3.6`)**: Bản 3.6 Việt Hóa 12 phái (khảm ngọc vào Bách Bảo Nang/Rương 20 dòng, TK 102 Phù Sinh 16 dòng).
  6. **`STT 18` (`暗黑群服HoaiNiem`)**: Bản Ám Hắc 12 phái mở 21 ô trang bị (6 ô Linh Vũ, 5 món Chí Tôn Trùng Lâu + 5 món Chân Trùng Lâu).
  7. **`STT 21` (`TLBB PB14P2024`)**: Bản 14 môn phái hoàn chỉnh năm 2024 (Đào Hoa Đảo, Tuyệt Tình Cốc, Mạn Đà, KVK liên server, Thần Binh Các).
  8. **`STT 31` (`Client - SV 16phai1\TLBBV2`)**: Bản Mạn Đà 16 môn phái (thêm Mạn Đà & Ác Nhân Cốc), lõi `XYJ` + `Q546528533`, MaxLv 255, Trùng Lâu full 10 vị trí, server Việt hóa phần lớn.
  9. **`STT 32` (`TLBB PRIVATE 2020` — `醉江山`)**: Bản Túy Giang Sơn 2020 13 phái, MaxLv 255, họ `XYJ`/`XiaoXiang_`/`sanshen` như `STT 10`, còn Tiếng Trung.
  10. **`STT 35` (`3.72 一键端`)**: Bản một-click 3.72 ChangYou 经典 (`3.72.0683`), server dựng từ mã nguồn C++ chạy Linux 64-bit, 16 phái theo dữ liệu, dữ liệu gần trùng VNG `STT 30`, tiếng Trung.

---

### 5.4. Dòng 4: ChangYou Hoài Cựu (TLBB Origin 2020–nay) — `13 Bản`

- **Đặc trưng nhận diện:**
  - Nhánh ChangYou chính thức tái khởi động dự án **Thiên Long Bát Bộ Hoài Cựu (怀旧服 - TLBB Origin)** từ cuối năm 2020, sử dụng dải phiên bản `0.05.xxxx` đến `0.08.xxxx`.
  - Khôi phục tinh hoa gameplay cày cuốc cổ điển: giới hạn 9 đến 11 phái, giữ giá trị đồ chế 9x.
  - Thay thế hệ thống rườm rà của 3.x bằng các cơ chế hiện đại tối ưu: **Bộ 3 Món Thiên Giám (Slot 19–21: Sơn Hà Chí, Nhật Nguyệt Chương, Càn Khôn Bi)**, **Linh Vũ Bộ**, **Võ Ý**, **Thú Hồn**, **Phòng Đồ Ngoại Hình (Exterior)**, **Chiến Lệnh Mới**, **Điêu Văn Tiến Giai**.
  - Ở nhánh 3.72: Đưa vào **Tinh Trận (`XingZhen`)**, **Tông Môn (`Zongmen`)**, **Môn Phái Bí Pháp**, **Liên Chiêu**, **Thần Binh**, **Nội Giáp**.
  - Đột phá về công nghệ hạ tầng: Chạy **Native 64-bit (`Bin64`)**, tích hợp **AI Bot tự động train/PK (`Skynet Bot`)**, và đóng gói thương mại.
- **Danh sách 13 bản thuộc dòng ChangYou Hoài Cựu (Origin):**
  1. **`STT 16` (`TLBB_hj_ko_pack`)**: Bản gốc ChangYou Hoài Cựu 0.05.3334 (XJL7796) dạng văn bản thô chưa mã hóa.
  2. **`STT 17` (`TLBB-HJ`)**: Bản Hoài Cựu 2010 Origin Việt Hóa hoàn chỉnh giao diện.
  3. **`STT 19` (`tlbb_lee`)**: Nhánh ChangYou 3.72 Mở Rộng 11 phái (mở thêm Chân-Trùng Lâu Uyển/Thủ/Ngoa +320 4 hệ công, Tụ Nghĩa Lệnh).
  4. **`STT 20` (`tlbb129`)**: Nhánh ChangYou 3.72 Chuẩn 11 phái (repo dev riêng, VM CentOS 9, giữ 6 món Trùng Lâu kích Set 183 & 208).
  5. **`STT 22` (`4.TLBB HJ64`)**: Bản Hoài Cựu Native 64-bit v2.7 9 phái Lưu Quang (Điêu Văn Tiến Giai, Điển Tàng, Bot ngoại hình).
  6. **`STT 23` (`TLBB-HJ-10P-64bit`)**: Bản Hoài Cựu Native 64-bit v2.7 mở rộng 10 phái (Mộ Dung) và Việt hóa trọn vẹn cả 3 tầng.
  7. **`STT 24` (`tlbb2.7-vh`)**: Bản Hoài Cựu Native 64-bit v2.7 Việt Hóa gói ảnh `Material123456.axp`.
  8. **`STT 25` (`tlbb-10p-vogioi`)**: Bản Hoài Cựu 10 phái Vô Giới (sở hữu 335 bảng Config, Trùng Lâu thường 13 dòng mạnh hơn bản Chân).
  9. **`STT 26` (`tlbb-origin-skyway`)**: Bản Origin Skyway thương mại (nhúng OgreMain, mã hóa magic header `0x20260203`).
  10. ~~**`STT 27` (`Skynet_bot_ai`)**~~: bản chụp 31/10 của cùng server Skynet; đã gộp vào STT 28 và xoá 15/11 (bản gốc 08/2026 lưu ở `Skynet-bot\server_backup\ubuntu.tar.gz`).
  11. **`STT 28` (`Skynet-bot`)**: Hoài Cựu 64-bit chạy server Skynet/Lua, bot AI Phase 21 + Việt hóa server, bản chụp 03/11/2026: thêm đấu lôi đài người chơi với bot, PK đánh xa, 3 phái mới 10–12. Đây là bản đang chạy và phát triển.
  12. **`STT 29` (`Level Up Games - Thien Long Origin`)**: Bản thương mại Origin 2026 với 20 mảnh bản đồ thế giới HD vẽ chữ Tiếng Việt có dấu.
  13. **`STT 34` (`HJ 64 Ver3`)**: Bản chụp sau của `STT 22` (cùng `Server1`/`Game.exe`) chạy trên VM CentOS Stream 9, kèm bot headless Python (400 nhân vật, ~286 online) và 6 món `Chí Tôn-Trùng Lâu`.


---

## 5B. Cập Nhật STT 30 (`TanThienLong`) — Số Liệu Đo Trực Tiếp 08/11/2026

> Client-only, **không có server đi kèm** (`Launch.ini` trỏ `ttl.zing.vn` / `update.zing.vcdn.vn`, `Patch\LoginServer.txt` bị mã hóa). Đã giải mã `Config.axp` bằng khóa XOR 128 byte (khôi phục thống kê từ chính 677 bảng; header DBC `00ccbbdd` khớp ở cả 701 bảng, 0 bảng lỗi). Các số ở mục trước được đối chiếu lại như sau:

| Hạng mục | Ghi trước | Đo lại |
| :--- | :---: | :--- |
| Phiên bản | `3.71.5370` | **`3.71.5720`** (file `(version)`; `Patch\` có chuỗi vá `5370 → … → 5720`, 5370 chỉ là mốc đầu) |
| Số bảng cấu hình DBC | 686 | **701** (677 ở gốc + 24 trong thư mục con) |
| `Interface.axp` | 1.437 / 7.750 file | **7.750 file**: 1.910 Lua, 2.004 XML (1.911 cửa sổ `layout.xml`), ~3.800 ảnh |
| Trần cấp (`PlayerExpLevel`) | 119 | **150 cấp** trong bảng EXP *(119 có thể là trần mở ở server VNG, chưa xác minh)* |
| `EquipBase` / `CommonItem` | — | **24.474** / **20.066** dòng *(nhiều nhất trong 30 bản có ngày 08/11; `STT 33` thêm ngày 14/11 có `EquipBase` 26.114 dòng)* |
| `SkillTemplate` / `SkillData` / `PetAttrTable` | — | **4.441** / **20.187** / **8.443** |
| `MonsterAttrExTable` | — | **28.415** |
| `StrDictionary` | — | **149.794** dòng |
| Chữ Hán trong bảng hiển thị | “100% VN” | `EquipBase`, `CommonItem`, `MonsterAttr`, `GemInfo`: **0** ô chữ Hán; `StrDictionary`: 5/299.400 ô. `SkillTemplate_V1`: 1.929/20.784 ô còn chữ Hán *(nhiều khả năng là tên nội bộ/hiệu ứng, chưa xác minh)* |
| Mã hóa văn bản | CodePage 1258 | `System_CodePage=1258` đúng trong `System.cfg`/`Launch.ini`; byte tiếng Việt giải mã được bằng bảng `vhqueue.DEC` như các server VN khác |
| Hội thoại NV / ảnh “100% VN” | 100% | **Chưa đo lại** (Lua trong `Config.axp` cũng bị mã hóa; chưa quét ảnh) |
| 15 môn phái | 15 | Khớp: kịch bản gia nhập có số `0..15` trừ `9` (cộng 1 kịch bản `dali`) → 15 phái có số |
| Set 182 / 207 | Thiên Thương / Thiên Hựu | **Đúng** trong `EquipSetAttr` (3 món mỗi bộ). **Set 183 = “Hải ngoại tân trình”, Set 208 = “Mai”** — khác với `tlbb129`/`tlbb_lee` |
| `Seg=100` | HP 12.520, Thể/Trí 114, Thân 62, Tất cả 21 | **Đúng** (cả Né 410, Hội thủ 10, CX 1.230) |
| `Trường Tuyệt` `Seg=4151` | HP 18%… | **Đúng** (HP 18%, 4 hệ công 169/dòng, Nội/Ngoại công 1.554, CX 1.960) |
| Impact (Bạo kích +10%…) | — | **Chưa đối chiếu lại** |

**Kết luận về STT 30:** là bản dữ liệu *đầy đủ nhất* trong 30 bản có ngày 08/11 (nhiều trang bị, vật phẩm, skill, quái nhất) và là **chuẩn tham chiếu thương mại VNG**, nhưng không chạy được độc lập vì thiếu server. Điểm đáng chú ý: dải ID `10553103..10553118` (Chân·Trùng Lâu của `tlbb129`/`tlbb_lee`, `Seg 5006–5010`) là **ô trống `Chưa dùng`** ở bản VNG và `ItemSegValue` của nó chỉ có `Seg ≤ 5005` — tức hệ Chân·Trùng Lâu 3.72 của `STT 19/20/29` **không có trong bản VNG 3.71**; `Seg=100` của `tlbb129` (Né 488, Hội 45, Thân 114, Tất cả 68) cũng mạnh hơn bản VNG (Né 410, Hội 10, Thân 62, Tất cả 21).

---

## 6. Phân Loại 34 Bản Theo 4 Dòng Phát Hành

| Dòng | Thời kỳ | Trang chủ tham chiếu |
| :--- | :---: | :--- |
| **A. FPT Online** | 2007 – 2014 | <http://tl.gate.vn/> |
| **B. VNG — Tân Thiên Long 3D** | 2014 – nay | <https://ttl3d.zing.vn/index.html> |
| **C. ChangYou Classic (3.x)** | bản Trung Quốc “Tân Thiên Long” 3.x | <https://tl.changyou.com/> |
| **D. ChangYou Hoài Cựu (TLBB Origin)** | 2020 – nay | <https://tlo.vnggames.com/> · <https://tlhj.changyou.com/> |

> **Cách xếp:** theo *dòng phiên bản/dữ liệu* mà bản đó kế thừa (số build, hệ thống có trong bảng, tên thư mục), **không phải** theo nhà phát hành thật của file — hầu hết là bản cộng đồng/tư nhân Việt hóa hoặc mod; chỉ `STT 29` và `STT 30` (và phần nào `STT 26`) là client thương mại. Một số bản là **phán đoán** (ghi ở cột ghi chú).

| Dòng | STT | Bản | Ghi chú |
| :--- | :---: | :--- | :--- |
| **A. FPT Online (2007–2014)** | 01 | `TLBB026_Offline` (0.26) | Alpha 2006–07, trước khi FPT phát hành |
| | 02 | `0.85 Original` | Nguyên bản Sohu 0.85 tiếng Trung |
| | 03 | `TLBB hoixua` | 0.85 Custom, 9 phái |
| | 04 | `FullQuest` | 0.85 đầy đủ nhiệm vụ |
| | 05 | `GS-020` | 0.85 nguyên bản TQ (phục cổ) |
| | 06 | `69DO` | Bản quốc tế tiếng Anh, nền 0.85/0.9x — *không thuộc nhà phát hành VN* |
| | 07 | `GS-468` | Phục cổ 0.85 TQ, 10 phái |
| | 08 | `winner` | 0.85 Winner, 9 phái |
| | 09 | `TLBB chuyen sinh` | Chuyển Sinh 2.0 |
| | **33** | **`KyUCFPT` (cliend-sever-2007)** | FPT Launcher, 10 phái, họ `Makute7413`/`myLua` (cùng họ `STT 03/04`) |
| | 10 | `TGS` | Túy Giang Sơn (XueWu), mod 0.85 |
| | 13 | `TLBB_manda` | Mạn Đà 3.3 — *phán đoán*: khớp mốc “FPT cuối 3.0–3.3” nhưng là server TQ |
| **B. VNG Tân Thiên Long 3D (2014–nay)** | 11 | `TLBB 3.6 OFFLINE` | Cầm Long 3.61, mã hóa `.packed` |
| | 12 | `TLBB 3D OFFLINE 3.63` | Thiên Long Gate 3.63 |
| | 14 | `TLBB 3.78` | Tinh Kiếm 3.78 |
| | 15 | `TLBB 3.6` | 3.6 Việt hóa, 12 phái |
| | **30** | **`TanThienLong`** | **Client chính thức VNG `3.71.5720`** — chuẩn tham chiếu của dòng này |
| **C. ChangYou Classic (3.x)** | 18 | `暗黑群服HoaiNiem` | 3.x mod Ám Hắc 12 phái |
| | 19 | `tlbb_lee` | Dữ liệu 3.72 (`NewHJ_Script`), build `0.05.3336` |
| | 20 | `tlbb129` | Dữ liệu 3.72, nguồn gốc `经典源端129` (“Classic source”) |
| | 21 | `TLBB PB14P2024` | 14 phái, mod tư nhân trên nền 3.x |
| | **31** | **`TLBBV2` (SV 16 phái)** | Mạn Đà 16 phái, lõi `XYJ`/`Q546528533` như `STT 10`/`13` |
| | **32** | **`TLBB PRIVATE 2020` (醉江山)** | Túy Giang Sơn 2020, 13 phái, họ `XYJ` như `STT 10`, tiếng Trung |
| | **35** | **`3.72 一键端`** | 3.72 ChangYou 经典 `3.72.0683`, server từ mã nguồn C++ (Linux 64-bit), 16 phái, tiếng Trung |
| **D. ChangYou Hoài Cựu / TLBB Origin (2020–nay)** | 16 | `TLBB_hj_ko_pack` | Hoài Cựu gốc `0.05.3334` (tiếng Trung) |
| | 17 | `TLBB-HJ` | Hoài Cựu 2010 Origin |
| | 22 | `4.TLBB HJ64` | Hoài Cựu v2.7 64-bit |
| | 23 | `TLBB-HJ-10P-64bit` | Hoài Cựu 64-bit, 10 phái |
| | 24 | `tlbb2.7-vh` | Hoài Cựu v2.7 Việt hóa |
| | 25 | `tlbb-10p-vogioi` | 10 phái Vô Giới |
| | 26 | `tlbb-origin-skyway` | Origin Skyway (client thương mại có gói bảo vệ) |
| | 27 | ~~`Skynet_bot_ai`~~ | Đã xoá 15/11, gộp vào STT 28 |
| | 28 | `Skynet-bot` | Hoài Cựu 64-bit, server Skynet, bot AI + các sửa 03/11/2026 (lôi đài, PK đánh xa, phái 10–12) |
| | 29 | `Level Up Games` | **Thien Long Origin chính thức** (VN) — chuẩn tham chiếu của dòng này |
| | **34** | **`HJ 64 Ver3`** | Hoài Cựu 64-bit, bản chụp sau của `STT 22` + bot headless Python |

**Tổng:** A = 12 · B = 5 · C = 7 · D = 11 → 35 bản *(STT 27 đã xoá 15/11 nhưng giữ số thứ tự)*.

**Lưu ý khi xếp:**
- `STT 19/20` mang dữ liệu 3.72 (Dòng C) nhưng file chạy mang số build `0.05.33xx` giống Hoài Cựu (Dòng D) và script tên `NewHJ` (*Huái Jiù* = Hoài Cựu) → là bản **lai**; tôi xếp theo dữ liệu 3.72 và tên nguồn `经典` (Classic). `STT 28` (build `0.08.0207`) là server Skynet nền Hoài Cựu, không mang dữ liệu 3.72, nên ở Dòng D.
- `STT 29` (Origin chính thức) có cấu trúc trang bị gần nhánh 3.72 nhưng mang nhãn Origin nên xếp Dòng D.
- Chỉ Dòng B (`STT 30`) và Dòng D (`STT 29`) có **client thương mại làm chuẩn đối chiếu**; Dòng A và C chưa có bản chính thức trong bộ sưu tập.

## 7. Đánh Giá Chi Tiết `STT 31` (`TLBBV2` — Mạn Đà 16 Phái): Ưu, Nhược Điểm & Việc Cần Tối Ưu (15/11/2026)

**Phạm vi:** Đã chạy server thật trên VM `192.168.9.99` của hieu-pc (Ubuntu 18, RAM 4 GB, 2 nhân), client nối qua Tailscale `100.126.155.0:7301/3701`, nhân vật test `BeMov2` (Tiêu Dao 119). Số liệu dưới đây lấy từ log server, DB và một script quét dữ liệu tĩnh.

### 7.1. Ưu điểm

| # | Điểm mạnh | Chi tiết |
|---|---|---|
| 1 | **Nhiều nội dung nhất bộ sưu tập** | 16 môn phái (thêm Mạn Đà, Ác Nhân Cốc), MaxLv 255, `EquipBase` 12.890 dòng, `StandardImpact` 13.234 hiệu ứng, 5.312 file Lua server |
| 2 | **Việt hóa cao** | Bảng hiển thị client/server 98–100%, Lua server 90.8%, Lua giao diện 96.4% (xem §1) |
| 3 | **Engine gần Mạn Đà 3.3** (`STT 13`) | Có 1229/1236 hàm `LuaFn` giống nhau, binary `Server` gần như cùng kích thước. Cũng chính vì vậy mà dùng chung lỗi dữ liệu với 3.3 (xem 7.2 mục 1) |
| 4 | **Không mã hóa** | `Config.axp`, `Interface.axp` là AXP thường, server là file text, nên sửa và Việt hóa trực tiếp được |
| 5 | **Dễ vận hành sau khi đã chỉnh** | 5 tiến trình (billing, ShareMemory, World, Login, Server). Đã có `quick-restart.sh` (khởi động lại riêng Server trong khoảng 45 giây), GM tool trong game (script 686868, nút "?" ở minimap), `AutoLogin.cmd`, repo git private `TLBBV2` |
| 6 | **Build mạnh sẵn có** | Trùng Lâu bản Chân đủ bộ 182 (4/4) + 207 (5/5), Thần Khí `Phù Sinh` Seg=3009, Long Văn Seg=4150, đá quý C9 |

### 7.2. Nhược điểm / lỗi đã gặp

| # | Vấn đề | Mức độ | Trạng thái |
|---|---|---|---|
| 1 | **Đồ tham chiếu Impact không tồn tại thì server bị abort** (hiện thông báo "Bảo trì máy chủ") | 🔴 Cao | Huệ Bổ `10422016`/`10423026` (Impact 5952–5955) **đã sửa**. Lần quét đầu tìm thêm `10303401` Diệt Hồn Luân Hồi Câu (Impact `9423`) và 2 Impact con thiếu (`13402`, `25546`). **15/11/2026 đã sửa:** `9423` dựng theo dãy 9419–9425 của V2, `13402` lấy từ Mạn Đà 3.3, `25528` tắt Impact con `25546`. Quét lại: 0 lỗi |
| 2 | **Có 167 dòng trong `Script.dat` trỏ tới file Lua không tồn tại** | 🟠 Trung bình | **15/11/2026:** đã bổ sung 51 file từ các bản khác, còn 116 file. Danh sách ở `TLBBV2/docs/SCRIPT_THIEU_FILE.md`, các dòng `Script.dat` vẫn giữ nguyên. Ban đầu nhiều nhất ở `XYJ/Commonitem` (17), `obj/tangmen` (15), `XYJ/PVP` (14), `JiuFeng/WuZiPu` (9), `event/taohuadao` và `obj/taohuadao` (14). Hệ quả: NPC hoặc vật phẩm Đường Môn, Đào Hoa Đảo, PvP có thể bấm mà không có phản ứng. Ngoài ra có 313 file Lua không nằm trong `Script.dat` |
| 3 | **Lệnh GM chat `!!` gần như không hoạt động** (`!!addyuanbao`, `!!levelup`) | 🟢 Đã xử lý | Dùng GM tool trong game (giao diện GMToolSimple của hoixua, script 686868 của 69DO) thay cho lệnh chat |
| 4 | **Client không tự cập nhật số KNB / Điểm tặng** sau khi server cộng | 🟢 Không lỗi | Đã kiểm tra trong game 15/11/2026: client cập nhật số ngay sau khi GM tool cộng, không cần sửa |
| 5 | **ShareMemory ghi đè DB** | 🟠 | Sửa DB khi server đang chạy thì mất thay đổi. Khi lưu nhân vật, dòng item bị xóa sẽ thành `guid=0`, nên khôi phục phải chép lại cả dòng |
| 6 | **Billing yêu cầu cột lạ** (`web.account`: `id_card`, `is_online`, `is_lock`) | 🟡 | Đã thêm cột. Nếu nạp lại DB gốc thì sẽ lỗi "Kết nối thất bại" |
| 7 | **`run.sh` xóa toàn bộ `Server/Log/*` mỗi lần khởi động** | 🟢 Đã sửa 15/11/2026 | `run.sh` giờ chuyển log cũ sang `Server/logbak/<ngày giờ>/` (giữ 30 bản) và luôn tạo `Server/Log` |
| 8 | **Bảo mật lỏng** | 🟠 | `billing` để `auto_reg: true` (ai đăng nhập cũng tự tạo tài khoản). MySQL `root@%` mở cổng 3306 trên mọi interface, web cổng 80. Mật khẩu root DB nằm trong `config.yaml`, `odbc.ini`, `LoginInfo.ini`. Hiện chỉ an toàn vì VM nằm sau NAT, chỉ mở portproxy 7301/3701 |
| 9 | **Tài nguyên VM chật** | 🟡 | RAM 4,2 GB, lúc chạy chỉ còn khoảng 190 MB khả dụng (swap 4 GB mới dùng 24 MB). Binary `Server` 428 MB, 32-bit, đã stripped (không debug được bằng symbol) |
| 10 | **Hai bộ Trùng Lâu cùng tên "Thiên Thương"** (182 bản Chân, 4 món, không có Đới; 235 bản thường, 5 món) | 🟡 | Mặc Đới thì tooltip luôn hiện 1/5. Không phải lỗi, nhưng dễ gây nhầm |

### 7.3. Việc cần tối ưu (ưu tiên từ trên xuống)

1. **Chặn crash do dữ liệu:** thêm Impact `9423`, `13402`, `25546` (lấy từ FullQuest, 69DO hoặc tlbb129 như đã làm với 5952–5955), hoặc đặt cột 20 của `10303401` thành `-1`. Mỗi lần thêm đồ mới đều chạy lại script quét `EquipBase` → `StandardImpact`.
2. **Giữ log khi crash:** sửa `run.sh` để chuyển `Server/Log` sang `Server/logbak/<ngày giờ>/` thay cho `rm -rf`, và luôn `mkdir -p Server/Log`. Bài học 15/11/2026: khi đóng gói gs mà bỏ thư mục Log thì server không ghi log nào cho tới khi tạo lại thư mục.
3. **Dọn `Script.dat`:** với 167 dòng thiếu file, hoặc lấy file từ bản cùng họ (`STT 13` Mạn Đà 3.3, `STT 10` TGS, `STT 32` Túy Giang Sơn), hoặc comment dòng đó và tắt NPC tương ứng. Kiểm tra trước Đường Môn và Đào Hoa Đảo vì là phái chơi được.
4. **Bảo mật:** tắt `auto_reg`, đặt `bind-address=127.0.0.1` cho MySQL (billing, Login và World đều chạy cùng VM), bỏ `root@%`, đổi mật khẩu DB khỏi giá trị mặc định của bản phân phối.
5. **Backup định kỳ:** cron hằng ngày `mysqldump tlbbdb web | gzip` vào `/root/backup/`, giữ khoảng 7 bản. Hiện chỉ có bản backup làm tay `hieupc_*_20261115_065917`.
6. **Tài nguyên:** tăng RAM VM lên 6–8 GB nếu chạy lâu hoặc có nhiều người, theo dõi `free -m` cùng log `ShareMemory`.
7. **Trải nghiệm GM:** nút "Thông báo" (request 22) đang trùng với "Buff dame" nên cần tách riêng và cho client gửi kèm nội dung.
8. **Dữ liệu chưa Việt hóa phía server:** `SkillData_V1` (36%), `ImpactSEData_V1` (3,4%). Đây là phần hiển thị tên kỹ năng và buff.

**Chưa kiểm:** chưa chơi thử nội dung 2 phái mới (Mạn Đà, Ác Nhân Cốc); chưa kiểm hiệu ứng thật của Set 182/207 và Impact Huệ Bổ (Phong Huyết/Ma Tý) khi đánh; chưa xác nhận NPC nào thực sự gọi tới 167 script thiếu file; chưa thử tải nhiều người.

## 8. So Sánh 5 Bản Đang Phát Triển Để Chọn Nền Lâu Dài (21/11/2026)

> **Nguồn:** `Skynet-bot\docs\SO_SANH_TLBB129_VA_SKYNET.md`, `SO_SANH_HJ64_VA_SKYNET_BOT.md`, `KIEN_TRUC_HE_THONG.md` (hoixua), `HJ 64 Ver3\docs\KIEN_TRUC_HE_THONG.md`, `HJ 64 Ver3\docs\SO_SANH_HJ64_VA_TLBB026.md`, `TINH_NANG_SERVER.md` §2 và §5.5, mục 1 và mục 7 của file này. Kiểm thêm ngày 21/11: liệt kê thư mục `Data\Interface`, `Data\Config` của client Skynet-bot và `ubuntu\configs` để biết hệ thống nào đã có giao diện và bảng.
>
> **Phạm vi:** 5 bản đã chạy thật và có người sửa: `STT 03` TLBB hoixua, `STT 20` tlbb129, `STT 31` TLBBV2, `STT 34` HJ 64 Ver3, `STT 28` Skynet-bot. Phần lớn số liệu lấy từ các tài liệu trên, không đo lại. Năm bản chưa từng được đo trên cùng một máy.

### 8.1. Kết luận

**Chọn `STT 28` Skynet-bot làm nền phát triển lâu dài.** Lý do quyết định không phải tốc độ nạp, mà là: đây là bản duy nhất có **toàn bộ mã nguồn logic server** (Lua trên skynet). Bốn bản còn lại đều chạy lõi C++ đóng, nên mọi thứ nằm trong lõi (công thức, gói tin, hệ thống mới, AI phía server) chỉ làm được bằng hook hoặc vá nhị phân.

Ba điều cần biết trước khi dồn sức:

1. **Tốc độ nạp chủ yếu đến từ client** (x64, Direct3D 11, engine 0.08), không phải từ server skynet. HJ 64 Ver3 cũng có client x64 + D3D11, nên về độ mượt hình ảnh hai bản này cùng hạng. Điểm Skynet-bot hơn hẳn HJ 64 là server mở và bot nhẹ.
2. **Client của cả 5 bản đều đóng** (`Game.exe` không có mã nguồn). Skynet-bot làm được mọi thứ ở server, nhưng tính năng nào cần engine client vẽ thứ mới thì vẫn bị chặn. Phần lách được: client Skynet-bot để rời `Data\Interface` và `Data\Config`, nên thêm được cửa sổ giao diện mới bằng Lua/XML và gọi server qua gói script chung.
3. **Skynet-bot đang ít hệ thống hơn tlbb129 và TLBBV2.** Trong 18 hệ thống lớn (`TINH_NANG_SERVER.md` §2), client Skynet-bot không có giao diện lẫn bảng cho Long Văn, Chân Nguyên, Tinh Thông, Tinh Trận/Tông Môn, Con Cái, Hào Hiệp Ấn, Lệnh Bài/Thần Đỉnh, thành tựu (kiểm 21/11). Các hệ thống này phải **dựng mới** cả giao diện lẫn logic, không chép sang được.

Vì vậy "gộp mọi tính năng của các bản khác vào Skynet-bot" làm được về phía server, còn phía client thì tuỳ từng tính năng. Lộ trình chia theo mức khả thi nằm ở `Skynet-bot\docs\ROADMAP.md` mục 9.

### 8.2. Nền tảng

| | `03` hoixua | `20` tlbb129 | `31` TLBBV2 | `34` HJ 64 Ver3 | `28` Skynet-bot |
|---|---|---|---|---|---|
| Dòng game | 0.85 (2009) | ChangYou 3.72 | Mạn Đà 16 phái (engine 0.85 mở rộng XYJ) | Hoài Cựu LL2.7 | Hoài Cựu 0.08, server viết lại |
| Client | x86, D3D9, nén ASPack | x86, D3D9 | x86, D3D9, đã gỡ vỏ | **x64**, D3D11 | **x64**, D3D11 |
| Bảng và giao diện client | Trong `.axp` (phải đóng gói lại) | Để rời | Trong `.axp` | Để rời | **Để rời, nằm trong git** |
| Lõi server | C++ 32-bit, **còn symbol** | C++ 64-bit, đã strip, có `Serverhook.so` | C++ 32-bit, đã strip | C++ 64-bit, logic trong `libNew*.so`, có dấu vết vá nhị phân | **skynet + Lua 5.4, có mã nguồn** (trừ `llicense.so`) |
| Số tiến trình | 4 + billing | 5 | 5 | 5 + billing + Redis | 1 binary, 5 node |
| Dữ liệu người chơi | MySQL + ShareMemory (blob) | MySQL + ShareMemory (blob) | MySQL + ShareMemory (blob) | MySQL + Redis + ShareMemory | **MongoDB, document đọc được** |
| Số phái | 9 | 11 | **16** | 12 theo dữ liệu (phái 10–12 chưa xác nhận trong game) | 12 |
| Cấp tối đa (bảng EXP) | 119 theo cấu hình | 150 | 255 | 150 | 255 |
| Script nội dung | 4.489 file Lua | 5.198 | 5.311 | 5.121 | 3.741 (dạng class, UTF-8) |
| Hệ điều hành | Docker Ubuntu 10.04 i386 | VM CentOS 9 | VM Ubuntu 18 | VM CentOS Stream 9 | VM Ubuntu 22.04 |
| Quản lý mã | git + `deploy.py` | git, chép tay lên VM | git, chép tay lên VM | Không thấy git, sửa tay trên VM | git + `deploy.py` (kiểm cú pháp, test, tag, rollback) |

### 8.3. Khả năng tuỳ biến theo từng tầng

Đây là tiêu chí quan trọng nhất cho phát triển dài hạn.

| Việc cần làm | `03` hoixua | `20` tlbb129 | `31` TLBBV2 | `34` HJ 64 Ver3 | `28` Skynet-bot |
|---|---|---|---|---|---|
| NPC, nhiệm vụ, sự kiện, shop, rơi đồ | Được (Lua) | Được | Được | Được | Được |
| Áp dụng thay đổi script | Khởi động lại, người chơi văng | Khởi động lại `Server`, văng | Khởi động lại `Server` (~45 s), văng | Khởi động lại, văng | **Nạp nóng ~1 s, không ai văng** |
| Lỗi script | Có thể làm sập `Server` | Có thể làm sập | Dữ liệu sai làm `Server` abort (đã gặp) | Như trên | Chạy trong `xpcall`, **không sập** |
| Sửa bảng số liệu | Được, khởi động lại | Được, khởi động lại | Được, khởi động lại | Được, khởi động lại | Được, khởi động lại **cả cụm** (~3 phút + 2,5 phút bot); không nạp nóng bảng vì vượt RAM |
| Công thức chiến đấu, cách tính chỉ số, bộ đồ | Không (hook `LD_PRELOAD` về lý thuyết) | Chỉ bằng `Serverhook.so` | Không | Không (vá nhị phân) | **Được, sửa Lua** |
| Thêm gói tin phía server | Không | Không | Không | Không | **Được** (194/225 gói CG đã có handler) |
| Hệ thống mới hoàn toàn | Không | Không | Không | Không | Server: được. Client: chỉ khi dựng được giao diện bằng Lua/XML và dùng gói có sẵn |
| Sửa dữ liệu người chơi | Tắt hẳn server, giải mã blob | Như bên | Như bên | Tắt hẳn (Redis ghi đè) | Truy vấn MongoDB; tắt bot hoặc cho người chơi thoát trước |
| AI phía server (bot, quái thông minh) | Không có API tạo người chơi giả | Không | Không | Không | **Được**, đang có ~240 bot |
| Thêm giao diện client | Được, phải đóng gói `Interface.axp` | Được, file rời | Được, phải đóng gói | Được, file rời | Được, file rời |
| Sửa engine client | Không | Không | Không | Không | Không (đã vá tay hai chỗ; có cơ sở dữ liệu IDA ở máy dev) |
| Chép nội dung từ bản khác | Dễ (cùng họ 0.85) | Dễ (đổi tiền tố ID) | Dễ | Dễ | Phải chuyển sang dạng class; đã có `tools/port_sohu.py`. ID đồ khác nên phải đối chiếu theo tên |
| Test tự động | 86 test cho botd | Không | Không | Không | 16 file test, `deploy.py` tự chạy |

### 8.4. Nội dung và hệ thống đang có

| | `03` hoixua | `20` tlbb129 | `31` TLBBV2 | `34` HJ 64 Ver3 | `28` Skynet-bot |
|---|---|---|---|---|---|
| 24 hạng mục bộ đồ zFatherOld (`TINH_NANG_SERVER.md` §5.5) | 2 | **20** | 13 | 10 | 4 |
| Hệ thống riêng đáng kể | Nhiệm vụ đầy đủ nhất; Thần Khí Phù Sinh; Trùng Lâu 10 vị trí | Long Văn, Chân Nguyên, Tinh Thông, Con Cái, Tinh Trận, Võ Hồn, Thần Binh; hook thần khí | 16 phái; Lệnh Bài, Hào Hiệp Ấn, Con Cái; Trùng Lâu 10 vị trí; ngọc kép | Chiến Lệnh mới, Điển Tàng, dung hợp thú hồn, Chí Tôn Trùng Lâu | Võ Hồn, Điêu Văn tiến giai, Thiên Giám, Thần Binh, Chiến Lệnh, Đỉnh Phong, phòng đồ; Thương hội; BXH; lôi đài với bot |
| Việt hoá chữ client | 100% | 95% bảng, 99,9% Lua | 98–100% bảng hiển thị | ~100% bảng hiển thị | 99,9–100% |
| Việt hoá server | Bảng 99,8%, Lua 80,8% | Bảng 77,6%, Lua 99,7% | Bảng 65%, Lua 90,8% | Lua 99,8%, bảng kỹ năng còn Hán | Tên vật phẩm, NPC, thông báo ra client đã dịch; bảng `configs` phần lớn còn Hán (không ra client) |
| Việt hoá ảnh | 100% | 3.379 ảnh đã vá | Chưa kiểm | Bản đồ còn chữ Hán | 77–97% tuỳ lần đo |
| Điểm nội dung còn yếu | Ít hệ thống nhất | – | 116 script thiếu file; 2 phái mới chưa ai chơi thử | Phái 10–12 chưa xác nhận | Cốt truyện mỏng sau Đại Lý (đã port 6 chương, chưa ai chơi thử); 158 NPC trỏ file thiếu (khảo sát 16/11) |

### 8.5. Vận hành và an toàn dữ liệu

| | `03` hoixua | `20` tlbb129 | `31` TLBBV2 | `34` HJ 64 Ver3 | `28` Skynet-bot |
|---|---|---|---|---|---|
| Deploy | Một lệnh, qua SSH | Chép tay | Chép tay | Sửa tay trên VM | Một lệnh, có rollback |
| Sao lưu DB tự động | Có, hằng ngày | Chưa thấy | Chưa có (đề xuất ở 7.3) | Chưa thấy | Có, hằng ngày, kéo về máy dev |
| Mất dữ liệu khi sập | Tối đa 15 phút; kill cứng ShareMemory mất hết | Như bên | Như bên | Lỗi 8 khi tắt VM ngang | Agent lưu khi thoát và định kỳ; không có tầng ShareMemory |
| Script khởi động | Đọc được | Đọc được | Đọc được | **Binary shc, không đọc được** | Đọc được |
| Bảo mật đáng lo nhất | Mật khẩu DB trong file đã commit; `auto_reg` | Mật khẩu trong nhiều file | `auto_reg`, MySQL mở mọi IP | **Mật khẩu root phát kèm client; addon GM chỉ kiểm token** | MongoDB chưa bật xác thực (giữ có chủ đích tới khi mở chính thức) |
| Ổn định lâu dài | Đã chạy 24 giờ với 50 bot, RAM đứng | Lõi chạy lâu năm | Lõi chạy lâu năm, VM chật RAM | Máy hết RAM, dùng swap | RAM Game tăng 2,9 → 3,8 GB sau một đêm; server do một người viết lại, nhiều chỗ mới thử bằng probe |

### 8.6. Hiệu năng và bot

| | `03` hoixua | `34` HJ 64 Ver3 | `28` Skynet-bot |
|---|---|---|---|
| Bot là gì | Client giả Python ngoài server | Client giả Python ngoài server | Service Lua trong server, không gói tin |
| Số bot đã chạy | 250 mặc định; 350 trong 15 phút | 286 | 240 |
| CPU | `Server` 78% (250 bot), 104% (350 bot); luồng nặng nhất 11–13% một nhân | Load 5,0–7,5 trên 6 nhân | ~40% nền, 56–67% với 200 bot |
| Thời gian lên đủ bot | 15–30 phút | ~15 phút | **~2,5 phút** |
| Bot có thử được lõi server như người thật | Có | Có | Không (bot đi đường riêng trong server) |

`STT 20` và `STT 31` không có bot. Phía client: hai bản x64 + D3D11 (`28`, `34`) không bị trần 4 GB RAM và vẽ nhẹ CPU hơn ba bản x86 + D3D9; engine 2009 của hoixua vẽ mọi thứ trên một luồng nên giật ở chỗ đông dù card mạnh.

### 8.7. Xếp hạng theo tiêu chí

Thứ tự từ tốt nhất; đây là đánh giá định tính từ các bảng trên, không phải điểm đo.

| Tiêu chí | Thứ tự |
|---|---|
| Tuỳ biến lõi server dài hạn | **28** ≫ 03 (còn symbol) > 20 (có hook) > 34 > 31 |
| Sửa nhanh khi đang có người chơi | **28** ≫ 31 ≈ 20 ≈ 03 > 34 |
| Số hệ thống có sẵn | 20 > 31 > 34 > 28 > 03 |
| Dễ chép nội dung từ kho server cũ | 31 ≈ 20 ≈ 03 > 34 > 28 |
| Client mượt, dư địa đồ hoạ | **28** ≈ 34 ≫ 20 > 31 > 03 |
| Quy trình dev, test, deploy | **28** ≈ 03 ≫ 20 ≈ 31 > 34 |
| Ổn định đã chứng minh | 20 ≈ 31 ≈ 03 > 34 > 28 |
| Bot làm server đông | **28** (nhẹ, sửa sâu được) > 03 > 34 |

Skynet-bot đứng đầu ở những tiêu chí **không mua lại được bằng công sức** (mã nguồn lõi, nạp nóng, client x64). Nó thua ở những tiêu chí **bù được bằng công sức** (số hệ thống, nội dung, độ ổn định). Với mục tiêu phát triển lâu dài thì đây là lựa chọn đúng. Nếu mục tiêu là mở server sớm với nhiều hệ thống nhất mà ít phải viết mới, tlbb129 vẫn hơn.

### 8.8. Vai trò của bốn bản còn lại sau khi chọn Skynet-bot

| Bản | Giữ để làm gì |
|---|---|
| `03` hoixua | Nguồn nhiệm vụ và cốt truyện đầy đủ (đã port 6 chương sang Skynet-bot); mẫu GM tool; nơi chạy bot Python để thử ý tưởng điều phối và lớp xã hội |
| `20` tlbb129 | Nguồn thiết kế và số liệu cho Long Văn, Chân Nguyên, Tinh Thông, Con Cái, Tinh Trận; nguồn ảnh và bảng đã Việt hoá; 97 hướng dẫn debug |
| `31` TLBBV2 | Nguồn dữ liệu 4 phái còn thiếu (Đường Môn, Quỷ Cốc, Đào Hoa Đảo, Tuyệt Tình Cốc), Lệnh Bài, Hào Hiệp Ấn, Trùng Lâu 10 vị trí |
| `34` HJ 64 Ver3 | Cùng dòng client với Skynet-bot nên là nguồn **gần nhất** về bảng và giao diện: Chiến Lệnh mới, Điển Tàng, dung hợp thú hồn; mã bot xã hội Python |

Không cần giữ cả bốn server chạy thường trực. Chỉ bật khi cần đối chiếu hành vi gốc.

### 8.9. Chưa kiểm, rủi ro

- Chưa bấm giờ vào game và chuyển cảnh của 5 bản trên cùng một máy; nhận định "mượt hơn" dựa trên kiến trúc client và cảm nhận khi chơi.
- Chưa đo trần người chơi thật của Skynet-bot. Mỗi scene là một service Lua, chưa biết một cảnh đông chịu được bao nhiêu người.
- Chưa thử đưa tài nguyên của client x86 (TLBBV2, tlbb129) vào client 0.08 x64: model, hiệu ứng, kỹ năng của 4 phái còn thiếu có thể không tương thích định dạng.
- `llicense.so` vẫn là binary đóng trong Skynet-bot; nếu không nạp được thì server dừng.
- Skynet-bot do một người viết lại; nhiều tính năng mới thử bằng probe, chưa có người chơi thật dùng lâu.

### 8.10. Cập nhật 25/11/2026: thêm `STT 35` tlbb372 (3.72 一键端) vào so sánh

> **Nguồn:** `TINH_NANG_SERVER.md` §5.6 (đo 24/11), [DANH_GIA_372DRAGON_CHO_TLBB372.md](DANH_GIA_372DRAGON_CHO_TLBB372.md), `TanThienLong\ttl-server\tools\reference\cy372_server\README.md`, repo mới `E:\games\tlbb_draft\tlbb372\3.72` (`docs\HUONG_DAN_SU_DUNG.md`, `docs\DIEM_CAN_CAI_THIEN.md`). Kiểm thêm ngày 25/11: dựng git + `tools\deploy.py`, chạy server trên VM của hieu-pc, vào game bằng nhân vật `123456` (Tô Châu) qua Tailscale, đăng nhập lại ngay sau khi tắt game.
>
> Lúc lập mục 8 (21/11), bản này chưa được xét vì chưa có ai sửa. Từ 25/11 nó có repo, công cụ deploy và tự đăng nhập như tlbb129, nên được đưa vào.

**Điểm làm thay đổi kết luận 8.1:** mục 8.1 chọn Skynet-bot vì đó là "bản duy nhất có toàn bộ mã nguồn logic server". `STT 35` cũng có **toàn bộ mã nguồn C++ của 5 server** (Billing, Game, Login, ShareMemory, World; khoảng 422.000 dòng, CMake, build trong VM), nên lý do đó không còn là độc quyền. Khác biệt còn lại: Skynet-bot sửa bằng Lua và nạp nóng, còn `35` phải build lại C++ rồi khởi động lại tiến trình.

#### 8.10.1. Nền tảng (đặt cạnh hai bản gần nhất)

| | `20` tlbb129 | `35` tlbb372 | `28` Skynet-bot |
|---|---|---|---|
| Dòng game | ChangYou 3.72 (0.05.3336) | ChangYou 3.72.0683 经典 (client "9509") | Hoài Cựu 0.08, server viết lại |
| Client | x86, D3D9, bảng và giao diện để rời | x86 + **x64**, build 09/11/2026, 22 GB; bảng `.packed` trong `Config.axp`, Lua trong `Interface.axp` | x64, D3D11, để rời |
| Lõi server | C++ 64-bit đã strip + `Serverhook.so` | **C++ 64-bit build từ mã nguồn có sẵn** | skynet + Lua 5.4, có mã nguồn |
| Số phái | 11 | **16** theo dữ liệu (chưa vào game xác nhận) | 12 |
| Script nội dung | 5.198 Lua | **6.781** Lua | 3.741 |
| Hệ thống có bảng (17 hệ, §5.6.2 của `TINH_NANG_SERVER.md`) | 14 | **16** | – |
| Gần bản thương mại VNG | ID `EquipBase` 80%, `CommonItem` 48% | **98% / 96%** | ID khác, đối chiếu theo tên |
| Hệ điều hành | VM CentOS 9 | VM CentOS Stream 9, systemd `tlbb.target` | VM Ubuntu 22.04 |
| Quản lý mã | git, chép tay lên VM | **git + `deploy.py`** (so md5, sao lưu, build C++ trong VM, khởi động lại qua systemd), từ 25/11 | git + `deploy.py` |
| Việt hoá | Gần xong (Lua 99,7%, client 95%, 3.379 ảnh) | **Chưa** (toàn bộ tiếng Trung) | 99,9–100% chữ client |
| Bot | Không | Robot C++ trong GameServer (F276 `RobotManager`, [SO_SANH_HJ64_VA_SKYNET_BOT.md](SO_SANH_HJ64_VA_SKYNET_BOT.md) §14) | ~240 bot Lua |

#### 8.10.2. Khả năng tuỳ biến (thêm cột `35` vào bảng 8.3)

| Việc cần làm | `35` tlbb372 |
|---|---|
| NPC, nhiệm vụ, sự kiện, shop, rơi đồ | Được (Lua) |
| Áp dụng thay đổi script | Khởi động lại riêng GameServer (`quick-restart.sh`, ~10 s tới khi cổng 1450 nghe), người chơi văng |
| Công thức chiến đấu, chỉ số, bộ đồ | **Được, sửa C++** rồi build lại (chưa thử build qua `deploy.py`) |
| Thêm gói tin phía server | **Được** (có mã gói tin cả hai chiều) |
| Hệ thống mới hoàn toàn | Server: được (C++). Client: như các bản khác, chỉ khi dựng được giao diện bằng Lua/XML |
| Sửa dữ liệu người chơi | MySQL + ShareMemory (blob) như tlbb129; có mã nguồn nên đọc được cấu trúc blob thay vì đoán |
| Thêm giao diện client | Được nhưng phải vá `Interface.axp` (đã làm cho tự đăng nhập, 25/11) |
| Test tự động | Không |

#### 8.10.3. Vận hành (thêm cột `35` vào bảng 8.5)

| | `35` tlbb372 |
|---|---|
| Deploy | Một lệnh, sao lưu bản cũ trên VM |
| Sao lưu DB tự động | Chưa |
| Script khởi động | systemd, đọc được |
| Bảo mật đáng lo nhất | **Billing không kiểm mật khẩu** (`LBAskAuthHandler` trả thành công cho mọi mật khẩu); mật khẩu SSH/DB/GM trong `HuongDanSuDung.txt` của bản gốc |
| Ổn định | Port liên tục 08–11/2026 (31 binary `*.before-*` trong VM); `luaerror.log` có một lỗi lặp mỗi 10 giây (`GetActivityParam`); đĩa VM đã dùng 83% |

#### 8.10.4. Xếp hạng lại (chèn `35` vào bảng 8.7)

| Tiêu chí | Thứ tự |
|---|---|
| Tuỳ biến lõi server dài hạn | **28** ≈ **35** ≫ 03 > 20 > 34 > 31 (28 hơn ở nạp nóng; 35 hơn ở chỗ giữ nguyên lõi thương mại) |
| Sửa nhanh khi đang có người chơi | **28** ≫ 35 ≈ 31 ≈ 20 ≈ 03 > 34 |
| Số hệ thống có sẵn | **35** > 20 > 31 > 34 > 28 > 03 |
| Gần bản thương mại (dữ liệu) | **35** ≫ 20 > 31 |
| Dễ chép nội dung từ kho server cũ | 35 ≈ 31 ≈ 20 ≈ 03 > 34 > 28 |
| Client mượt, dư địa đồ hoạ | 28 ≈ 34 ≈ 35 (có x64) ≫ 20 > 31 > 03 |
| Quy trình dev, test, deploy | 28 ≈ 03 > 35 ≫ 20 ≈ 31 > 34 |
| Việt hoá sẵn | 03 ≈ 28 > 20 > 31 > 34 ≫ **35** |
| Ổn định đã chứng minh | 20 ≈ 31 ≈ 03 > 35 ≈ 34 > 28 |

#### 8.10.5. Nhận định

- `35` là bản **duy nhất vừa có mã nguồn server vừa giữ nguyên lõi và dữ liệu ChangYou 3.72**. Nó thắng tlbb129 ở mọi tiêu chí trừ Việt hoá và độ ổn định đã chứng minh; cả hai cái đó bù được bằng công sức (dữ liệu trùng ID VNG 96–98% nên phần bảng ghép được theo ID).
- So với Skynet-bot: Skynet-bot vẫn hơn ở nạp nóng, bot nhẹ, test tự động và đã Việt hoá. `35` hơn ở số hệ thống, 16 phái, dữ liệu sát bản thương mại và lõi gốc đã chạy nhiều năm (không phải viết lại).
- Kết luận 8.1 không đổi cho hướng "client 0.08 x64 + server Lua". Nếu mục tiêu là **server 3.72 đầy đủ hệ thống, sửa được tận gốc**, thì `35` thay `20` làm nền; tlbb129 lui về làm nguồn bản dịch (bộ nhớ dịch, ảnh) cho `35`.
- Việc đầu tiên ở `35`: Việt hoá (`tlbb372\3.72\docs\HUONG_DAN_VIET_HOA_372.md`).

**Chưa kiểm:** chưa vào game thử từng hệ thống và 16 phái của `35`; chưa thử build C++ qua `deploy.py`; chưa đo CPU/RAM khi có robot; chưa thử mở trang GM qua Tailscale.

---

## 9. Cập Nhật 30/11/2026: Thêm `STT 36` (`TLBB HJ64 15P`) & So Sánh Với `STT 34` (`HJ 64 Ver3`)

- **Nguồn:** đối chiếu trực tiếp client `TLBB HJ64 15P\1. Client HJ64\Data\Config` với `HJ 64 Ver3\Client Ver3.0\Data\Config`, và SSH vào máy ảo `192.168.200.128` đo server đang chạy `/home/tlbb1` + backup đầy đủ.
- **Cùng nhánh:** cả hai là **Hoài Cựu 64-bit LL2.7**, cùng engine `Server1`/`libNew*.so`/`libFoxScriptEngine.so`, cùng máy ảo CentOS Stream 9. `HJ64 15P` là bản **đóng gói mới hơn** của `HJ 64 Ver3`.
- **Khác biệt chính (15P so với Ver3):**
  - **+3 phái** → 15 phái theo dữ liệu (`XinFa_V1` thêm hệ 13/14/15; Ver3 có 12: 0–8, 10–12). Chưa rõ tên 3 phái mới, chưa vào game xác nhận.
  - **`EquipBase` +546 ID** (20.505 vs 19.959): chủ yếu Thần Khí `1030xxxx` (+198) và thú cưỡi `1014xxxx` (+153), còn `1012xxxx` +141, `1011xxxx` +36, Trùng Lâu +18. Vẫn giữ 6 món `Chí Tôn-Trùng Lâu` `Seg=116`.
  - **108/376 bảng `Data\Config` khác nội dung**; `Config.axp` gói lại nhỏ hơn (246 MB vs 472 MB).
  - **Khởi động:** 15P dùng bảng điều khiển **`Chay Game.exe`** 1-click (bật/tắt server + bot + game, đăng ký TK) và **Tool Bot** web, thay cho launcher Hán `TLBB单机登陆器.exe` của Ver3.
- **Giống nhau:** MaxLv **150**, server stack (MySQL 8 + Redis, billing Go, 3 bot systemd), server `Public/Config` 222 bảng, mức Việt hóa (text hiển thị ~100% VN; bảng kỹ năng/ngọc server + ảnh bản đồ còn Hán).
- **Backup 30/11/2026** (`Server HJ64 Backup\`): `gs_home` (384 MB), `bot_botd` (28 MB), 4 dump DB, `redis_dump.rdb`, `sys` (systemd + script + cấu hình), `SHA256SUMS.txt` + `INFO`. Dump lúc server chạy; vài phút cuối nhân vật online có thể chưa vào DB.
- **Chưa kiểm:** tên 3 phái 13/14/15; chưa vào game bằng client này; chưa đo % Việt hóa từng bảng server của 15P (suy từ nhánh STT 34).

## 10. Cập Nhật 06/12/2026: Thêm `STT 37` (`tlbb_lee_c++` — Server HJ 15p Viết Lại Bằng C++17)

> ⚠️ **LƯU Ý ĐẶC BIỆT — NGUỒN RẤT QUÝ:** `STT 37` là **mã nguồn C++17 viết lại toàn bộ server** (GameServer + World + Login + ShareMemory + billing Go), không phải bản vá nhị phân. Khi đụng tới phải **phân tích kỹ**: đọc `docs/PROJECT_STATUS.md`, `docs/M10_NGHIEM_THU.md`, `analysis/server/*` (nếu có) trước khi sửa; không xoá/ghi đè bản gốc `E:\games\tlbb_lee_c++\*.tar.gz`; mọi thay đổi làm trên bản sao. Chú ý 4 thư mục bị đổi tên khi giải nén trên Windows (`src/login~case2`, `src/world~case2`, `src/Common~case2`, `src/ShareMemory~case2`): build phải giải nén lại trên Linux hoặc đổi tên về gốc.

- **Nguồn:** `E:\games\tlbb_lee_c++` gồm `CLIENT.rar` (client, đã giải nén ra `CLIENT\`), `tlbb_src.tar.gz` (mã nguồn), `tlbb15p2910.tar.gz` (gói server chạy), `tlbbsrc_update.tar.gz` (binary mới), `tlbbdbHJ.sql` (DB). Ba file `.tar.gz` giải nén 06/12/2026, mỗi file một thư mục, đủ 2.288 + 10.962 + 126 file; ghi chú đổi tên/symlink ở `_EXTRACT_NOTES.txt`.
- **Không nhầm với `STT 19` (`tlbb_lee`, `E:\games\tlbb_lee`):** `STT 19` là server 3.72 `tlbbsrc1510` (binary). `STT 37` là **nhánh Hoài Cựu 15 phái** của cùng tác giả, viết lại thành mã nguồn.
- **Server chuẩn để chạy:** `tlbb15p2910\tlbbsrc` (thư mục `/home/tlbbsrc` trên VPS): `Server/` (Config, ServerBD, `srcbin/` 4 binary), `Public/` (208 bảng, 5.257 Lua, Scene), `billing` + `config.yaml`, `start.sh`/`stop.sh` (thứ tự ShareMemory → World → Server → billing → Login, log ở `run/<giờ>/`). Muốn binary mới nhất thì thay `Server/srcbin/*` bằng `tlbbsrc_update\srcbin\*` (31/10, có thêm `fud_layout.json`). **Không có** `Server` gốc + `Serverhook.so` trong gói (chỉ còn `libFoxScriptEngine.so`, `libLuaLib.so`, `libmysqlclient.so`): muốn so với gốc phải tìm bản gốc khác.
- **Mã nguồn (`tlbb_src\tlbb_src`):** CMake, C++17. Cây thật nằm ở thư mục **chữ thường** `src/gs`, `src/world`, `src/login`, `src/sharememory`, `src/common`, `src/billing`; các thư mục chữ hoa `src/Login`, `World`, `Server`, `Common`, `ShareMemory`, `Lua`, `Obj`, `Systems`, `Serverhook` là **bản nháp cũ** (build khi bật `TLBB_BUILD_LEGACY`, mặc định tắt). `docs/PROGRESS.md` mô tả bản nháp đó; trạng thái thật ở `docs/PROJECT_STATUS.md` (15/10/2026).
- **Mức hoàn thành (theo `PROJECT_STATUS.md`):** M0–M9 xong; M10a xong (ma trận 39.011 hàm GameServer gốc + 1.332 hàm Serverhook = 100% đã làm/không cần; LuaFn 1.625/1.647; 659 lớp gói tin); M10b còn 4 gói chờ gộp + thử tải trên VPS + 1 giờ chơi thật. **Nhiều mục chưa thử bằng client thật** (đội, bang, kết hôn, sư đồ…; chỉ đánh thử phái 15).
- **Điểm hay để học/port:** bảng `[GsFix]` các lỗi của server gốc đã sửa; cách rà 306 chỗ `Serverhook.so` sửa byte GS gốc (25 chỗ chỉnh cho giống server thật); bộ kiểm golden/census chống nhân bản đồ/tiền; Robot GUI; hệ Tu Tiên Cảnh Giới.
- **Bảo mật:** `tlbb15p2910\tlbbsrc\config.yaml` và `CLIENT\DLQ_Config.ini` còn mật khẩu DB thật + IP VPS; không đưa lên chỗ công khai.
- **Chưa kiểm:** chưa build lại mã nguồn, chưa chạy server, chưa vào game bằng `CLIENT`; chưa so thứ tự 3 REV (`36ab5d2` nguồn, `6df3b38` gói, `66249b8` update) ngoài ngày file; chưa đo % Việt hóa ảnh; chưa đo chỉ số Trùng Lâu từng dòng.
