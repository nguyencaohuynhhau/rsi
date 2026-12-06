# tlbb_lee_c++: nguồn tham chiếu cho dev

Lập 06/12/2026 theo khung `E:\games\tlbb_draft\tlbb372\3.72\docs\THAM_CHIEU_DEV.md`. Mục đích: khi sửa **bản này** hoặc khi dùng bản này làm **tài liệu tra logic gốc** cho các bản khác (tlbb372, TLBB hoixua, TTL, Skynet…), biết tra ở đâu.

> ⚠️ **NGUỒN RẤT QUÝ.** Mỗi hàm C++ ở đây có chú thích `// @0x<địa chỉ> Tên` trỏ về hàm của GameServer gốc HJ 15p, kèm test so byte với server thật. Đây là bản "giải mã sạch" hiếm hoi của một server TLBB. Đọc kỹ, đối chiếu chứ đừng chép mù: mọi số liệu đều của **HJ 15p (Hoài Cựu)**, khác 3.72 ChangYou ở nhiều chỗ.

## 1. Bản này là gì (tóm tắt)

- Server **Hoài Cựu 15 phái** (HJ 15p, client 32-bit) của tác giả `lepkl`, viết lại hoàn toàn bằng C++17 từ 09/2026 đến 10/2026 theo kiểu "strangler": thay từng tiến trình gốc (Login → World → billing → ShareMemory → GameServer) mà game vẫn chơi được suốt quá trình.
- Gốc để so: stack gốc HJ 15p (`Server` + `Serverhook.so` ELF64 không strip, `World`, `Login`, `ShareMemory`, billing_go md5 `604c27ec…`) chạy trên VPS và WSL của tác giả. **Binary gốc không có trong thư mục này.**
- Kết quả theo `docs/PROJECT_STATUS.md` (15/10) và mục 7d (20/10): ma trận 39.011 hàm GameServer gốc + 1.332 hàm Serverhook = 100% đã làm hoặc có lý do không cần; LuaFn 1.625/1.647; script chạy được 5.252/5.252; World 96/96 kịch bản 0 khác byte.
- Ở `TLBB hoixua\docs\DANH_SACH_SERVER_TLBB.md` bản này là **`STT 37`**. Đừng nhầm với `STT 19` (`E:\games\tlbb_lee`, server 3.72 `tlbbsrc1510` dạng binary, cùng tác giả).

## 2. Bảng nguồn tham chiếu

| Nguồn | Đường dẫn | Có gì | Dùng khi |
|---|---|---|---|
| Mã GS | `tlbb_src\tlbb_src\src\gs`, `include\gs` | 502 file, 195.562 dòng; chú thích `@0x…`, `[GsFix]`, `[Owner]` | Tra hành vi gốc của một gói / LuaFn / công thức |
| Mã World / Login / ShareMemory | `src\world~case2`, `src\login~case2`, `src\sharememory`, `src\common` | Giao thức GS↔World, FULLUSERDATA 191.520 B, 12 SMU | Tra giao thức liên server, lưu nhân vật |
| Ma trận phủ hàm | `docs\coverage\functions.tsv` (2,3 MB), `luafn.tsv`, `packets.tsv`, `scripts.tsv`, `features.tsv`, `data.tsv` | Mỗi hàm gốc → trạng thái + `file:dòng` | Tìm nhanh "hàm gốc X nằm ở file nào" |
| Kế hoạch & trạng thái | `docs\PROJECT_STATUS.md`, `GS_PLAN.md`, `WORLD_PLAN.md`, `ROADMAP.md`, `PLAN.md` | Mốc M0–M10, quyết định chủ, lỗi gốc | Hiểu vì sao code như vậy |
| Đặc tả | `docs\LOGIN_PROTOCOL_SPEC.md`, `LOGIN_M5.md`, `LOGIN_CHARSEL_LOOK.md`, `PROTOCOL.md`, `docs\billing\BILLING_SPEC.md`, `docs\sharememory\SHAREMEMORY_SPEC.md` (45 KB) | Định dạng gói, CRC, Magic, layout SMU | Viết client giả, sửa Login/billing |
| Lua | `docs\GS_LUA.md`, `third_party\lua-4.0.1\README.tlbb.md` | Lua 4.0.1 + 7 hàm mở rộng của `libLuaLib.so` | Script lỗi, khác biệt Lua 4 vs 5 |
| Vận hành | `docs\LIVE_SWITCH.md`, `CONFIG.md`, `HARNESS_SAFETY.md`, `tools\vps_ops\README_VI.md`, `tools\vps_release\HUONG_DAN_template.md`, `tools\soak\README_VI.md` (81 KB) | Chuyển gốc↔mới, sao lưu, soak, bot | Chạy thật |
| Nghiệm thu | `docs\M10_NGHIEM_THU.md` | Danh sách thử bằng client thật theo tính năng | Biết tính năng nào chưa ai thử |
| Test | `tests\gs` (golden, fuzz, census), `tests\golden` (frame gốc `.jsonl`, `LWAskCharLogin` 191.608 B), `tests\gs\golden_baseline.md` | Byte thật của server gốc | Kiểm một thay đổi có lệch gốc không |
| Dữ liệu | `tlbb15p2910\tlbbsrc\Public` (208 bảng, 5.257 Lua VISCII), `data\fud_layout.json`, `data\opcode_map.csv` | Bảng chạy thật, layout FUD, bảng opcode | Đối chiếu ID, opcode |
| Client | `tlbb_src\tlbb_src\client\*`, `CLIENT\Data\Config_VN_README.md` | Công cụ vá client (phụ kiện, Cảnh Giới, tủ đồ, con cái, thú bay) | Làm tính năng cần cả hai phía |
| RE | `ida_re_guide.md`, `tools\gs_coverage.py`, `tools\gen_packets.py`, `tools\gs_layouts_manual.py` | Cách tác giả dịch ngược và sinh codec | Áp cùng phương pháp cho server khác |

**Thiếu trong gói:** thư mục `analysis\` (báo cáo từng gói `analysis/server/m6..m10/*.md`, decompile, `INVENTORY.md`, `PACKAGES.md`, `serverhook_patch_audit.md`) và `out\` (pcap, log verify) **không có trong `tlbb_src.tar.gz`**, dù tài liệu trỏ tới rất nhiều. Theo tài liệu, bản đầy đủ + bundle git nằm ở máy tác giả `E:\HJ_sourcecode\15p source` và WSL `/home/lepkl/tlbb_src`. Không có `.git` trong gói (chỉ file `REV`).

## 3. Cách đọc mã GS

- Bắt đầu từ `src/gs/main.cpp` → `core/` (vòng lặp `Gs`, `GsConfig`, `Daemon`) → `net/` (`ClientListener`, `GamePlayer`, `WorldLink`) → `scene/` (Scene sở hữu người chơi/obj, hàng đợi `Scene::post()`).
- Một gói tin client: codec sinh ở `include/gs/packets/gen/` (`PacketTable.inc`: id → max, decode, handler|stub) → handler trong `src/gs/packets` hoặc phân hệ tương ứng.
- Một `LuaFn*`: `src/gs/lua` (46k dòng) — tên giữ đúng như gốc, nên grep tên hàm Lua là ra.
- Tìm hàm gốc theo địa chỉ: `grep -rn "@0x7516" src/gs`; theo tên: `docs/coverage/functions.tsv`.
- Chỗ khác gốc có chủ ý: grep `[GsFix]` (lỗi gốc đã sửa) và `[Owner` (quyết định của chủ dự án).

## 4. Từng mảng: tra ở đâu

| Mảng | Mã | Ghi chú |
|---|---|---|
| Đăng nhập, danh sách nhân vật, tạo/xoá | `src/login~case2` (`CharService`, `CharDb`, `fud/FudBuilder`) | Blob `CLAskLogin` XOR (không phải password[33]); `ReLoginGuard` 20 s |
| Lưu nhân vật | `src/sharememory`, `src/gs/smu` | FUD 18 khối, CRC + Magic; GS không gọi MySQL |
| Chiến đấu, kỹ năng, buff | `src/gs/combat` (35k) | 42 loại logic kỹ năng, `StdImpact` sinh bằng `tools/gs_gen_stdimpact.py`; thiên phú phái, tàng hình, ShenQi |
| Chỉ số trang bị HJ | `src/gs/player`, `src/gs/item` (P5) | Bảo Kiếm, Vũ Y, Chân Nguyên, InFan, Mật Tích, Tinh Bàn, Trận Pháp, Long Văn, Điêu Văn, XiuLian; 10/10 khung × 53 trường giống gốc |
| Thú cưng | `src/gs/pet` (15k) | Nhập hồn, phối giống (GS↔World), hợp thể, kho thú, A* 16 nút |
| Xã hội | `src/gs/social` (13k) | Đội, đi theo, bạn bè, bang/liên minh (500.000 / 1.000.000), hôn nhân, sư đồ, kết bái, thư |
| Thương mại | `src/gs/item`, `auction` | Cửa hàng NPC/KNB, sạp, giao dịch, cửa hàng người chơi (SMU 4001), ký gửi (6001), đấu giá (scene 181, SMU 11001) |
| Phó bản, hoạt động, thành thị | `src/gs/scene`, `player` (M9) | Reset ngày/tuần, bang chiến, nhà ngục (151), Phượng Hoàng Cổ Thành (443) |
| Kỹ năng sống | P4 (65 hàm) | Nấu, bào chế, rèn, may, đào, khảm |
| GM, bảo mật | `include/gs/player/GmGate.h`, `GmCommand.cpp` | `GmAccounts.txt`, `GMAudit`, allow-list script client 603 cặp |
| Kiểm toán | `src/gs/audit` | `journal/*.tsv`, `tools/journal_query.py` |
| Ngoại trang, phụ kiện, thú bay | `src/gs/ornaments`, `flymount` | Mở rộng của tác giả (SMU 13001) |
| Tu Tiên Cảnh Giới | nhánh `gs/realm` (gộp main 13/10), `tools/realm_*`, `client/realm` | 11 cảnh giới, vật phẩm 38003801–38003803 |

## 5. Bài học rút ra cho các bản khác

1. **Lỗi gốc nhân đồ khi nhặt** (Serverhook nhân lần nữa mỗi lần nhặt), **`RandGen::GetRand` có dấu** (âm ~50% lần: đồ ám, câu đố, mở ô túi), **ký gửi mất hàng khi khởi động lại**, **ngân phiếu KNB làm sập GS** (Serverhook so sánh lệch 10 byte), **rút tiền khi túi đầy mất phần dư**: các bản cùng dòng gốc (HJ, LL2.7) rất có thể dính cùng lỗi.
2. **Tên ≥ 30 byte làm client 15p văng**: tên Việt hoá dài hơn tên Hán, kiểm mọi bản Việt hoá.
3. **5 cột NOT NULL thiếu mặc định** làm lập bang / cửa hàng thất bại dưới `STRICT_TRANS_TABLES`.
4. **Script dịch máy hỏng cú pháp** (dấu `"` trong câu dịch): 53 script; luôn quét cú pháp toàn bộ Lua sau Việt hoá.
5. Script gói trừ tiền **trước** khi hỏi túi (888393, 990020): mẫu lỗi phổ biến trong script cửa hàng.
6. Phương pháp: golden từ server thật → codec sinh tự động → so byte → census bất biến (tiền/đồ bảo toàn) → fuzz → ASan/UBSan → soak. Áp được cho tlbb372 (đã có mã C++) và TTL.

## 6. Không giúp được

- Logic riêng của **3.72 ChangYou** (Tông Môn, Tinh Trận, Võ Học, Luận Võ…): HJ 15p không có.
- Client 64-bit (`Bin64`): bản này chỉ có client 32-bit; kế hoạch HJ 64-bit của tác giả ở `E:\HJ_sourcecode\PLAN_BIN64_HJ15p` (không có ở đây).
- Báo cáo decompile chi tiết (`analysis/`): thiếu, xem mục 2.
