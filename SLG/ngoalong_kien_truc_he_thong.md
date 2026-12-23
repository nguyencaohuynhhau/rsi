# Kiến trúc hệ thống: Ngọa Long NL 2912 (bản Việt)

Cập nhật 23/12/2026. Đây là **bản đồ của repo**: đọc file này trước khi sửa bất cứ thứ gì. Mục 9 trả lời thẳng câu "muốn sửa X thì mở file nào".

## 1. Tổng quan

Game web chạy Flash. Server là một chương trình C++ đã biên dịch (`lyingdragon`), **không có mã nguồn**. Ta thay đổi game bằng ba thứ bao quanh nó: dữ liệu XML, script Lua và hàm trong database. Repo này là nguồn chuẩn, server chạy trên máy ảo (VM) Debian 6 và chỉ là bản được chép từ repo sang.

```
 Người chơi (Coowon, có Flash)                 Người quản trị
        │ HTTP 80                                    │ HTTP 80
        ▼                                            ▼
 ┌───────────────────── Apache 2.2 + PHP 5.3 ─────────────────────┐
 │ index.php → login.php → game.php        _Admincp_Offline/      │
 │ config/*.dat, libs/, resource/ (file client tải về)            │
 └────────┬──────────────────────────────────────┬────────────────┘
          │ Preloader.swf mở kết nối game        │ tắt game → ghi SQL → bật game
          ▼ cổng 443 / 9118 / 9119               │
 ┌──────────────── lyingdragon ───────────────┐  │
 │ đọc 1 lần lúc khởi động:                   │  │
 │   dataset/*.xml, script/*.lua, config.json │  │
 │ giữ dữ liệu người chơi trong bộ nhớ        │  │
 └──┬───────────┬──────────────┬──────────────┘  │
    │ :9101     │ :9105        │ hàm save_*      │
    ▼           ▼              ▼                 ▼
 foxstorage   foxlog     PostgreSQL 5432: lyingdragon2 (dữ liệu người chơi)
    │           │                    ▲
    │           │                    └── memcache cũng nối vào đây
    ▼           ▼
 PostgreSQL 5433: battle_report, game_log
```

Ba điều quyết định cách làm việc với hệ thống này:

1. **Server chỉ đọc XML và Lua lúc khởi động.** Sửa xong phải khởi động lại game.
2. **Client giữ bản sao riêng của 95 bảng XML.** Sửa XML phía server mà quên đóng gói lại thì màn hình hiện số cũ.
3. **Server ghi đè cả bản ghi của người chơi từ bộ nhớ.** Sửa database lúc người chơi đang trong game thì phần sửa sẽ mất.

## 2. Các tiến trình và cổng

`/root/1start.sh` bật theo thứ tự: foxlog → foxstorage → memcache → lyingdragon. Mỗi tiến trình nằm trong một cửa sổ `screen` cùng tên.

| Tiến trình | Việc | Cổng |
|---|---|---|
| `lyingdragon` | Toàn bộ luật chơi | 443, 9118, 9119 (game); 9131 (quản trị); 5280 (web GM, chiến báo); 9130 (vận hành) |
| `foxstorage` | Lưu chiến báo vào `battle_report` | 9101, 9102, chỉ trong VM |
| `foxlog` | Gom log vào `game_log` | 9105 trong VM; 9103, 9104 |
| `memcache` | Bộ nhớ đệm của game, có kết nối riêng tới `lyingdragon2`. Không phải memcached thông thường | 1208, 9208, chỉ trong VM |
| Apache + PHP | Trang chơi, trang quản trị, file client | 80 |
| PostgreSQL 8.4 `main` | Dữ liệu người chơi | 5432 |
| PostgreSQL 8.4 `report` | Chiến báo, log | 5433 |
| Tomcat (`java`) | Di sản. Apache chỉ chuyển `*.jsp`, `*.aspx` sang đây, trang chơi hiện tại không dùng | |

Việc chạy theo lịch:

| Lịch | Việc |
|---|---|
| Mỗi phút | `/home/sh.sh`: lyingdragon chết thì bật lại. Có file `/root/MAINTENANCE` thì bỏ qua (lệnh `stop` tự tạo file này) |
| 04:30 hằng ngày | `/root/backup_db.sh`: sao lưu `lyingdragon2` vào `/root/db_bak`, giữ 14 bản |

`2stop.sh` dùng `pkill -9`, game không kịp lưu. **Người chơi phải thoát game trước khi tắt**, nếu không mất vài phút chơi cuối.

## 3. Cấu trúc repo

| Đường dẫn | Nội dung |
|---|---|
| `src/` | Phần được sửa. **Đường dẫn trong `src/` giống hệt đường dẫn trên VM**, nên không được dời file để "cho gọn" |
| `tools/` | Công cụ dùng thường xuyên (mục 8) |
| `tools/once/` | Script đã chạy xong một lần, giữ để tra cứu. Đừng chạy lại nếu chưa đọc |
| `tools/sql/` | Lệnh SQL đã chạy thẳng vào DB. Dựng server mới phải chạy lại |
| `docs/` | Tài liệu theo chủ đề (mục 11) |
| `db/`, `db_report_5433/` | Bản chụp database để dựng server mới |
| `artifacts/` | Lớp nền 1,6 GB: file chạy của game, `resource/` đầy đủ, thư viện. Không sửa |
| `restore.sh` | Dựng server mới: lớp nền → `src/` đè lên → database |
| `CHANGELOG.md` | Nhật ký thay đổi, mục mới nhất ở trên |

Bên trong `src/`:

```
src/
├─ root/
│  ├─ 1start.sh 2stop.sh 3reset.sh nl_ctl.sh backup_db.sh
│  └─ workspace/lyingdragon/lyingdragon/data/assets/
│     ├─ dataset/            ★ dữ liệu game (mục 4)
│     │  ├─ *.xml            bảng chung
│     │  ├─ instance/        bản đồ và địch của phó bản: <số>_<tên>.xml
│     │  ├─ tower/           Tháp Thí Luyện, 1 file một tầng
│     │  └─ elite/  war/     ải tinh anh, công thành
│     └─ script/             ★ công thức và hằng số (mục 5)
│  (cạnh thư mục data/: locale_res_gb.json = thư và thông báo server gửi,
│   lyingdragon.schema = bản chụp cấu trúc database)
├─ home/
│  ├─ sh.sh                  tự bật lại game
│  └─ soidc/mycs_web/        ★ web (mục 6, 7)
│     ├─ index.php login.php game.php thu.php init.php
│     ├─ _config/            khóa đăng nhập, câu báo lỗi, lọc dữ liệu gửi lên
│     ├─ config/             địa chỉ server, danh sách file client
│     ├─ libs/               màn hình Flash (.dat)
│     ├─ resource/           StaticData, Text, ImageSet, Image
│     ├─ _Admincp_Offline/   trang quản trị
│     └─ WEB-INF/            di sản Tomcat, không dùng
└─ etc/                      Apache, PHP, PostgreSQL, cron, conf/uqee = cấu hình engine
```

Không có trong `src/`: file chạy của game, phần lớn `resource/Image`, và các file chứa mật khẩu (`_config/cfg.db.php`, `_Admincp_Offline/app/DbConfig.php`). Chúng nằm trong `artifacts/`.

## 4. Dữ liệu game (`dataset/*.xml`)

Mỗi dòng có khóa `ident`; bảng khác trỏ tới bằng ID này. Các bảng hay sửa:

| Nhóm | File | Điều khiển |
|---|---|---|
| Tướng | `General.xml` | Chỉ số, giá, kỹ năng, bậc giác ngộ kế tiếp (`nextId`) |
| | `Skill.xml`, `WarSkill.xml` | Kỹ năng |
| | `PrestigeCfg.xml` | Quan chức mở bằng Uy Danh |
| | `Transform.xml` | Chuyển chức |
| | `GeneralCardCfg.xml`, `Jug.xml` | Thẻ tướng, đập bình |
| | `Souls.xml`, `Stars.xml` | Tứ Hồn, tinh tượng |
| Binh chủng | `Soldier.xml`, `NextSoldier.xml` | Chỉ số lính, lính lên thành gì |
| | `ReinforcedSoldier.xml` | Công thức cường hóa binh |
| | `Material.xml` | Nguyên liệu |
| Trang bị | `Items.xml` | Mọi vật phẩm, rương quà, trang bị |
| | `Intensify.xml`, `Recast.xml`, `Etcheds.xml`, `ItemCast.xml`, `ItemComposite.xml` | Cường hóa, tẩy luyện, khắc văn, đúc, ghép |
| Phó bản | `CampaignCfg.xml` | Danh sách ải, thứ tự (`parentId`), điều kiện, thưởng |
| | `MapCfg.xml` | Mã bản đồ → file trong `instance/`, `tower/`, `war/` |
| | `instance/*.xml` | Vị trí, quân số, sức mạnh, đồ rơi của địch |
| | `TowerCfg.xml`, `EliteCfg.xml`, `Ancient.xml` | Tháp, ải tinh anh, Cổ Tích |
| Nhà cửa | `CastleMap.xml`, `HarborMap.xml`, `Tech.xml`, `Formation.xml`, `LevelLimit.xml` | Nhà, khoa kỹ, trận pháp, điều kiện mở |
| Cửa hàng, quà | `ShopItem.xml`, `IntergateShopItem.xml` | Shop Vàng, shop điểm |
| | `OnlineReward.xml`, `SevenLogin.xml`, `Liveness.xml`, `LvGift.xml`, `VipCfg.xml`, `VipGift.xml`, `SpinWin.xml` | Quà online, 7 ngày, năng động, cấp, VIP, vòng quay |
| Nhiệm vụ | `Task.xml` | Nhiệm vụ |
| Tri kỷ, con | `Women.xml`, `WomanLevel.xml`, `WifeEffect.xml`, `ChildSkill*.xml` | |
| Thế giới | `WorldMap.xml`, `CityFight*.xml`, `WorldFight*.xml`, `Patrol.xml`, `Rich*.xml` | Bản đồ, Thành Chiến, Tuần Du, đại phú ông |
| Bảng mã | `Types.xml` | Ý nghĩa của mọi con số "loại" |

**Mã loại phần thưởng và chi phí** (trong `Types.xml`, gặp ở khắp nơi):

| Mã | Là | Mã | Là | Mã | Là |
|---|---|---|---|---|---|
| 1 | Bạc | 12 | Hồn Tướng | 32 | Danh Phẩm |
| 2 | Vàng | 14 | Quân Lệnh | 33 | Quân Công |
| 3 | Chiến Công | 15, 16 | Ngọc Tím, Ngọc Cam | 34 | Nguyên liệu binh |
| 4 | Uy Danh | 18–21 | Hồn Thanh Long, Huyền Vũ, Bạch Hổ, Chu Tước | 36, 37 | Thưởng Lệnh, Chiến Tích |
| 6 | Vật phẩm (giá trị = ID trong `Items.xml`) | 26, 27, 28 | Bánh Bao, Thịt, Rượu | 38 | Quân Lương |
| 7 | Tướng | 29, 30, 31 | Khắc văn Công, Thủ, Binh | 39, 40, 41 | Trân Châu, Ngọc Bội, Kim Lô |
| 10, 11 | Lúa, Hồn Tinh | | | 50, 52 | Đá Thuộc Tính, EXP chúa công |

**Quy tắc khi sửa XML**

- Giữ nguyên kiểu xuống dòng CRLF và BOM. `sed -i` làm hỏng CRLF: hãy sửa dạng byte bằng Python.
- `MapCfg.xml` dùng lại cùng một `ident` ở nhiều nhóm (Tower, Campaign, War, Elite…). Tra bản đồ của ải thì chỉ tìm trong nhóm `Campaign`.
- Các cột tiền trong DB là số nguyên 32-bit, tối đa **2.147.483.647**. Cộng vượt là thành số âm.
- Sửa xong chạy `python tools/check_data.py`.

## 5. Lua (`script/`)

| File | Nội dung |
|---|---|
| `cs.lua` | Điểm vào, nạp các file khác |
| `gs_global/game_config.lua` | ★ Hằng số toàn server: sản lượng, trần kho, tỷ lệ, điều kiện mở. **Mã hóa GB18030, không được lưu thành UTF-8** |
| `gs_global/vip.lua` | Quyền lợi theo cấp VIP |
| `gs_global/constants.lua` | Giá ô túi đồ |
| `utils/battle_formula.lua` | Sát thương, thủ, trị thương, điểm PvP |
| `utils/formula.lua` | Chi phí nhà, chiến công, đầu tư, sản lượng ruộng, hồn tháp |

Giải thích từng thông số: `docs/THONG_SO_SERVER.md`.

## 6. Web và client

**Đăng nhập** chỉ cần tên, không có mật khẩu:

1. `index.php` nhận tên, ký bằng `AUTH_KEY`, chuyển sang `login.php`.
2. `login.php` kiểm tra chữ ký (hạn 15 phút), tạo vé bằng `LOGIN_KEY`, ghi vào cookie `wly_*`.
3. `game.php` mở `Preloader.1.6.0.1.swf`.
4. Preloader đọc `config/Servers.dat` (địa chỉ game) và `config/mns_zh_CN.dat` (danh sách file client kèm phiên bản), tải các file đó rồi kết nối cổng 9118.

**Bốn loại file client.** Tên file chứa phiên bản. Trình duyệt nhớ theo tên, nên luôn tạo **phiên bản mới**, không ghi đè file cũ.

| Loại | Thư mục | Công cụ | Luật đặt phiên bản |
|---|---|---|---|
| Dữ liệu bảng | `resource/StaticData/` | `tools/staticdata.py` | Số cuối **phải là 8** |
| Chữ | `resource/Text/` | `tools/textdat.py` | Số cuối **nhỏ hơn 20** |
| Ảnh có chữ | `resource/ImageSet/` | `tools/imageset.py` | Tùy ý |
| Màn hình Flash | `libs/` | ví dụ `tools/once/patch_military_reinforce.py` | Xem đầu file ví dụ |

Số cuối là khóa giải mã, không phải số trang trí. Sai luật này thì client kẹt ở 80% hoặc đen màn hình.

**Trang thử.** Mở `/thu.php` rồi bật chế độ thử: trình duyệt đó nhận `mns_thu.dat` thay cho `mns_zh_CN.dat`. File client mới luôn đi qua đây trước, người khác không bị ảnh hưởng.

## 7. Trang quản trị (`_Admincp_Offline/`)

Đọc `docs/QUY_TAC_ADMIN.md` trước khi sửa. Trang này là PHP 5.3: không dùng được `[]` và `??`.

| File | Việc |
|---|---|
| `config/config.json` | ★ Khai báo mọi nút: tên, giới hạn, cấp nhà cần có, cột DB. Thêm nút chỉ đổi một cột thì chỉ cần sửa ở đây và ở `ShowAllFunction.php` |
| `config/equipmentSets.json` | Các bộ trang bị |
| `config/instanceProgress.json` | Dữ liệu nút Vượt Phó Bản |
| `config/General.xml`, `Skill.xml`, `Material.xml`, `ItemNames.json` | Bản sao từ `dataset/`, `staticdata.py release` tự cập nhật. Không sửa tay |
| `function/DatabaseManager.php` | Nhận form, kiểm tra, tắt game, chạy từng nút trong một giao dịch |
| `function/ActionBuildings.php` | Nút nhà và khoa kỹ |
| `function/ActionResources.php` | Nút tài nguyên, VIP, lượt ngày, tháp, tri kỷ |
| `function/ActionGenerals.php` | Nút tướng, giác ngộ, cấp trang bị |
| `function/ActionInstances.php` | Nút Vượt Phó Bản |
| `function/City.php` | Đọc, ghi chuỗi nhà trong thành |
| `function/ShowAllFunction.php` | Vẽ trang chính và chia nhóm nút |
| `function/Utils.php` | Hàm chung: trạng thái game, danh sách tướng, thông báo |
| `function/Layout.php`, `css/admin_ui.css` | Khung trang, giao diện |
| `function/DatabaseManager<Trang>.php` | Phần xử lý của từng trang con cùng tên |

Nút không có `cols` trong `config.json` sẽ gọi hàm PHP **trùng tên với mã nút**.

Mỗi lần ghi: kiểm tra → tắt game → ghi trong giao dịch → bật lại game. Mặc định trang **không cần đăng nhập** và chạy được SQL tùy ý, nên chỉ dùng trong mạng riêng.

## 8. Database và công cụ

`lyingdragon2` có khoảng 90 bảng. Các bảng chính:

| Bảng | Nội dung |
|---|---|
| `account` | Tên đăng nhập → `accid` |
| `character` | Nhân vật: cấp, tiền, nhà (`city`), VIP. `id` = `accid`. `honor` là Uy Danh; `majesty` là ID chúa công |
| `general` | Tướng. `del = 1` là dấu vết trước giác ngộ, không phải tướng đang có |
| `equipment` | Trang bị **và mọi vật phẩm trong túi**, một dòng một món |
| `materials` | Nguyên liệu, chuỗi `id,số;id,số` |
| `formation`, `technology`, `ship_management` | Đội hình, khoa kỹ, thủy quân |
| `instance_progress`, `achievement`, `trialstower` | Tiến độ ải (mỗi bit một đội địch), điểm ải, tầng tháp |
| `timer_field`, `cdtime` | Lượt trong ngày, thời gian chờ |
| `recruite_genaral` | Tướng chờ chiêu mộ: `khung Tướng-Quái;Tửu Quán` |
| `activity_day` | Sự kiện đang bật, sửa bằng `tools/sql/activity_day.sql` |

Game ghi qua các hàm `char_save`, `genaral_save`, `save_*`. Hai hàm `update_general_soul` và `save_general_school` còn chứa số ghi cứng (mục I1, I2 trong `docs/nhung diem can cai thien.md`).

| Công cụ | Việc |
|---|---|
| `bash tools/nl.sh status \| diff \| deploy [--restart] \| start \| stop \| restart \| logs \| backup` | Điều khiển VM. `deploy` chép file thay đổi và chuyển file đã xóa khỏi `src/` vào `/root/deploy_bak/` |
| `python tools/check_data.py` | Kiểm tra dữ liệu game: ID trùng, ID không tồn tại, tràn số, ải khó đột ngột |
| `python tools/check_admin.py` | Kiểm tra trang quản trị: nhà, bộ đồ, nút không có hàm xử lý |
| `python tools/staticdata.py check \| release \| golive` | Dữ liệu bảng của client |
| `python tools/textdat.py`, `imageset.py`, `mns.py` | Chữ, ảnh, danh sách file client |
| `python tools/campaign_insert.py` | Chèn một ải vào chuỗi |

## 9. Muốn sửa X thì làm gì

| Muốn | Mở file | Sau đó |
|---|---|---|
| Đổi chỉ số tướng, vật phẩm, giá shop, quà | `dataset/<bảng>.xml` | Quy trình A |
| Đổi độ khó ải | `dataset/instance/<số>_*.xml` | `check_data.py`, commit, `deploy --restart` |
| Đổi thứ tự hoặc thưởng ải | `CampaignCfg.xml` | Quy trình A |
| Đổi sản lượng, trần kho, tỷ lệ chung | `game_config.lua` (GB18030) | commit, `deploy --restart` |
| Đổi công thức sát thương | `utils/battle_formula.lua` | commit, `deploy --restart` |
| Đổi chữ trên giao diện | `Text_vi_VN` bằng `textdat.py` | Phiên bản mới, thử ở `/thu.php` |
| Đổi thư hệ thống | `locale_res_gb.json` | commit, `deploy --restart` |
| Thêm nút quản trị | `config/config.json`, `ShowAllFunction.php`, có thể thêm hàm ở `Action*.php` | `check_admin.py`, `deploy`, mở thử trang |
| Bật, tắt sự kiện | Trang "Vòng Quay Tinh Tú và Sự Kiện" | |
| Đổi địa chỉ server | Biến `NL_PUBLIC_HOST` của `nl.sh` | `deploy` |
| Sửa dữ liệu một người chơi | Trang quản trị | Người đó phải thoát game trước |

**Quy trình A (sửa XML có trong client)**

```bash
python tools/check_data.py               # phải 0 lỗi
python tools/staticdata.py release       # bản client mới cho /thu.php, chép bản sao cho trang quản trị
git add -A && git commit
bash tools/nl.sh deploy --restart        # khi người chơi đã thoát game
# vào /thu.php chơi thử; được rồi thì:
python tools/staticdata.py golive && git commit -am "..." && bash tools/nl.sh deploy
```

**Hoàn tác:** `git revert <commit>` rồi `deploy --restart`. Client kẹt sau `golive`: revert đúng commit đó rồi `deploy`.

**Phục hồi database** từ `/root/db_bak`: lệnh ghi ở đầu `src/root/backup_db.sh`.

## 10. Bẫy đã gặp

| Hiện tượng | Nguyên nhân |
|---|---|
| Client kẹt 80%, đen màn hình, lỗi #2030 | Số cuối phiên bản file client sai luật (mục 6) |
| Sửa XML mà game vẫn hiện số cũ | Chưa chạy `release`, hoặc chưa khởi động lại game |
| Tài nguyên thành số âm | Vượt 2.147.483.647 |
| Sửa DB xong bị mất | Người chơi đang trong game, server ghi đè |
| Mất vài phút chơi cuối | Tắt game khi người chơi chưa thoát |
| `game_config.lua` lỗi chữ | Bị lưu thành UTF-8 |
| Một ải mạnh gấp hàng chục lần ải bên cạnh | Chèn ải mà không so sức mạnh. `check_data.py` bắt được |
| Trang quản trị trắng | Lỗi PHP. VM không có lệnh `php` để thử trước, phải mở trang sau khi deploy |

## 11. Tài liệu khác

| File | Khi nào đọc |
|---|---|
| `README.md` | Cách làm việc với repo, dựng server mới, bảo mật |
| `docs/DANH_GIA_SOURCE.md` | Điểm yếu của source, xếp hạng, đã sửa và chưa sửa |
| `docs/THONG_SO_SERVER.md` | Trước khi đổi số: giá trị hiện tại, giá trị cũ, lý do |
| `docs/QUY_TAC_ADMIN.md` | Trước khi sửa trang quản trị |
| `docs/nhung diem can cai thien.md` | Việc đã làm và chưa làm, có mã mục |
| `docs/hero.md` | Lộ trình tướng cho người chơi |
| `docs/KET_NOI_QUA_TAILSCALE.md` | Mạng DEV và danh sách việc khi mở cho người ngoài |
| `docs/SoSanh_*.md`, `docs/NgoaLong_VNG_Wiki.md` | So sánh với bản TQ và bản VNG |

## 12. Từ điển

| Từ | Nghĩa |
|---|---|
| Ải, phó bản, chiến dịch | Cùng là một mục trong `CampaignCfg.xml` (Campaign) |
| Giác ngộ | Tướng đổi sang ID kế tiếp (`nextId`) |
| Chuyển sinh | `reincarnation_nums`, tăng số lần, không đổi ID |
| Võ Hồn / Tứ Hồn | Cấp hồn của từng tướng (`general`) / số hồn đang có của người chơi (`general_soul`) |
| Khắc văn (KV) | Chỉ số khắc thêm lên trang bị (`etched*`) |
| Tử Kim, Kim, Cam | Các bậc giác ngộ |
| Tri kỷ | Women, bosom friend |
| Bản TQ | Server tiếng Trung ở repo khác, chỉ dùng tham khảo |

## 13. Chưa xác minh

- `restore.sh` chưa từng chạy trên VM trống.
- Ý nghĩa một số cổng (9130, 9131) suy từ tên trong cấu hình, chưa thử gửi lệnh.
- `memcache` có phải là nơi giữ bản ghi người chơi trước khi xuống DB hay không: chỉ thấy nó nối vào `lyingdragon2`, chưa kiểm tra nó ghi gì.
- `kvstorage` có cấu hình và database (5433) nhưng VM không có chương trình này.
