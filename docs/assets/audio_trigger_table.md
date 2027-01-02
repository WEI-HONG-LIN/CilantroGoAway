# 音效觸發表

音效檔名就是事件 ID：`audio/sfx/<事件ID>.wav`（音效設計決定，依決策 D-20261023-03 的命名權責）。之後支援變體時用 `<事件ID>_01.wav`、`_02.wav`。程式播放時會隨機偏移音高 ±5%。

規格：16-bit、44.1 kHz、單聲道 wav；峰值 ≤ -1 dBFS；響度用 ITU-R BS.1770（LUFS）量測。

| 事件 ID | 觸發時機 | 匯流排 | 長度 | 響度 | 聲音 |
|---|---|---|---:|---:|---|
| `ui_click` | 按下任何木牌按鈕 | SFX（建議 UI） | 0.12 秒 | -20.0 LUFS | 木牌輕敲「叩」 |
| `ui_pause` | 打開暫停選單 | SFX（建議 UI） | 0.44 秒 | -21.0 LUFS | 柔和下降兩音 |
| `tool_switch` | 切換餐具 | SFX | 0.22 秒 | -21.0 LUFS | 餐具輕碰「喀啦」 |
| `ui_sign_drop` | 選關「售完」木牌開始晃動時（level_select.gd `_play_tag_drops()`，每塊木牌 tween_interval 結束時） | SFX（建議 UI） | 1.14 秒 | -21.0 LUFS | 售完木牌晃三下後掉落（從開始晃動時播放） |
| `food_pickup` | 拿起食物（點擊檢查或開始搬動） | SFX | 0.07 秒 | -21.0 LUFS | 輕「啵」 |
| `land` | 食物落地，找不到細分材質時 | SFX | 0.12 秒 | -21.0 LUFS | 通用軟落地（退回用） |
| `land_meat` | 肉類落地，音量依撞擊強度 | SFX | 0.11 秒 | -21.0 LUFS | 肉塊落地，軟軟的「噗」 |
| `land_noodle` | 麵條落地，音量依撞擊強度 | SFX | 0.13 秒 | -21.0 LUFS | 麵條濕軟「啪噠」 |
| `land_leaf` | 葉菜落地，音量依撞擊強度 | SFX | 0.15 秒 | -25.0 LUFS | 葉菜落地，很輕的「沙」 |
| `land_<材質>_<落點>_<01–03>` | 食物落地（M6，36 個）。材質取自物理材質 `resources/physics_materials/food_<材質>.tres`（meat／noodle／leaf／default）；落點用碰撞對象（或上層節點）的群組：`land_table`（桌面）、`land_ceramic`（碗、盤、醬碟、暫放盤）；FoodItem／FixedFood（飯）＝ food。落進湯裡不播（由 `splash` 處理）。變體不連續重複，±5% 音高，音量 = 撞擊強度 × 0.7；缺檔退回 `land_<材質>` → `land` | SFX | 約 0.1–0.15 秒 | 最響 50 ms 約 -19 dBFS（葉菜 -23） | 依材質與落點 |
| `drop_rejected` | 放不下（落點被擋住） | SFX | 0.23 秒 | -23.0 LUFS | 溫和低音「嘟嘟」 |
| `grab_chopsticks` | 筷子夾住香菜（M6 起改由 `ToolController.cilantro_plucked(piece, tool_id)` 觸發，命中鎖定的同一個畫格；±3% 音高，鑷子、湯匙相同） | SFX | 0.13 秒 | -20.0 LUFS | 木筷清脆「喀」 |
| `grab_tweezers` | 鑷子夾住香菜 | SFX | 0.22 秒 | -22.0 LUFS | 鑷子小「叮」（壓低高頻） |
| `scoop` | 湯匙撈起 | SFX | 0.35 秒 | -21.0 LUFS | 舀水「咕嚕」 |
| `discard` | 香菜飛進棄置碟、計數更新時（`cilantro_removed`）；4 秒內連續挑除每次升一個半音，最多 4 次，超過 4 秒歸零（M6） | SFX | 0.69 秒 | -18.0 LUFS | 清脆「叮！」挑除成功 |
| `discard_last` | 最後一株的「叮」（長版，M6）；缺檔退回 `discard` | SFX | 約 1.3 秒 | 同 `discard` | `discard` 疊加升五度、升八度與閃亮尾音 |
| `misgrab` | 誤夾蔥花或食物本體 | SFX | 0.32 秒 | -23.0 LUFS | 溫和滑掉「咻」 |
| `slip` | 碎葉從筷子滑掉 | SFX | 0.16 秒 | -24.0 LUFS | 碎葉滑掉「滋溜」 |
| `splash` | 東西掉進湯裡（`object_splashed`），音量依速度 | SFX | 0.34 秒 | -20.0 LUFS | 「噗通」 |
| `stir_loop` | 攪動湯時無縫循環（2027-01-02 起預設，`AudioDirector._update_stir_loop()` 專用 player）。湯匙速度比例 < 0.03 靜音、0.15 完全出聲；音量 = 0.3 + 速度 × 0.55 + 漩渦 × 0.15；音高隨速度 0.9→1.12；淡入 0.12 秒、淡出 0.18 秒；每次從循環的隨機位置開始；暫停時停住、恢復接著播 | SFX | 2.4 秒循環 | 最響 50 ms 約 -22 dBFS（遊戲再依速度調低） | 湯匙在湯裡划動的「唰——唰——」水流聲＋細小咕嚕聲（每 1.2 秒划一下） |
| `stir` | 備用：只在 `STIR_USE_LOOP = false` 時使用。攪動中每 0.3–0.6 秒一次，湯匙越快越密、越大聲、音高 0.9→1.12；湯匙速度比例 < 0.08 不出聲 | SFX | 0.45 秒 | -25.0 LUFS | 水流「唰」 |
| `hint_sniff` | 提示煙霧出現 | SFX | 0.36 秒 | -24.0 LUFS | 嗅嗅兩聲 |
| `hint_bubble` | 提示的香菜沉在湯底時，和 hint_sniff 一起播 | SFX | 0.47 秒 | -23.0 LUFS | 咕嘟冒泡 |
| `tip_show` | 教學紙條出現（音量 0.6） | SFX（建議 UI） | 0.22 秒 | -24.0 LUFS | 紙條「唰」 |
| `tip_check` | 教學紙條打勾 | SFX（建議 UI） | 0.42 秒 | -22.0 LUFS | 筆劃一勾＋小叮 |
| `level_clear` | 最後一株香菜挑完（`level_completed`） | SFX | 2.13 秒 | -17.0 LUFS | 木琴上行小號角＋閃亮鐘聲 |
| `star` | 結算星星落下（每顆一次） | SFX（建議 UI） | 0.49 秒 | -20.0 LUFS | 星星「叮」 |
| `stamp` | 結算蓋章 | SFX（建議 UI） | 0.25 秒 | -18.0 LUFS | 木章「咚」 |
| `hotpot_boil` | 會翻滾的湯（`boil_strength` > 0）出現時自動循環；音量隨 `get_boil_pulse()` 在 0.35–1.0 起伏；暫停時停、恢復接著播、離開關卡停止（`AudioDirector` 專用 player） | SFX | 4.0 秒（無縫循環） | 最響 50 ms 約 -24 dBFS（比挑除「叮」小約 9 dB） | 低沉咕嚕底聲＋細碎沸騰＋隨機冒泡「啵」 |
| `time_warning` | 限時剩 30 秒（`ScoringSystem.time_warning`，每局一次） | SFX | 0.75 秒 | 約 -16 dB（比「叮」小一點） | 木琴「叮咚」G5→E5 |
| `knife_cut` | 放開左鍵、刀往下切時（`ToolController.cut_started`，線劃過的每個食物一次；音高隨機 ±3%） | SFX | 0.26 秒 | 約 -21 LUFS（和夾取音同級） | 刀劃過餅皮的短「唰」＋刀碰盤的木質輕「咚」 |
| `knife_miss` | 刀的線沒劃過可以切的食物（`ToolController.cut_missed`） | SFX | 0.22 秒 | 約 -25 LUFS（最輕） | 揮空的輕風聲 |
| `cut_refused` | 線劃過的那塊太小、不能再切（`ToolController.cut_refused`） | SFX | 0.16 秒 | 約 -23 LUFS（和 drop_rejected 同級） | 刀壓在軟東西上的悶「嘟」（溫和） |
| `knife_blocked` | 拿刀去點香菜、誘餌或手上的食物（`ToolController.knife_blocked`；刀不能夾，不算誤夾） | SFX | 0.18 秒 | 約 -23 LUFS | 刀背輕碰的低「叮」（壓低高頻） |
| `cut_reveal` | 藏在潤餅裡的香菜從切面露出來（`LevelController.cilantro_revealed`） | SFX | 0.45 秒 | 約 -21 LUFS（比挑除「叮」小約 3 dB） | 往上滑的「啵」＋兩聲小木琴 C6→G6 |

## 音樂

| ID | 時機 | 匯流排 | 狀態 |
|---|---|---|---|
| `audio/music/menu.ogg` | 主選單與選關 | Music | 來源待定 |
| `audio/music/level.ogg` | 關卡循環 | Music | 來源待定 |
