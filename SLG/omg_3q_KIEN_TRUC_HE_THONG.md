# Kiến trúc hệ thống OMG 3Q offline

Tài liệu mô tả cách mã nguồn đang hoạt động, theo mã ngày 22/12/2026. Các con số (file, lệnh, dòng) là tại thời điểm đó.

- Cách sửa tính năng, quy tắc viết handler, bản đồ từng file: `AGENTS.md`.
- Cài đặt, mã hoá, kiến thức riêng của từng chế độ: `README.md`.
- Lịch sử thay đổi: `Changelog.md`.

## 1. Ý tưởng chính

OMG 3Q gốc là game client–server: client chỉ lo hiển thị, còn máy chủ VNG giữ dữ liệu nhân vật và tính kết quả. Bản offline giữ gần như nguyên client và thay máy chủ bằng một **máy chủ giả viết bằng Lua, chạy ngay trong game**. Client vẫn gửi lệnh như cũ mà không biết bên kia là máy chủ giả.

```
┌──────────────────────── Ứng dụng com.gs2.omg ─────────────────────────┐
│                                                                       │
│  CLIENT GỐC (scripts/game, ui, ...)                                   │
│  Màn hình ──► Proxy ──► g.network:sendMsg(lệnh, callback, tham số)    │
│     ▲            ▲                   │                                │
│     │            │ callback, push    │ g.isOffline = true             │
│  g.mainData ◄────┘                   ▼                                │
│     │                 MÁY CHỦ GIẢ (scripts/system/OfflineServer.lua)  │
│     │                 dispatch ──► handlers["nhóm.lệnh"]              │
│     │                                │            │                   │
│     │ chép lại sau mỗi lệnh          ▼            ▼                   │
│     └────────────────────────► save trong RAM   bộ máy chiến đấu      │
│                                      │          của client            │
│  g.databaseManager                   ▼                                │
│  (bảng .db của game) ◄── đọc ── omg3q_offline_save.json               │
└───────────────────────────────────────────────────────────────────────┘
```

Bốn điều quyết định cách mọi phần khác hoạt động:

1. **Client và máy chủ giả chung một tiến trình.** Máy chủ giả đọc được `g.mainData` và gọi được hàm của client. Handler chạy trên luồng chính, nên handler chậm làm đứng hình.
2. **Luật và số liệu lấy từ bảng `.db` có sẵn trong game.** Những gì chỉ nằm trên máy chủ VNG, như bảng rơi đồ, phải ước lượng.
3. **Trận đấu do bộ máy chiến đấu của client tính**, không có công thức thắng thua riêng.
4. **Tiền do client cộng trừ, máy chủ giả chép lại.** Đây là điểm khác lớn nhất so với máy chủ thật.

## 2. Các tầng mã nguồn

| Tầng | Vị trí | Quy mô | Vai trò |
|---|---|---|---|
| Engine | `libcocos2dlua.so` trong gói `config.arm64_v8a.apk` | | Cocos2d-x, LuaJIT 2.1; không sửa |
| Khởi động | `scripts/main.lua`, `initer.lua`, `config/` | khoảng 15 file | tạo bảng toàn cục `g`, nạp các manager |
| Client gốc | `scripts/game/`, `ui/`, `core/`, `lib/`, `utils/` | khoảng 8.750 file | màn hình, dữ liệu đang chạy, chiến đấu |
| Mạng | `scripts/system/Network.lua`, `Http.lua` | 2 file | chỗ rẽ sang máy chủ giả |
| Máy chủ giả | `scripts/system/OfflineServer.lua`, `offline/`, `OfflineDaily.lua`, `OfflineBabelTower.lua` | 1.286 lệnh, khoảng 19.900 dòng trong `offline/` | thay máy chủ VNG |
| Bảng GM, ô save | `scripts/system/OfflineSupport.lua` | 1 file | nút GM trong màn chính |
| Dữ liệu game | `assets/res/database/*.db` trong `asset_pack_2` đến `asset_pack_4` | khoảng 258 file | bảng tướng, ải, giá, giới hạn VIP |
| Công cụ | `tools/` | | build, đọc `.db`, kiểm tra |

### Bên trong client gốc

| Thành phần | Nơi | Việc |
|---|---|---|
| Proxy | `game/modules/<chế độ>/*Proxy.lua` | gửi lệnh, nhận kết quả, mở màn hình |
| Scene, Panel, Item | cùng thư mục với Proxy | giao diện |
| Data | `game/gamedata/*Data.lua`, đọc qua `g.mainData.<tên>` | dữ liệu đang chạy; giao diện tự cập nhật theo |
| Reader | `game/dbReader/*Reader.lua`, đọc qua `g.databaseManager.<tên>Reader` | đọc và giải mã bảng `.db` |
| Manager | `game/manager/` | dịch vụ chung: quà, thời gian, màn hình, âm thanh |
| Chiến đấu | `game/battle/` | tính trận và diễn hoạt |
| `game_TM` | `game/game_TM/` | bản song song của một phần client (chế độ "cỗ máy thời gian"), đang được vài màn chiến đấu dùng |

## 3. Từ lúc mở game đến màn chính

```
main.lua            đặt đường dẫn, tắt cập nhật nóng (g.isRefresh = false)
  └► initer.lua     g.isOffline = true, tắt SDK; nạp config, const, data, manager, UI
      └► LoginProxy bỏ qua màn chọn server, tự đăng nhập vào server giả "S1"
          └► user.login, user.getUser, bag.bagInfo, ...   (đi qua máy chủ giả)
              │        lệnh đầu tiên cần save sẽ gọi loadState()
              └► MainScene    gắn nút GM (OfflineSupport.attach)
```

`loadState()` thử lần lượt file save, file `.bak`, rồi file `.tmp`. Nếu không file nào đọc được, hệ thống tạo nhân vật mới bằng `createNewbieState()`. Khi nạp được, hàm này còn sửa các lỗi save đã biết, bổ sung loại tiền còn thiếu và giữ nguyên mốc hồi thể lực.

## 4. Đường đi của một lệnh

Đây là phần lõi. Mọi thao tác cần máy chủ đều đi qua đường này.

```
1. Proxy          g.network:sendMsg("arena.challenge", callback, {...})
2. Network        xếp vào offlineQueue, trả lời ở khung hình sau, đúng thứ tự gửi
3. dispatch       tìm handlers["arena.challenge"], chạy trong pcall
4. handler        kiểm tra điều kiện, sửa save, trả bảng kết quả
5. OfflineDaily   onRpc: đếm nhiệm vụ ngày nếu handler không lỗi
6. callback       client nhận kết quả, tự cộng trừ tiền và quà, đổi màn hình
7. syncAfterRpc   chép dữ liệu đang chạy của client vào save
8. OfflineDaily   flush: đẩy tiến độ nhiệm vụ xuống client
```

**Khi có lỗi:**

| Tình huống | Hệ thống làm gì | Dấu vết trong `offline_trace.log` |
|---|---|---|
| Lệnh chưa có handler | trả `{}` | `FALLBACK` |
| Handler lỗi | trả `{}`; riêng nhóm `copy`, `forge`, `formation` và vài nhóm khác thì hiện thông báo và không gọi callback | `ERR_HANDLER` |
| Callback của client lỗi | gỡ các lớp chờ để màn hình không bị khoá, không chép dữ liệu vào save | `ERR_CB` |

Dòng `ERR_*` luôn được ghi. Các dòng khác chỉ được ghi khi có file `.enable_trace`.

**Tin máy chủ tự gửi (push).** Máy chủ thật có thể gửi tin mà client không hỏi, ví dụ túi đồ thay đổi. `emitPush(tên, dữ liệu)` giả lập việc này bằng cách gọi thẳng hàm client đã đăng ký cho tên đó. Lỗi trong hàm nhận bị `pcall` che, nên push sai dạng chỉ biểu hiện là màn hình không cập nhật.

**HTTP.** `Http.lua` không gửi gì ra mạng khi offline mà trả ngay một phản hồi rỗng.

## 5. Dữ liệu nhân vật

### Hai bản dữ liệu

| | `g.mainData` | Save (`getState()`) |
|---|---|---|
| Chủ | client | máy chủ giả |
| Dạng | đối tượng, có hàm tính chỉ số | bảng thường, ghi được ra JSON |
| Tồn tại | đến khi tắt game | lâu dài |

Hai bản được giữ khớp nhau như sau:

| Dữ liệu | Ai thay đổi | Vào save bằng cách nào |
|---|---|---|
| Tiền, thể lực, kinh nghiệm | client | `syncAfterRpc` chép số dư sau mỗi lệnh ghi |
| Cấp, bậc tướng, đội hình | thường là client | `syncAfterRpc` chép lại |
| Quà client tự phát | client, qua `rewardManager:addRewardByInfo` | hàm này được bọc bởi `ensureRewardManagerHook`; vật phẩm, tướng và thời trang được ghi luôn vào save |
| Vật phẩm trong túi | handler, qua `putItem` và `consumeBagTid` | ghi thẳng, rồi push cho client |
| Lượt đánh, tiến độ, quà đã nhận | handler | ghi thẳng vào nhánh riêng của chế độ |

Lệnh kiểu đọc (`.get...`, `.enter`, `...Rank`) không kích hoạt bước chép. Chuỗi lệnh nâng cấp liên tiếp được gộp, chép một lần sau 0,45 giây.

### Cấu trúc save

File là một đối tượng JSON, khoá luôn là chuỗi:

| Nhánh | Nội dung |
|---|---|
| `user` | tên, cấp, VIP, tiền, thể lực, mốc thời gian |
| `heros`, `bag_items`, `wornArms` | tướng, túi đồ, đồ đang mặc |
| `position`, `formation`, `partner`, `buddy` | đội hình |
| `copy_normal`, `copy_elite`, `copy_stars` | tiến độ phó bản |
| `dayTask` | nhiệm vụ ngày |
| `off...` (`offArena`, `offTower`, `offBabel`, ...) | trạng thái riêng của từng chế độ |
| `nextHid`, `nextItemId` | số cấp phát mã cho tướng và vật phẩm mới |

### Ghi an toàn

- `saveState()` chờ 1,5 giây rồi mới ghi, để nhiều lần gọi gộp thành một. Khi game chuyển xuống nền (bấm Home, có cuộc gọi), `ForegroundBackgroundUtil.lua` gọi `flushPendingSave()` để ghi ngay. Hệ thống không ghi khi đang tính trận.
- Khi ghi: viết ra `.tmp`, đổi file cũ thành `.bak`, rồi đổi `.tmp` thành file chính. Hỏng giữa chừng vẫn còn một bản đọc được.
- `commit(function(st, changes) ... end)` dùng cho việc vừa trừ vừa cho: nếu có lỗi, phần dở dang của lệnh đó được hoàn lại ngay trong bộ nhớ (`atomic`), thay đổi của các lệnh trước vẫn giữ.
- Tắt ứng dụng đột ngột có thể mất thay đổi của khoảng 1,5 giây cuối.

Ô save là bản sao của cả file: `omg3q_slot_1.json` đến `omg3q_slot_3.json` và `omg3q_slot_auto.json`. Mở một ô thì game thay save rồi tự tải lại. Tất cả nằm ở `/data/data/com.gs2.omg/files/`, gỡ game là mất.

## 6. Chiến đấu

```
Tướng, đồ, kỹ năng của người chơi ─► battle_unit.lua ─┐
                                                      ├─► battleRet ─► simulateBattleOutcome
Đội máy hoặc đội quái theo bảng ───► battle_foe.lua ──┘                       │
                                                                              ▼
                               FightProxy:simulateOfflineBattle (bộ máy của client, chạy ẩn)
                                                                              │
                          thắng khi appraisal == 50, kèm bản ghi trận ◄───────┘
                                          │
                   handler ghi kết quả và trả bản ghi; client phát lại trận từ bản ghi
```

- **Kiểu trận:** máy chủ giả tính trước rồi client phát lại (ví dụ Luận Võ), hoặc client tự đánh rồi báo kết quả bằng lệnh `...pass` (các phó bản). Ở kiểu thứ hai, handler đọc kết quả thật từ `FightReportCreater`.
- **Đối thủ:** `botBattle` dựng đội người chơi máy theo cấp và lực chiến; `buildMonsterTeamBattleRet` dựng đội quái từ bảng.
- **Boss dồn máu** (Phản Tặc, Boss Thế Giới, Phó bản Quân Đoàn): `fightHpPool` chạy một trận thật, lấy lượng máu Boss mất làm sát thương và trừ dần qua nhiều trận.
- Mỗi trận mô phỏng mất hơn 1 giây trên luồng chính.
- Nếu mô phỏng lỗi, `simulateBattleOutcome` quay về so lực chiến hai bên và ghi `WARN_SIM` vào log.

## 7. Thời gian và làm mới hằng ngày

Ngày mới bắt đầu lúc 0 giờ theo giờ máy, và hai bên cùng phải đặt lại:

| Bên | Cơ chế |
|---|---|
| Máy chủ giả | `resetDaily(bảng, giá trị đầu ngày)` so ngày đã lưu với `today()` mỗi khi chế độ được đọc, nên đúng cả khi game tắt qua đêm |
| Client | `TimeManager` hẹn giờ đến 0 giờ, rồi `FixedTimeRefreshDataManager` gọi hàm làm mới của từng `*Data` |

`dispatch` gọi `timeManager:setOffset(0)` ở mỗi lệnh, vì client chỉ hẹn giờ sang ngày sau khi biết giờ máy chủ. Vòng làm mới bọc từng chế độ trong `pcall`, một chế độ lỗi không chặn các chế độ khác.

Ngoại lệ: mùa của Thí Luyện Vương Giả đổi lúc 4 giờ sáng thứ Hai. Giới hạn lượt mua đọc từ bảng `vip` của game.

Vì dựa vào giờ máy, chỉnh đồng hồ thiết bị sẽ làm sang ngày sớm.

## 8. Tổ chức bên trong máy chủ giả

`OfflineServer.lua` tạo bảng `handlers`, nạp 33 file trong `offline/` theo thứ tự cố định, rồi cài thêm `OfflineBabelTower` và `OfflineDaily`.

- **Không gian tên chung:** mỗi file trong `offline/` mở đầu bằng `setfenv(1, require("system.OfflineServer"))`. Hàm không có `local` được mọi file trong đó dùng chung.
- **Thứ tự nạp có nghĩa:** ví dụ `hero` dùng lại handler của `formation`, nên `formation` phải nạp trước.
- **`OfflineBabelTower` và `OfflineDaily` là module riêng**, nhận các hàm cần dùng qua `install(ctx)`.

```
Lõi         save · live_sync · bag · new_player · bots · battle_unit · battle_foe
              ▲
Nhân vật    account · hero · formation · appearance · forge · forge_special · relics · swap
Chế độ      copy · copy_side · discover · soul_general · tower · arena · boss · mine
            twins · team_battle · guild · war · OfflineBabelTower
Kinh tế     shop · raffle · gifts · events · OfflineDaily
Khác        gm (hàm của bản mod gốc)
```

### Phần GM

- `OfflineSupport.lua` là bảng GM đang dùng: cộng tiền, cấp, vật phẩm, tướng và quản lý ô save. Quà đi qua `rewardManager` như quà thường.
- `OfflineLicense.lua`, `OfflineDebugUI.lua` và các hàm `gm*` thuộc bản mod gốc, có khoá của tác giả. Bảng GM cũ không còn được mở từ đâu; mã được giữ nguyên.
- `OfflineAccount.lua` (đăng nhập email, lưu lên mây của bản mod) chỉ mở được từ màn chọn server, và bản offline đã bỏ qua màn này.

## 9. Build và kiểm tra

```
build_raw/#2619.xapk (bản gốc, không sửa)      scripts/ (Lua đã giải mã)
              │                                         │
              └──────────► tools/build.py ◄─────────────┘
                           1. kiểm tra cú pháp toàn bộ Lua
                           2. thay assets/scripts/ trong APK chính
                           3. zipalign, ký bằng tools/dev.keystore
                                     │
                                     ▼
                     dist/com.gs2.omg.apk + 6 gói phụ
```

Lua trong APK mới không cần mã hoá lại, vì game đọc thẳng file không có header mã hoá. Sáu gói phụ chỉ ký một lần; sau đó mỗi lần sửa Lua chỉ cần cài lại APK chính.

| Kiểm tra | Phạm vi |
|---|---|
| `tools/build.py --check` | cú pháp mọi file Lua |
| `tools/test_server.py` | nạp cả máy chủ giả; tìm tên lạ, lệnh trùng, đầu file sai |
| `tools/test_*.py` còn lại | chạy mã thật của từng phần với client giả: nhân vật mới, thưởng, sát thương, quay thưởng, nhiệm vụ, sang ngày, tháp, ô save |
| `tools/test_game.py` | client gốc và máy chủ giả chạy thật trên máy tính (`tools/headless.py`), kể cả trận đấu: nâng cấp, quà, bảo vật, các chế độ, PvP |
| `tools/balance.py` | không phải bài kiểm tra: đo tỉ lệ thắng theo cấp và lực chiến |
| Thử trên máy ảo | những gì cần client thật: giao diện, callback, trận đấu |

`tools/luasrc.py` lấy mã theo tên hàm hoặc tên lệnh, nên các bài kiểm tra chạy đúng mã trong `scripts/` chứ không phải bản chép.

## 10. Giới hạn hiện tại

- **Chưa có máy chủ giả:** Chiến Trường Luyện Ngục (`trialRoad`, Lv85). Phần lớn sự kiện có thời hạn chỉ trả dữ liệu rỗng nên không có nội dung để chơi.
- **Số liệu ước lượng:** tỉ lệ và bảng rơi không có trong client, chỉ số Boss, sức đội người chơi máy.
- **Người chơi khác đều là máy:** bảng xếp hạng, quân đoàn và tổ đội được dựng sẵn.
- **Dữ liệu nằm ở máy người chơi:** save là JSON thường, không có chống sửa. Điều này chấp nhận được với game chơi một mình.
- **Lỗi dễ bị che:** `pcall` có ở nhiều nơi để game không đứng. Khi một nút bấm không có tác dụng, xem `offline_trace.log` trước.

## 11. Bắt đầu đọc mã từ đâu

1. `scripts/system/OfflineServer.lua`: hàm `dispatch`, đường đi của mọi lệnh.
2. `scripts/system/offline/save.lua`: `loadState`, `saveState`, `emitPush`.
3. `scripts/system/offline/boss.lua` cùng `scripts/game/modules/boss/BossProxy.lua`: một chế độ trọn vẹn, nhìn từ cả hai phía.
4. `scripts/system/offline/live_sync.lua`: cách tiền và đồ từ client vào save.
