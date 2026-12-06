# So sánh mã nguồn C++: tlbb_lee_c++ (HJ 15p) và tlbb372 (3.72 一键端)

Lập 06/12/2026. So hai bộ mã server C++ duy nhất đang có trong máy:

- **tlbb_lee_c++** (`STT 37`): `E:\games\tlbb_lee_c++\tlbb_src\tlbb_src` (ảnh chụp REV `36ab5d2`, 31/10/2026).
- **tlbb372** (`STT 35`): `E:\games\tlbb_draft\tlbb372\3.72\GameServer\home\{Server,Common}` (repo git đang phát triển, đo 06/12/2026).

Số dòng đếm `*.cpp/*.h` (thêm `*.inl/*.c` cho 3.72), **không** tính thư mục `build*`. Chưa build lại bản nào trong lúc so; trạng thái tính năng của tlbb_lee_c++ lấy theo tài liệu tác giả. Tài liệu khác của thư mục này: `KIEN_TRUC_HE_THONG.md`, `THAM_CHIEU_DEV.md`.

> ⚠️ **Cả hai đều là nguồn rất quý nhưng quý theo hai kiểu khác nhau:** 3.72 là **mã gốc của hãng** (ChangYou) được port sang Linux; tlbb_lee_c++ là **mã viết lại từ dịch ngược**, có bằng chứng so byte với server thật. Đừng chép code qua lại mà không đối chiếu: hai bản khác dòng game (Kinh điển 3.72 vs Hoài Cựu 15p), khác layout dữ liệu, khác phiên bản Lua.

## 1. Bảng tổng quan

| Hạng mục | tlbb_lee_c++ (HJ 15p) | tlbb372 (3.72 一键端) |
|---|---|---|
| Nguồn gốc mã | **Viết mới** C++17 từ dịch ngược binary gốc (IDA/decompile + bắt gói), 09–10/2026 | **Mã gốc ChangYou** (dấu vết `.svn`, `.vcproj`, `GameServer.sln`, MSVC), port sang Linux 64-bit bằng CMake 08–11/2026 |
| Dòng game | Hoài Cựu 15 phái, client 32-bit (Game.exe 2022-12-29) | Kinh điển 3.72.0683, client x86 + x64 (build 2026-11-09) |
| Tổng dòng mã | ~250.000 (`gs` 195.562 + `world` 13.386 + `login` 4.624 + `sharememory` 5.406 + `billing` 5.921 + `common` 982; + bản nháp cũ ~14.000) | ~482.000 (`GameServer` 333.742 / 1.213 file + `Common` 108.968 / 1.105 file + `WorldServer` 17.495 + `LoginServer` 14.715 + `BillingServer` 4.488 + `ShareMemory` 2.497) |
| Tiến trình | `Server`, `World`, `Login`, `ShareMemory` (C++) + `billing` **Go** | `GameServer`, `WorldServer`, `LoginServer`, `ShareMemory`, `BillingServer` (cả 5 C++) |
| Chuẩn C++ / build | C++17, một `CMakeLists.txt` gốc, build **tĩnh**; tuỳ chọn `TLBB_SAN` (ASan/UBSan), `TLBB_BUILD_LEGACY` | C++ cũ kiểu MSVC 2003–2008 (`stdafx.h`, `Server.vcproj`), `CMakeLists.txt` riêng mỗi server (GameServer 80 KB liệt kê từng file); có `build-asan` |
| Mô hình luồng GS | **Một luồng** (`EventLoop` epoll), mọi trạng thái "của scene", tách được về sau | **Đa luồng** như gốc: `ServerThread`, `ClientManager`, N `SceneThread`, `DaemonThread`, `RecoverThread`, `ThreadManager` |
| Lua | **Lua 4.0.1 PUC-Rio nhúng** (`third_party/lua-4.0.1`) + 7 hàm mở rộng chép thân từ `libLuaLib.so` gốc | **Vẫn `dlopen` `libFoxScriptEngine.so` binary gốc** (`Server/Script/FoxLuaStub.cpp`), header `Common/ServerBase/LuaLib.h`, `lua_compat.h` |
| Số `LuaFn*` (tên khác nhau trong mã) | 1.661 (tài liệu: 1.625/1.647 đã làm) | 1.215 |
| Gói tin | 659 lớp; codec **sinh tự động** từ JSON (`tools/gen_packets.py`) → `include/gs/packets/gen`; id < 1258 | 931 file trong `Common/Packets` viết tay (mỗi gói `.h/.cpp` + handler) |
| Serverhook | Không cần: 306 điểm vá của `Serverhook.so` đã rà và gộp vào mã | Không có Serverhook (mã gốc đã có logic) |
| Truy cập DB | GS **không** gọi DB; ShareMemory qua lớp `Odbc.cpp` tự viết; Login dùng `MysqlDb` (libmysqlclient) | ODBC (`Common/DBSystem/DataBase/ODBCInterface.cpp`) như gốc; MySQL 8 + MongoDB + Mosquitto |
| DB game | `tlbbdbHJ` 54 bảng | `tlbbdb` 49 bảng + `web` 6 bảng |
| Số phái (dữ liệu) | 15 (0–8, 10–15) | 16 (0–8, 10–16; `MAX_MENPAI_NUM 9` trong `GameDefine.h` là hằng cũ, dữ liệu mở rộng) |
| Dữ liệu | 208 bảng + 5.257 Lua, **VISCII đã Việt hoá ~99%** | 213 bảng + 6.781 Lua, **chữ Hán** (đang Việt hoá) |
| Bot | Ngoài server: `gs_bots.py` (client giả qua mạng) + `BotManager` C# | **Trong server**: `Robot/RobotManager.cpp` (F276, nhân vật `t_char` vào cảnh không qua socket) |
| Web GM | Không có web; lệnh GM chat + GM tool Lua; `GmAccounts.txt`, `GMAudit` | Web GM Python `:18088` (`tlbb-local-gm`, `tlbb-gm-broker`), `GMCmd/gm_cmd.txt` |
| Kiểm thử | **626 file test**: golden so byte với server thật, census bất biến tiền/đồ, sandbox 2 World, fuzz 14,9 triệu đầu vào, ASan/UBSan 295 test, soak 500 client | Không có bộ test tự động; kiểm bằng vào game (`AutoLogin.cmd`) + ảnh chụp + log chẩn đoán `[DIAG]` |
| Độ phủ so với gốc | Ma trận `docs/coverage/functions.tsv`: 39.011 hàm gốc → 100% làm/không cần, mỗi hàm trích `file:dòng` | Không cần ma trận (chính là mã gốc); chỗ hãng để trống phải tự viết (vd Luận Võ `CGAskPvpRankInfo` 0x027B chưa có) |
| Vận hành | `start.sh`/`stop.sh`, `update.sh` (dump DB + rollback), `vps_ops` (systemd, dump hằng ngày, logrotate) | `tools/deploy.py` (so md5, sao lưu `/root/deploy-bak`, build trong VM, restart), systemd `tlbb.target`, `tools/backup.py` |
| Quy trình tài liệu | `PROJECT_STATUS.md`, báo cáo từng gói, phiếu nghiệm thu | `docs/CHANGELOG.md` sau mỗi sửa ("Agent đọc lại dễ hiểu sai"), `DIEM_CAN_CAI_THIEN.md` |

## 2. Cấu trúc GameServer, theo mảng

| Mảng | tlbb_lee_c++ `src/gs/…` (dòng) | tlbb372 `Server/GameServer/Server/…` |
|---|---|---|
| Vòng lặp, mạng | `core` 2.568, `net` 506 | `Main` (5 lớp thread), `Packets` |
| Cảnh, obj | `scene` 4.872, `obj` 14.010 | `Scene`, `Obj`, `AI`, `Teleport` |
| Nhân vật | `player` 28.375 | `Player`, `XinFa`, `MenPai`, `MenPaiSkill`, `XiuLian`, `Title`, `Martial` |
| Chiến đấu | `combat` 35.527 | `Skills`, `Combo`, `Common/Combat`, `BuffImpactMgr`, `DirectlyImpactMgr` |
| Vật phẩm | `item` 10.888 | `Item`, `Enhance`, `Diaowen`, `LongWen`, `SuperWeapon`, `UnderArmour`, `AnQi`, `CangPin` |
| Thú | `pet` 14.863 | `PetMaster`, `WuHun`, `HuanLing`, `ShengLing` |
| Xã hội | `social` 12.935 | `Team`, (bang/thư ở WorldServer) |
| Thương mại | `auction` 1.334 + `item` | `Charge`, `Other` |
| Lua | `lua` 46.275 (host + 1.6k LuaFn) | `Script` (FoxLuaStub + LuaFn rải theo module) |
| Lưu dữ liệu | `smu` 565 | `SMU`, `DB` |
| Kiểm toán | `audit` 1.464 (`journal/*.tsv`) | không có module riêng (log) |
| Riêng của bản | `ornaments` 504 (phụ kiện đầu/lưng, SMU 13001), `flymount` 510, Tu Tiên Cảnh Giới | `Classic` (38.687 dòng, phần "Kinh điển"), `XingZhen` (Tinh Trận), `Infant`, `Neidan`, `JueXue`, `JingTong`, `FiveElements`, `HXY`, `ShenDing`, `LingPai`, `Pneuma`, `ChengJiu`, `GmBonus`, `Robot` |

## 3. Bản nào mạnh ở đâu

**tlbb_lee_c++ hơn ở:**
1. **Bằng chứng đúng-gốc**: mọi hành vi có golden byte từ server thật; sửa gì cũng biết có lệch gốc không (3.72 không có công cụ này).
2. **An toàn dữ liệu**: census chống nhân bản tiền/đồ/thú, sổ begin/end cho giao dịch và phối thú (H7.3), nhật ký kiểm toán, lưu lại khi DB đứt (H7.1).
3. **Cứng hoá**: fuzz 298 lớp gói, ASan/UBSan, soak; đơn luồng nên không có lỗi tranh chấp luồng của gốc.
4. **Không phụ thuộc binary gốc** (Lua nhúng mã nguồn); 3.72 vẫn cần `libFoxScriptEngine.so` gốc.
5. **Đã Việt hoá** dữ liệu ~99%, có kinh nghiệm giới hạn tên ≤ 29 byte của client.

**tlbb372 hơn ở:**
1. **Mã của hãng, đầy đủ ý đồ thiết kế**: tên biến, chú thích, cấu trúc gốc; không phải đoán ý từ decompile.
2. **Nội dung lớn hơn nhiều** (~1,9 lần dòng mã): hệ thống Kinh điển 3.72 (Tông Môn, Tinh Trận, Võ Học, Nội Giáp, Chân Nguyên, Thần Đỉnh…), 16 phái, client x64.
3. **Robot trong GS** (rẻ tài nguyên hơn bot qua mạng), web GM.
4. **Đang được phát triển tích cực** ở máy này (deploy, changelog, Việt hoá).

## 4. Học được gì từ nhau

| Từ → sang | Việc nên làm |
|---|---|
| lee → 3.72 | Kiểm 3.72 có dính các **lỗi gốc** lee đã tìm: `RandGen::GetRand` trả số âm, nhân đôi đồ khi nhặt, ký gửi mất hàng khi khởi động lại, rút tiền khi túi đầy mất phần dư, script cửa hàng trừ tiền trước khi hỏi túi (mẫu 888393/990020). Grep `[GsFix]` trong `src/gs` để lấy danh sách. |
| lee → 3.72 | Mang cách làm **golden + census** sang 3.72 cho các đường có tiền/đồ (bày bán, giao dịch, ký gửi), thay cho chỉ thử bằng mắt. |
| lee → 3.72 | **Giới hạn độ dài tên** khi Việt hoá (client 15p văng ≥ 30 byte; kiểm client 3.72 có giới hạn tương tự trước khi dịch tên dài). |
| lee → 3.72 | **5 cột NOT NULL thiếu mặc định** dưới `STRICT_TRANS_TABLES` (đã gặp ở MariaDB): kiểm thủ tục lưu của 3.72 trên MySQL 8. |
| lee → 3.72 | Nhật ký kiểm toán `journal` (đồ/tiền/thú) để truy lỗi mất đồ như sự cố "đồ > 7 dòng" của 3.72. |
| 3.72 → lee | Dùng mã gốc 3.72 để **hiểu ý đồ** của những hàm lee port từ decompile (cùng tổ tiên Sohu/ChangYou: `Obj_Human`, `Scene`, `ShareMemory`, cấu trúc FUD, nhiều gói trùng tên). |
| 3.72 → lee | Robot trong server (`RobotManager`) thay bot qua mạng nếu cần nhiều bot. |

## 5. Chỗ dễ hiểu sai khi so

1. Hai bản **không cùng giao thức**: id gói, layout `_ITEM`, FULLUSERDATA, cột bảng khác nhau (15p 32-bit vs 3.72). Không chép handler qua lại.
2. "100% hàm" của lee = độ phủ ma trận, **chưa nghiệm thu bằng client thật**; 3.72 là mã gốc nhưng **có chỗ hãng chưa làm** (vd Luận Võ Hành Ký).
3. Số `LuaFn` 1.661 vs 1.215 là đếm tên xuất hiện trong mã, không phải số hàm đăng ký cho Lua.
4. Lua khác phiên bản: lee nhúng Lua 4.0.1 mã nguồn; 3.72 dùng `libFoxScriptEngine.so` gốc (Lua của bản gốc, chưa kiểm phiên bản cụ thể). Script server 3.72 là Lua 3.2 theo ghi chú dự án (cấm closure).
5. Số dòng 3.72 có lẫn file sao lưu `.before-*` và mã chết của hãng; số dòng lee có lẫn bản nháp cũ (thư mục chữ hoa).
6. Mã lee trên Windows đã đổi tên 4 thư mục `~case2` (xem `CHANGELOG.md`).

## 6. Chưa kiểm

- Build lại cả hai từ mã ở thời điểm so; so hiệu năng thật (RAM, CPU mỗi người chơi).
- Danh sách cụ thể các hàm/gói trùng tên giữa hai bản (cần script đối chiếu tên lớp `CG*/GC*/GW*/WG*`).
- Phiên bản Lua thật trong `libFoxScriptEngine.so` của 3.72.
- 3.72 có thật sự dính từng lỗi gốc nêu ở mục 4 hay không.
