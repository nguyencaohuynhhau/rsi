# Hướng dẫn sử dụng tlbb_lee_c++ (HJ 15p, server C++17)

Lập 06/12/2026 theo khung `E:\games\tlbb_draft\tlbb372\3.72\docs\HUONG_DAN_SU_DUNG.md`. Nguồn: `start.sh`, `stop.sh`, `install_game.sh` của gói chạy, `tlbb_src\tlbb_src\docs\LIVE_SWITCH.md`, `CONFIG.md`, `NAP_KNB_NAVICAT.md`, `tools\vps_release\HUONG_DAN_template.md`. **Các lệnh dưới chưa được chạy lại ở máy này**: đây là cách dùng theo tài liệu của tác giả. Kiến trúc: `KIEN_TRUC_HE_THONG.md`.

> ⚠️ **NGUỒN RẤT QUÝ — làm trên bản sao.** Không sửa trực tiếp `tlbb_src\`, `tlbb15p2910\`, không xoá `*.tar.gz` / `CLIENT.rar`. Muốn thử thì chép ra thư mục khác hoặc lên một VM riêng.

## 1. Trong thư mục có gì

| Đường dẫn | Dùng để |
|---|---|
| `tlbb15p2910\tlbbsrc\` | **Server chuẩn**: chép nguyên thư mục lên Linux (`/home/tlbbsrc`) là chạy được |
| `tlbbsrc_update\srcbin\` | 4 binary mới hơn (31/10): thay vào `Server\srcbin\` |
| `tlbb_src\tlbb_src\` | Mã nguồn + công cụ + test (build trên Linux) |
| `CLIENT\` | Client 15p 32-bit Việt hoá |
| `tlbbdbHJ.sql` | Dump DB game để nạp lần đầu |
| `docs\` | Bộ tài liệu này |

## 2. Mô hình chạy

Server chạy trên **Linux 64-bit** (tác giả dùng WSL2 Ubuntu ở máy nhà và một VPS); client chạy trên Windows. Cần MariaDB/MySQL (`tlbbdbHJ` + DB tài khoản của billing). Binary build tĩnh nên không cần thư viện C++ riêng.

## 3. Cài lần đầu (máy Linux trống)

1. Chép `tlbb15p2910\tlbbsrc` lên máy, ví dụ `/home/tlbbsrc`. Nên giải nén lại `tlbb15p2910.tar.gz` **trên Linux** (`tar -xzf`) để giữ quyền chạy và symlink `run/current`.
2. Tạo DB và nạp:
   ```bash
   mysql -uroot -p -e "CREATE DATABASE tlbbdbHJ; CREATE DATABASE webhj"
   mysql -uroot -p tlbbdbHJ < tlbbdbHJ.sql
   mysql -uroot -p tlbbdbHJ < <mã nguồn>/sql/migrations/20261009_strict_defaults.sql   # bắt buộc (STRICT_TRANS_TABLES)
   ```
   DB tài khoản: billing Go tự tạo bảng khi `auto_reg: yes` (chưa kiểm; xem `tlbb_src\billinggo\README.md`).
3. Sửa cấu hình (đổi IP, mật khẩu của máy mình):
   - `Server/Config/ServerInfo.ini`: `[Server0] IP0/IP1` (GS, cổng 3001), `[Server1]` (Login, cổng 7384), `[Billing] Port0=12680`.
   - `Server/Config/LoginInfo.ini`, `ShareMemInfo.ini`: `DBName=tlbbdbHJ`, `DBUser`, `DBPassword`.
   - `config.yaml` (billing): `db_*`, `db_name`, `port: 12680`.
   - `Server/Config/GmAccounts.txt`: mỗi dòng một tài khoản GM (mặc định `1`).
4. Trên VPS đang có bản cũ thì dùng `install_game.sh`: nó chỉ lấy 6 file cấu hình (IP, cổng, key SHM, DB) từ gói cũ `/home/tlbbhj15p`, sao lưu DB, thêm `OrnamentSMKey=13001` nếu thiếu, không đụng file của gói cũ.
5. Mở cổng 3001 và 7384 ra ngoài; **chặn 777** (World): `iptables -A INPUT ! -i lo -p tcp --dport 777 -j DROP`.

## 4. Bật, tắt, khởi động lại

| Việc | Lệnh (trong `/home/tlbbsrc`) |
|---|---|
| Bật | `bash start.sh` → thấy `READY. Logs: run/<giờ>` |
| Tắt | `bash stop.sh` (ShareMemory lưu hết nhân vật rồi mới thoát, tối đa 180 s) |
| Khởi động lại | `bash stop.sh && bash start.sh` |
| Xem log | `run/current/{Server,World,Login,ShareMemory,billing}.out`, `Server/Log/` |
| Kiểm nhanh | `grep -c "Assert:" run/current/Server.out`, `grep UNIMPLEMENTED run/current/Server.out`, `grep '\[stats\]' run/current/Server.out | tail` |

**Chỉ tắt bằng `stop.sh`** (hoặc `tlbb-ctl stop` khi đã cài `vps_ops`). Không `kill -9`, không `pkill ShareMemory`, không reboot khi còn người chơi.

`start.sh` từ chối chạy nếu còn tiến trình cùng tên (`ShareMemory World Server Login billing`): tắt hết trước.

## 5. Vào game

1. Sửa `CLIENT\Patch\loginserver.txt`: trong dòng giữa `SERVER_BEGIN`/`SERVER_END`, đổi `<IP>:7384` thành IP máy chủ của mình (cột Login). File dạng text thường, giữ nguyên các cột khác.
2. Chạy `CLIENT\Bin\Game.exe` (hoặc lối tắt `Game.exe - Shortcut.lnk`). Không cần launcher Trung (`DLQ_Config.ini` là của launcher cũ).
3. Tài khoản: billing `auto_reg: yes` nên đăng nhập tên mới là tự tạo (chưa kiểm). Các thư mục `CLIENT\Accounts\1`, `2`, `3`, `4`, `123123`, `#31`… là tài khoản đã từng đăng nhập trên client này (theo tài liệu tác giả: tài khoản GM là `1`).

## 6. GM

- Lệnh GM trong ô chat (`createitem`, `goto`, `createmonster`, `killobj`, `loadmonster`…; mã ở `src/gs/player/GmCommand.cpp`) chỉ chạy cho tài khoản có trong `Server/Config/GmAccounts.txt`. Billing gốc luôn gửi `IsGM = 0`, nên **thiếu file này thì không ai là GM**. Log khởi động phải có `boot: GM accounts (GmAccounts.txt): 1`.
- GM tool trong game (script `999998`, nút CSKH mở `FjqhGmTool`): tài khoản phải có trong **cả** `GmAccounts.txt` **và** danh sách `x999998_IsGM` do `tools/gm_patch.py <cây> 1` ghi vào `GM_Tool1.lua`.
- Tắt hẳn lệnh GM như server thật: thêm vào `Server/Config/ConfigInfo.ini`:
  ```ini
  [Server]
  GMCommands=0
  ```
- Mọi lệnh GM ghi một dòng `GMAudit:` (ALLOW / DENY) trong log GS.

## 7. Nạp KNB

Theo `tlbb_src\docs\NAP_KNB_NAVICAT.md`:
- **Cách nên dùng:** cộng **điểm** vào tài khoản ở DB billing (`webhj`), người chơi tự đổi ra KNB trong game ở NPC tiền trang. Làm được lúc server chạy.
- **Cách 2:** sửa thẳng `t_char.yuanbao` trong `tlbbdbHJ`: chỉ khi nhân vật **đã thoát** và ShareMemory đã lưu (không thì bị ghi đè).

## 8. Sửa dữ liệu và đưa lên server

### 8.1 Quy trình
1. Sửa trên bản sao (`Public/Config`, `Public/Data/Script`, `Server/Config`).
2. Bảng và Lua là **VISCII**: sửa bằng công cụ VISCII, không dùng trình sửa UTF-8 (hỏng dấu, hỏng script).
3. Tên quái/NPC/thú phải **dưới 30 byte** (client 15p văng); kiểm bằng `python3 tools/client_text_limits.py <cây>`.
4. Chép lên server, `stop.sh` rồi `start.sh` (GS chỉ nạp bảng/script lúc khởi động).

### 8.2 Các bản vá phải chồng sau mỗi lần cài gói (theo `HUONG_DAN_template.md`, chạy TRƯỚC `update.sh`)
| Bước | Lệnh | Làm gì |
|---|---|---|
| 3 | `python3 tools/title_guard_overlay.py apply --tree /home/tlbbsrc` | Chặn tự cấp danh hiệu bất kỳ (script 998633) |
| 4 | `python3 tools/gm_patch.py /home/tlbbsrc 1` | GM tool chỉ cho tài khoản `1` |
| 4b | `bash tools/vn_text_apply.sh /home/tlbbsrc` | Chồng 5 file chữ Việt của server (369 câu) |
| 4c | `bash tools/orn_install_live.sh /home/tlbbsrc --yes` | Phụ kiện đầu/lưng (NPC Bối Sư Sư, Lạc Dương 253,130) |
| 4d | `python3 tools/infant_overlay.py apply --tree /home/tlbbsrc` | Nút "Triệu hồi con" (script 229033) |
| 4e | `python3 tools/wuhun_compound_overlay.py apply --tree /home/tlbbsrc` | Võ hồn hợp thành chỉ lên 1 cấp |
| 4f | `python3 tools/sec_script_overlay.py apply --tree /home/tlbbsrc` | Sửa mất tiền khi túi đầy (888393) và mất Chân Nguyên (990020) |
| 5 | `bash update.sh /home/tlbbsrc` | Cài binary mới, tự dump DB, in dòng rollback |

Mỗi công cụ có `check` / `--dry-run` / `undo` và để bản sao lưu cạnh file (`.pre_*`).

### 8.3 Client
Bản vá client nằm ở `tlbb_src\tlbb_src\client\`: `ornaments_install` + `ornaments_dll` (phụ kiện), `realm` (Cảnh Giới), `wardrobe_ui` (tủ ngoại trang), `infant_summon`, `flymount`. Người chơi chưa cài bản vá mà nhận vật phẩm phụ kiện (`38003xxx`) hay vật phẩm Cảnh Giới thì **client văng**: đừng để các vật phẩm đó tới tay họ.

## 9. Build từ mã nguồn (Linux)

```bash
tar -xzf tlbb_src.tar.gz          # giải nén TRÊN LINUX (tránh đổi tên ~case2)
cd tlbb_src
sudo apt install -y build-essential cmake libmysqlclient-dev
mkdir -p build && cd build && cmake .. -DCMAKE_BUILD_TYPE=Release && make -j4
# ra: tlbb_gs, tlbb_world, tlbb_login, tlbb_sharememory  -> chép vào Server/srcbin với tên Server, World, Login, ShareMemory
ctest -L gs                       # bộ test của GS (cần dữ liệu test, xem docs/HARNESS_SAFETY.md mục 7)
```
Build kiểm lỗi bộ nhớ: `tools/san_build.sh` (thư mục `build_san/`, đừng dùng debug đầy đủ: từng phình 60 GB). Gói VPS tĩnh: `tools/vps_release/build_vps.sh`. **Chưa thử build ở máy này.**

## 10. Sao lưu và quay lại

```bash
S=/home/tlbbsrc/Server; B=/home/tlbbsrc/dbbak/$(date +%Y%m%d-%H%M%S); mkdir -p $B
touch $S/saveall.cmd; sleep 40                                   # ShareMemory lưu mọi nhân vật đang online
mysqldump --single-transaction --routines tlbbdbHJ | gzip > $B/tlbbdbHJ.sql.gz
mysqldump --single-transaction webhj | gzip > $B/webhj.sql.gz
cp -a $S/Config $B/Config
```
Quay lại bản binary cũ: chạy dòng rollback mà `update.sh` in ra (hai lần: trước khi thay và ở cuối). Các dump có sẵn: `tlbb15p2910\tlbbsrc\dbbak\`.

## 11. Thử tải, bot

- Thử tải: `tools/soak/README_VI.md` (setup bản sao `/home/tlbbsrc_soak` với cổng và DB `*_soak` riêng → start giới hạn CPU/RAM → provision → smoke → ramp → steady → report → teardown). Không đụng game thật.
- Bot cho server đông: `gs_bots.py init/provision/start/stop/cleanup` (thêm `--live` để vào game thật) hoặc `BotManager.exe`. Bot không giao dịch, không thư, không nhặt đồ.
