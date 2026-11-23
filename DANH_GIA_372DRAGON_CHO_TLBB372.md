# Đánh giá: dùng 372dragon để phát triển tlbb372 (3.72 一键端)

Kiểm ngày 23/11/2026. So sánh:

- **372dragon** — `E:\games\372dragon`
- **tlbb372** — `E:\games\tlbb_draft\tlbb372\3.72一键端`, STT 35 trong `DANH_SACH_SERVER_TLBB.md`

Trọng tâm là phần server.

## 1. Kết luận

**Không nên lấy 372dragon làm nền server cho tlbb372.** Hãy giữ server C++ của tlbb372 làm nền. Chỉ nên lấy từ 372dragon **công cụ và quy trình** (mục 4).

Lý do chính:

1. **Khác giao thức.**
   - Client tlbb372 là `Game.exe` bản build của ChangYou 3.72.0683, dùng giao thức "9509". Server C++ đã nói chuyện được với client này.
   - Server 372dragon được viết cho client x64 riêng của nó (dựng lại từ mã 0.85, ID gói kiểu GL) và hồ sơ TTL 5720.
   - Cùng tên gói nhưng ID khác nhau. Ví dụ `GCDetailAttrib` là 1772 ở 372dragon nhưng 0x2AF (687) ở 9509.
   - Muốn dùng 372dragon thì phải viết lại codec cho khoảng 500 gói, giống việc đang làm cho TTL nhưng làm thêm một lần nữa.
2. **tlbb372 đã có những hệ thống 372dragon không có.**
   - Server C++ có 50 thư mục hệ thống: Tinh Trận (`XingZhen`), Con (`Infant`), Chân Nguyên (`Pneuma`), Võ Ý (`Martial`), Tinh Thông, Tuyệt Học, Võ Hồn, Long Văn, Hiệp Ấn, Thần Đỉnh, Thần Khí, Ám Khí, Nội Đan, Huyễn Linh, Thánh Linh, Danh Vật, Robot…
   - Có 211 gói S→C viết riêng cho 9509.
   - Server Lua của 372dragon không có `XingZhen`, `Infant` hay `Pneuma`. Các hệ thống này hiện chỉ có ở bản TTL (Skynet-bot, nhánh con của 372dragon) và đang được viết lại theo chính server 3.72.
3. **Có mã nguồn thì sửa thẳng rẻ hơn.** tlbb372 có mã nguồn C++ đầy đủ (khoảng 422.000 dòng, CMake, có bản build ASan). Sửa và build lại `GameServer` nhanh hơn nhiều so với chuyển cả server sang Skynet/Lua.
4. **372dragon đang dừng.** File `PAUSED-READ-FIRST.txt` ghi đã tạm dừng từ 04/10/2026 để chuyển sang "GL Source". Trên máy này không có thư mục `C:\TLBB\085` nói trong bàn giao. Snapshot 15/10 chưa nghiệm thu build và cài đặt trên máy mới (`Docs/guide/status.md`).

## 2. So sánh

| Tiêu chí | tlbb372 (3.72 一键端) | 372dragon | Phù hợp? |
|---|---|---|---|
| Client | ChangYou 3.72.0683, chỉ có bản build (x86 + x64), giao thức 9509 | Mã nguồn client x64 tự build (Ogre/D3D9/CEGUI, nền 0.85), dữ liệu CY tải riêng 12,4 GB | ✗ Hai client khác nhau, không dùng chung được |
| Server | C++ (`Billing/Login/World/ShareMemory/GameServer` + `Common`), ELF 64-bit, CentOS Stream 9 | Skynet + Lua (1.574 file Lua trong `Server/GameServer`), chạy trên Linux/WSL2 | ✗ Khác hẳn kiến trúc |
| Giao thức | 9509: `SendClassicFrame(id, body)`, LoginServer có 2 chế độ (classic "TLBB01" và legacy) | ID kiểu GL, 497 gói trong `Registry/protocol`; có lớp đổi ID cho TTL 5720 | ✗ Phải viết lại codec |
| CSDL | MySQL `tlbbdb` (`t_char`…) | MongoDB (+ Mosquitto MQTT) | ✗ Phải chuyển dữ liệu nhân vật |
| Script | Lua server kiểu Sohu (`Public/Data/Script`, GBK, 6.786 file) | Lua theo kiểu Skynet (`Game_2/Script`) | ~ Lấy luật thì được, chép thẳng thì không |
| Bảng số liệu | `Public/Config` + `Server/Config` (bảng riêng 9509) | `configs` (bố cục HJ/GL) | ~ Cột khác nhau, phải đối chiếu |
| Hệ thống 3.7x | Đủ (mục 1.2) | Thiếu phần lớn | tlbb372 hơn |
| Bot | Robot C++ trong server (F276, không cần client; xem `robot\HUONG_DAN_ROBOT.md`) | Bot Lua (`services/robot`), Skynet-bot có bot AI | ~ Ý tưởng tham khảo được |
| GM | Web Flask `:18088/gm` + file lệnh `GMCmd/gm_cmd.txt` (xem `web\HUONG_DAN_TRANG_GM.md`) | `gm_tool`, `hs_admin`, web | ~ Ngang nhau |
| Vận hành | 1 VM VMware, systemd `tlbb.target`, script `一键启动/停止` | WSL2/VM, `start_all.sh`, deploy thủ công | tlbb372 đóng gói gọn hơn |
| Mức sẵn sàng | Đang chạy được trên VM `192.168.200.128` cục bộ | Snapshot chưa nghiệm thu, đang dừng | tlbb372 hơn |

## 3. Nếu vẫn muốn chạy client 3.72 trên server 372dragon

Có hai cách:

| Cách | Việc phải làm | Ước lượng |
|---|---|---|
| A. Viết hồ sơ 9509 cho server Skynet, như đã làm với TTL | Bảng ID gói 9509; viết lại `bos`/`bis` cho từng gói đã có; đăng nhập classic; rồi viết từng hệ thống 3.7x bằng Lua (theo mã C++ 3.72) | Nhiều tuần cho mức vào game và đi lại. Các hệ thống thì làm như roadmap TTL mục 10, mỗi hệ thống vài ngày |
| B. Proxy đổi ID (`relay.py` / `remap_ids.py` trong `TanThienLong\ttl-server\tools\re`) | Chỉ đủ khi bố cục gói giống nhau; 9509 khác bố cục nhiều gói (vd. `GCDetailAttrib` 35 byte cờ, `GCXingZhen`) | Không đủ, chỉ dùng để dò |

Cả hai cách đều phải làm lại phần mà server C++ 3.72 **đã có sẵn**. Chỉ đáng làm nếu mục tiêu là **một server Lua chung cho nhiều client** (TTL 5720 và 3.72). Hướng đó đang làm ở TTL (Skynet-bot). Khi đó server C++ 3.72 đóng vai **tài liệu đặc tả** (đã chép vào `TanThienLong\ttl-server\tools\reference\cy372_server`), không phải nền chạy.

## 4. Lấy gì từ 372dragon cho tlbb372

| Lấy | Dùng vào việc gì |
|---|---|
| `Tools\re` (bản TTL ở `TanThienLong\ttl-server\tools\re`: `ttl_packets.py`, `ttl_disasm.py`, `relay.py`, `sniff.py`) | Quét gói trong `Game.exe` 3.72 (x64 thì cần sửa cho PE64), bắt và giải gói giữa client và server C++ khi sửa lỗi |
| `Registry/protocol` (`packets.json`, `fields_flat.tsv`) | Đối chiếu bố cục theo tên gói khi thêm gói mới vào server C++ |
| `Docs/05-QUY-TRINH-TAI-SAN_vi.md` + công cụ AXP/DBC | Giải và đóng gói dữ liệu client CY (S4 = 3.71.9509/9609, cùng họ với 3.72), phục vụ Việt hoá và sửa bảng |
| Cách tổ chức Skynet-bot (`deploy.py`, `bottest.py`, test độ dài gói) | Áp cho server C++: deploy có sao lưu, test độ dài `SendClassicFrame` |
| Kinh nghiệm bot AI | Mở rộng Robot C++ (F276): nhiệm vụ, tổ đội, phụ bản |

**Không lấy:** codec gói, dịch vụ Lua và lược đồ MongoDB. Những thứ này không chạy được với client 9509.

## 5. Các bản có server C++

Đã quét toàn bộ `E:\games` tìm `Obj_Human.cpp` (file lõi của mọi server C++ họ TLBB). Đã liệt kê cả các file `tlbb.tar.gz` / `tlbbsrc*.tar.gz`: không file nào có `.cpp`.

### 5.1 Có mã nguồn C++ server thật

| STT | Bản | Mã nguồn | Ghi chú |
|---|---|---|---|
| **35** | 3.72 一键端 (ChangYou 3.72.0683, client 9509) | `E:\games\tlbb_draft\tlbb372\3.72一键端\home\Server` + `home\Common` (giải nén từ `home.tgz`) | Bản **duy nhất** có mã nguồn đầy đủ: 5 dự án `BillingServer/GameServer/LoginServer/ShareMemory/WorldServer`, khoảng 422.000 dòng `.cpp/.h`, `CMakeLists.txt`, bản `build-asan`, còn `.svn`/`.vcproj`. Bản chép để tra cứu: `TanThienLong\ttl-server\tools\reference\cy372_server\src` (2.519 file, đã bỏ thư mục build). Web GM: `3.72一键端\web`. Robot: `3.72一键端\robot` |

### 5.2 Server "build từ mã nguồn" nhưng trên máy chỉ có bản build

`DANH_SACH_SERVER_TLBB.md` ghi các bản này "build (lại) từ mã nguồn" vì còn tên hàm. Tuy vậy, trên máy **không có** file `.cpp`.

| STT | Bản | Có gì trên máy |
|---|---|---|
| 16 | Hoài Cựu Gốc (0.05.3334) | ELF 64-bit 7,9 MB còn tên hàm + `libFoxScriptEngine.so`; `手工端\tlbb.tar.gz` chỉ chứa bản build và dữ liệu |
| 17 | Hoài Cựu 2010 (0.05.3334) | ELF 64-bit 7,9 MB còn tên hàm + hook `PiPi.so`; `tlbb-docker\tlbb.tar.gz` không có `.cpp` |
| 19, 29 | ChangYou 3.72 / Origin (`tlbbsrc1510`) | ELF 64-bit 15,6 MB còn tên hàm. Thư mục `tlbbsrc1510\tlbbsrc` (tên dễ gây hiểu lầm) chỉ chứa `Server`, `Public`, `SqlScript`, `billing`, các tar cập nhật: **không có mã C++** |
| 20 | tlbb129 (ChangYou 3.72) | ELF 64-bit 462 MB, đã strip; `tlbb.tar.gz` không có `.cpp` |
| 22–25 | Hoài Cựu v2.7 / 10P (0.07.7507) | ELF 64-bit; logic nằm trong `libNewServer.so`/`libNewWorld.so`/`libNewLogin.so`. `3. Source\tlbb.tar.gz` ghi là "mã nguồn gốc" nhưng chỉ chứa bản build |

### 5.3 Không phải C++ nhưng có mã nguồn server

| Bản | Mã nguồn |
|---|---|
| 372dragon | Skynet (lõi C) + Lua: `E:\games\372dragon\Server\GameServer` (106 file `.c` + 47 file `.cpp`, 1.574 file Lua) |
| STT 28 Skynet-bot / TTL | Nhánh con của 372dragon: `E:\games\TLBB\Skynet-bot`, `E:\games\TLBB\TanThienLong\ttl-server\tlbb` |

Tham khảo phía client: `TanThienLong\ttl-server\tools\reference\cy371_9667` là bản dịch ngược **client** ChangYou 3.71.9667 (mã giả Ghidra), không phải server.

## 6. Chưa kiểm

- Chưa build lại server C++ 3.72 từ mã nguồn trên máy sạch. Bản `GameServer` đang chạy trên VM là bản build ngày 16/11/2026.
- Chưa giải nén hết các tar lớn ngoài danh sách trên. Mới quét `Obj_Human.cpp` trong `E:\games` và liệt kê 4 tar có tên `tlbb`/`tlbbsrc`.
- Chưa đếm chính xác số gói 9509 trùng bố cục với gói của 372dragon. Kết luận ở mục 3 dựa trên các gói đã so (`GCDetailAttrib`, `GCXingZhen`).
