# Kiến trúc hệ thống tlbb_lee_c++ (HJ 15p, server viết lại bằng C++17)

Lập 06/12/2026, cùng khung với `E:\games\tlbb_draft\tlbb372\3.72\docs\KIEN_TRUC_HE_THONG.md`. Số liệu đo trên các file đã giải nén ở `E:\games\tlbb_lee_c++` và trên tài liệu của tác giả trong `tlbb_src\tlbb_src\docs` (trạng thái tới 15–20/10/2026). **Chưa chạy server, chưa build lại**: chỗ nào chưa xác minh ghi "chưa kiểm". Cách dùng: `HUONG_DAN_SU_DUNG.md`; nguồn tham chiếu: `THAM_CHIEU_DEV.md`.

> ⚠️ **NGUỒN RẤT QUÝ.** Đây là bản duy nhất trong danh sách (`STT 37` của `TLBB hoixua\docs\DANH_SACH_SERVER_TLBB.md`) có **toàn bộ server viết lại bằng C++** từ dịch ngược, đối chiếu từng byte với server gốc. Đọc kỹ trước khi sửa; không xoá/ghi đè các file `.tar.gz` gốc; làm trên bản sao.

## 1. Tổng quan một trang

| Tầng | Là gì | Ở đâu | Sửa bằng gì |
|---|---|---|---|
| Client | HJ 15p (Hoài Cựu 15 phái) 32-bit: `Bin\Game.exe` x86, 5.849.120 B, build 2022-12-29 (SHA1 `0c81057…` theo `ROADMAP.md`); hook `Bin\VERSION.dll` (ngoại trang); 11.975 file, 16 GB | `CLIENT\` (giải nén từ `CLIENT.rar`) | Bảng trong `Data\Config` (840 file CP1258 đã Việt hoá) và `.axp`; công cụ vá client trong `tlbb_src\client\*`; **không có mã nguồn Game.exe** |
| Game server | 4 tiến trình C++17 **tự viết** (không còn binary gốc): `Server` 16,4 MB, `Login` 18,2 MB, `ShareMemory` 17,4 MB, `World` 4,5 MB (ELF 64-bit, build tĩnh) | Mã: `tlbb_src\tlbb_src\src\{gs,world,login,sharememory,common}`; bản chạy: `tlbb15p2910\tlbbsrc\Server\srcbin` | C++ (CMake), Lua 4.0 (5.257 script), 208 bảng `Public\Config`, 92 tệp `Server\Config` |
| Billing | `billing` Go (bản billing_go upstream, md5 `604c27ecdf234870214db7ac0834720a`), cổng 12680, DB tài khoản `webhj` | `tlbb15p2910\tlbbsrc\billing` + `config.yaml`; mã Go có ở `tlbb_src\tlbb_src\billinggo` | Go / `config.yaml` (`bill_type: 1` = Hoài Cựu, `auto_reg: yes`) |
| DB | MariaDB/MySQL, DB game `tlbbdbHJ` (54 bảng), DB tài khoản `webhj` | VPS / WSL `127.0.0.1:3306` | SQL; GS **không** nói chuyện với DB, chỉ ShareMemory lưu |
| Bot | Bot Python headless `tools/soak/gs_bots.py` + chương trình Windows `BotManager` (C#, `tools/bots_gui`) | `tlbb_src\tlbb_src\tools\soak`, `tools\bots_gui` | Python / C# |
| Vận hành | `start.sh` / `stop.sh` của thư mục game; bộ vận hành VPS `tools/vps_ops` (systemd, dump DB hằng ngày, logrotate, tường lửa 777); gói cập nhật `tools/vps_release` (`update.sh`) | `tlbb15p2910\tlbbsrc`, `tlbb_src\tlbb_src\tools` | bash + Python |
| Truy cập | Client đọc `CLIENT\Patch\loginserver.txt`: Login cổng **7384**; GS cổng **3001** | `Server/Config/ServerInfo.ini` (`[Server0]` GS, `[Server1]` Login) | Sửa ini + `loginserver.txt` |

Sơ đồ (theo `start.sh` và các ini trong gói):

```
Client Windows (x86)                         VPS Linux /home/tlbbsrc   (hoặc WSL của tác giả)
Bin\Game.exe ── 7384 ──────────────────────► Login (srcbin/Login, --any-addr)
  Patch\loginserver.txt                         │ 12680 ──► billing (Go) ──► MySQL webhj (tài khoản)
                                                │ 777
Game.exe ───────── 3001 ───────────────────► Server = GameServer tlbb_src ◄──── 777 ────► World (srcbin/World)
                                                │ Lua 4.0.1: Public/Data/Script (5.257)        │ WorldID 161
                                                │ bảng: Public/Config (208)                    │
                                                │ Serverhook.so: ĐÃ GỘP VÀO MÃ (không preload) ▼
                                                └──── SysV SHM (12 key 1001..12001 + 13001) ─► ShareMemory ──► MySQL tlbbdbHJ
```

## 2. Client

- Chỉ có `Bin\` x86 (không có `Bin64`). Các DLL: Ogre (`OgreMain.dll`, `RenderSystem_Direct3D9.dll`), CEGUI, `LuaPlus.dll`, `Plugin_WaiGua*.dll`, `VERSION.dll` (DLL do tác giả viết cho phụ kiện đầu/lưng, mã ở `tlbb_src\client\ornaments_dll`).
- `Data\` có thêm các gói ngoài bản gốc: `DataMoiVN.axp`, `DataMoiVN2.axp`, `ExteriorHJ64.axp`, `OrnamentsHJ64.axp` (bù 342 model/hiệu ứng từ HJ 64-bit), `TrungLauVNG.axp`, `RealmFX.axp` (hiệu ứng Cảnh Giới), `FairyFix.axp`; thư mục rời `Data\Interface` (6.894 file), `Data\Interface_VN` (6.435 file), `Data\Config` (919 file).
- `Data\Config_VN_README.md`: 840 bảng Việt hoá mã CP1258 (`System_CodePage=1258`), nạp trước `Config` qua `FairyResources.cfg`.
- `Patch\loginserver.txt`: dòng `TLBB,That Khe,1,161,...,<IP VPS>:7384,...`. `DLQ_Config.ini` là cấu hình của launcher Trung (`登录器`), còn IP/mật khẩu cũ: **không đưa lên chỗ công khai**.
- Tên quái/NPC/thú/nhân vật **dài từ 30 byte trở lên** làm client 15p văng (`Read Packet Size error!`): GS mới cắt còn 29 byte và ghi `ClientFix` vào log (xem `HUONG_DAN_template.md` của gói VPS).
- Kho: client 15p chỉ có 7 rương = **140 ô**; server hỗ trợ 160 (`[Server] BankMaxSlots`), muốn 160 phải vá client (`client_bank160`, không có trong thư mục này).

## 3. Game server

### 3.1 Bố cục `E:\games\tlbb_lee_c++`

| Thư mục / file | Nội dung |
|---|---|
| `tlbb_src\tlbb_src\` | **Mã nguồn** (REV `36ab5d2`, ảnh chụp 29–31/10/2026, đã thay mật khẩu bằng `CHANGE_ME`): `src`, `include` (327 file), `tests` (626 file), `tools` (185 file), `third_party\lua-4.0.1`, `billinggo`, `client`, `data`, `sql`, `docs` |
| `tlbb15p2910\tlbbsrc\` | **Server chuẩn để chạy** (= `/home/tlbbsrc` trên VPS): `Server\` (Config, ServerBD, Log, `srcbin\` 4 binary REV `6df3b38` 29/10), `Public\` (Config, Data, Scene), `billing`, `config.yaml`, `start.sh`, `stop.sh`, `install_game.sh`, `dbbak\` (6 bản dump 09–20/10), `run\` (log từng lần chạy) |
| `tlbbsrc_update\srcbin\` | Binary mới hơn (REV `66249b8`, 31/10) + `fud_layout.json` + `client15p_visuals.txt` |
| `CLIENT\` | Client 15p 32-bit đã Việt hoá + các bản vá |
| `tlbbdbHJ.sql` | Dump DB game (54 bảng, 1.167 lệnh INSERT) |
| `*.tar.gz`, `CLIENT.rar` | **Bản gốc, giữ nguyên** |
| `*\_EXTRACT_NOTES.txt` | Ghi chú giải nén 06/12 (đổi tên thư mục trùng hoa/thường, symlink) |

### 3.2 Cây mã nguồn `src\`

**Cây thật = thư mục chữ thường.** Thư mục chữ hoa (`Login`, `World`, `Server`, `Common`, `ShareMemory`, `Lua`, `Obj`, `Systems`, `Serverhook`, `Config`) là **bản nháp cũ** tháng 09 (chỉ build khi `-DTLBB_BUILD_LEGACY=ON`, mặc định tắt); `docs/PROGRESS.md`, `docs/ARCHITECTURE.md`, `tlbb_server_state_2026_09_21.md` mô tả bản nháp đó (cổng 3001/6577, "22 handler"), **đừng lấy làm số liệu hiện tại**.

| Thư mục | Dòng (cpp+h) | Vai trò |
|---|---:|---|
| `src/gs` | 195.562 (502 file) | GameServer `tlbb_gs` |
| `src/world~case2` (= `src/world`) | 13.386 | WorldServer `tlbb_world` |
| `src/login~case2` (= `src/login`) | 4.624 | LoginServer `tlbb_login` (+ `login_tool`) |
| `src/sharememory` | 5.406 | ShareMemory `tlbb_sharememory` |
| `src/common` | 982 | `EventLoop` (epoll), `TcpConn`, `GameFrame`, `BillFrame`, `IniFile`, `Json`, `Log`, `ShareMem` |
| `src/billing` | 5.921 | billing C++ (tuỳ chọn; bản chạy dùng billing Go) |

`src/gs` theo phân hệ: `lua` 46.275 · `combat` 35.527 · `player` 28.375 · `packets` 19.410 · `pet` 14.863 · `obj` 14.010 · `social` 12.935 · `item` 10.888 · `scene` 4.872 · `core` 2.568 · `audit` 1.464 · `auction` 1.334 · `config` 842 · `smu` 565 · `flymount` 510 · `net` 506 · `ornaments` 504.

> Giải nén trên Windows đã đổi `src/login`→`login~case2`, `src/world`→`world~case2`, `src/Common`→`Common~case2`, `src/ShareMemory`→`ShareMemory~case2` (NTFS không phân biệt hoa/thường). `CMakeLists.txt` trỏ `src/login`, `src/world`: **build phải giải nén lại trên Linux**.

### 3.3 Tiến trình, cổng, SHM

| Tiến trình | Cổng / key | Ghi chú |
|---|---|---|
| ShareMemory | 12 segment SysV: 1001 Human (lưu 30 s), 2001 Guild, 3001 Mail, 4001 PlayerShop (30 phút), 5001 GlobalData (5 phút), 6001 CommissionShop, 7001 ItemSerial, 8001 PetProcreate, 9001 City, 10001 GuildLeague, 11001 Auction (5 phút), 12001 TopList; + **13001 Ornament** (mở rộng của tlbb_src) | Tắt bằng `exit.cmd` (lưu hết rồi thoát); `saveall.cmd` = lưu ngay |
| World | 777 | Phải chặn từ Internet (OA-1); bản mới từ chối máy lạ (`REFUSED peer`) |
| Server (GS) | 3001 (client), 8880 (`IP1/Port1`) | Một luồng (`EventLoop`), tick ~100 ms/cảnh; `--load-scenes all` nạp mọi cảnh lúc khởi động (1–2 phút) |
| Login | 7384 | `--any-addr` nghe mọi giao diện |
| billing | 12680 | `config.yaml`, DB `webhj` |

Thứ tự bật (`start.sh`): `shm clear` → ShareMemory (chờ 10 s) → World (3 s) → Server (chờ dòng `ConnectWorldServer( ) Current ServerID ... OK`, tối đa 120 s) → billing → Login. Thứ tự tắt (`stop.sh`): Login → billing → Server → World → ShareMemory qua `exit.cmd` (chờ tối đa 180 s).

### 3.4 GameServer bên trong

- **Thay thế cả `Server` gốc lẫn `Serverhook.so`**: 306 chỗ Serverhook vá byte GS gốc đã được rà (`analysis/server/m8/serverhook_patch_audit.md`), hành vi đưa thẳng vào mã; script `Server/Server` ghi rõ `unset LD_PRELOAD`.
- **Đọc/ghi cùng dữ liệu với bản gốc**: cùng layout 12 SMU, cùng World/billing/DB, nên có thể chạy lẫn với tiến trình gốc (strangler) và chuyển qua lại (`docs/LIVE_SWITCH.md`).
- Gói tin: header 6 B (id u16 + u32 = idx<<24 | len); 659 lớp gói; codec sinh tự động (`tools/gen_packets.py`), `id < 1258`, kiểm `len <= max`. 360 handler gốc chỉ `return 2` được giữ là stub.
- Lua: PUC-Rio **Lua 4.0.1** nhúng (`third_party/lua-4.0.1`), cùng 7 hàm mở rộng của `libLuaLib.so` gốc; 1.625/1.647 `LuaFn*` đã làm, 22 là code chết. Lỗi Lua không bao giờ làm chết GS (`docs/GS_LUA.md` mục 4).
- Mỗi hàm port có chú thích `// @0x<địa chỉ> Tên` trỏ về hàm gốc; lỗi gốc đã sửa ghi `[GsFix]`, quyết định của chủ ghi `[Owner dd/mm]`.
- Nhật ký kiểm toán đồ/tiền/thú: `Server/Log/journal/YYYYMMDD.tsv` (đọc bằng `tools/journal_query.py`); mọi lệnh GM ghi `GMAudit:`; mỗi phút một dòng `[stats]` (p50/p99 vòng lặp, RSS, số người).
- Biến môi trường: `TLBB_GS_FAST_REPLY=1` (đặt trong `Server/Server`, trả lời ngay thay vì chờ vòng cảnh kế), `TLBB_GS_STALL_MODE=orig` (khoá bày bán như gốc).

### 3.5 Lua và dữ liệu

- `Public/Data/Script`: 5.257 file Lua (VISCII, ~99% tiếng Việt, 7 file còn Hán), `Script.dat` 6.582 dòng; 53 script lỗi cú pháp của bản gốc đã sửa 09/10 (`data/live_script_fixes/20261009`).
- `Public/Config`: 208 bảng (VISCII); `EquipBase` 20.186 dòng; `XinFa_V1` = 15 phái (0–8, 10–15); `PlayerExpLevel` tới cấp 150.
- `Public/Scene`: 4.263 file (329 `.scn`); 33 file tên chữ Hán (`选人*`, `登陆*`) giữ nguyên tên.
- `Server/Config`: 92 tệp; 5 file chữ server (`NPCChat.txt`, `NotifyDate/Week/Online.txt`, `StringTable.txt`) phải chồng bản Việt (`tools/vn_text_apply.sh`).

## 4. Database

- `tlbbdbHJ`: 54 bảng (`t_char`, `t_iteminfo`, `t_pet`, `t_skill`, `t_xiulian`, `t_exterior*`, `t_city_*`, `t_seckill`…); schema gốc 53 bảng ở `tlbb_src\sql\tlbbdbHJ.sql`.
- Bắt buộc áp `sql/migrations/20261009_strict_defaults.sql` (5 cột NOT NULL thiếu mặc định: không có thì lập bang / cửa hàng người chơi / hàng thu mua bị DB từ chối dưới `STRICT_TRANS_TABLES`). `update.sh` tự áp.
- `webhj`: tài khoản + điểm nạp (billing). Nạp KNB: `docs/NAP_KNB_NAVICAT.md`.
- ODBC (`tlbb/odbc.ini`) chỉ cần cho binary gốc; GS mới không dùng ODBC.
- Sao lưu có sẵn: `tlbb15p2910\tlbbsrc\dbbak\` (6 dump `tlbbdbHJ_*.sql.gz` 09–20/10).

## 5. Vận hành

| Việc | Cách |
|---|---|
| Bật / tắt | `bash start.sh` / `bash stop.sh` trong thư mục game (log `run/<giờ>/`, `run/current`) |
| Cập nhật binary | gói `tools/vps_release` → `bash update.sh /home/tlbbsrc` (tự dừng, dump DB, giữ binary cũ, cài, bật lại, in dòng rollback) |
| Kiểm trước/sau | `tools/live_switch_check.sh pre|post` (chỉ đọc) |
| Giữ server sống | `tools/vps_ops` (`tlbb-ctl`, systemd `tlbb.target`, dump hằng ngày `dbbak/daily`, logrotate, chặn 777) |
| Thử tải | `tools/soak/gs_soak.py` trên bản sao `/home/tlbbsrc_soak` |
| Bot | `tools/soak/gs_bots.py` hoặc `BotManager.exe` |

## 6. Điểm sửa được và không sửa được

| Sửa được | Không / khó |
|---|---|
| **Mọi logic server** (C++): gói tin, công thức, giới hạn, lỗi gốc | `Game.exe` (không mã nguồn; chỉ vá bảng/Lua/XML/DLL hook) |
| Lua, bảng, `Script.dat`, ini, 5 file chữ server | Nạp nóng: đổi bảng/script phải khởi động lại GS |
| DB, billing Go (có mã) | Thứ tự REV: nguồn `36ab5d2` có thể không khớp đúng binary `66249b8`/`6df3b38` (chưa kiểm) |

## 7. Hạn chế và rủi ro

1. **Chưa nghiệm thu bằng client thật** phần lớn tính năng M7–M10 (`docs/M10_NGHIEM_THU.md`: chưa mục nào đánh dấu); mới đánh thử phái 15.
2. Mật khẩu DB/VPS thật nằm trong `config.yaml`, `tlbb/odbc.ini`, `Server/Config/*.ini`, `CLIENT\DLQ_Config.ini` của gói chạy (mã nguồn đã thay bằng `CHANGE_ME`).
3. Không có binary gốc (`Server` + `Serverhook.so`) trong thư mục này: muốn so vi sai với gốc phải lấy từ bản khác (`STT 36` cùng nội dung 15 phái nhưng 64-bit).
4. Chỉ tắt bằng `stop.sh`; `kill -9` / reboot khi có người chơi mở 2 cửa sổ nhân đồ (SR-15, SR-16; H7.3 đã vá giao dịch và phối thú).
5. Giải nén Windows đổi tên 4 thư mục (mục 3.2).

## 8. Chưa kiểm

- Build lại từ mã nguồn; chạy server; vào game bằng `CLIENT`.
- Thứ tự thật giữa 3 REV; `tlbbsrc_update` có khác `tlbb15p2910` ngoài `Server` (16.443.224 B so với 16.438.152 B) và `fud_layout.json`.
- % Việt hoá ảnh (`Material*.axp`); 15 phái trong game; Tu Tiên Cảnh Giới có trong binary chạy hay không.
