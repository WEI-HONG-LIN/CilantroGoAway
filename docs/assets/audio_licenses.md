# 音效授權紀錄

每個外部音效或音樂素材一筆：檔名、來源、作者、授權條款、是否可商用。授權不明的素材不使用。

## 來源

| 來源 | 作者 | 授權 | 可商用 | 網址 |
|---|---|---|---|---|
| Kenney Impact Sounds 1.0 | Kenney (www.kenney.nl) | CC0 1.0 | 是，不必標示 | https://kenney.nl/assets/impact-sounds |
| Kenney RPG Audio | Kenney (www.kenney.nl) | CC0 1.0 | 是，不必標示 | https://kenney.nl/assets/rpg-audio |
| Kenney Music Jingles | Kenney (www.kenney.nl) | CC0 1.0 | 是，不必標示 | https://kenney.nl/assets/music-jingles |
| 自製（程式合成） | 本專案 | 專案自有 | 是 | — |

各素材包的 `License.txt` 隨原始壓縮檔保存在本機 `audio/source/licenses/`。

## 音效檔

| 檔名 | 使用的素材 | 授權 |
|---|---|---|
| `ui_click.wav` | Kenney Impact Sounds: impactWood_light_002.ogg；自製（程式合成） | CC0 1.0＋自製 |
| `ui_pause.wav` | 自製（程式合成） | 自製 |
| `tool_switch.wav` | Kenney Impact Sounds: impactWood_light_000.ogg, impactWood_light_003.ogg | CC0 1.0 |
| `ui_sign_drop.wav` | Kenney Impact Sounds: impactWood_light_002.ogg, impactWood_medium_001.ogg；自製（程式合成） | CC0 1.0＋自製 |
| `food_pickup.wav` | 自製（程式合成） | 自製 |
| `land.wav` | Kenney Impact Sounds: impactSoft_medium_001.ogg | CC0 1.0 |
| `land_meat.wav` | Kenney Impact Sounds: impactSoft_medium_003.ogg | CC0 1.0 |
| `land_noodle.wav` | Kenney Impact Sounds: impactSoft_medium_000.ogg；自製（程式合成） | CC0 1.0＋自製 |
| `land_leaf.wav` | Kenney Impact Sounds: impactSoft_medium_002.ogg；自製（程式合成） | CC0 1.0＋自製 |
| `drop_rejected.wav` | 自製（程式合成） | 自製 |
| `grab_chopsticks.wav` | Kenney Impact Sounds: impactWood_light_001.ogg, impactWood_light_004.ogg | CC0 1.0 |
| `grab_tweezers.wav` | 自製（程式合成） | 自製 |
| `scoop.wav` | 自製（程式合成） | 自製 |
| `discard.wav` | Kenney Impact Sounds: impactPlate_light_002.ogg；自製（程式合成） | CC0 1.0＋自製 |
| `misgrab.wav` | 自製（程式合成） | 自製 |
| `slip.wav` | 自製（程式合成） | 自製 |
| `splash.wav` | 自製（程式合成） | 自製 |
| `stir.wav` | 自製（程式合成） | 自製 |
| `hint_sniff.wav` | 自製（程式合成） | 自製 |
| `hint_bubble.wav` | 自製（程式合成） | 自製 |
| `tip_show.wav` | Kenney RPG Audio: bookFlip3.ogg | CC0 1.0 |
| `tip_check.wav` | 自製（程式合成） | 自製 |
| `level_clear.wav` | 自製（程式合成） | 自製 |
| `star.wav` | 自製（程式合成） | 自製 |
| `stamp.wav` | Kenney Impact Sounds: impactWood_heavy_002.ogg；自製（程式合成） | CC0 1.0＋自製 |
| `hotpot_boil.wav` | 自製（程式合成，`audio/source/sfx_build_ch3.py`，Python 標準函式庫；2026-12-26 第三章） | 自製 |
| `time_warning.wav` | 自製（程式合成，`audio/source/sfx_build_ch3.py`；2026-12-26 第三章） | 自製 |
| `knife_cut.wav` | 自製（程式合成，`audio/source/sfx_build_knife.py`，Python 標準函式庫；2027-01-01 3-2 刀） | 自製 |
| `knife_miss.wav` | 自製（程式合成，`audio/source/sfx_build_knife.py`；2027-01-01） | 自製 |
| `cut_refused.wav` | 自製（程式合成，`audio/source/sfx_build_knife.py`；2027-01-01） | 自製 |
| `knife_blocked.wav` | 自製（程式合成，`audio/source/sfx_build_knife.py`；2027-01-01） | 自製 |
| `cut_reveal.wav` | 自製（程式合成，`audio/source/sfx_build_knife.py`；2027-01-01） | 自製 |
| `stir_loop.wav` | 自製（程式合成，`audio/source/sfx_build_stir.py`，Python 標準函式庫；2027-01-02 連續攪湯聲） | 自製 |

## M6 程序生成音效（自製，無外部素材，2026-11-15）

| 檔名 | 來源 | 作者 | 授權 | 可商用 |
|---|---|---|---|---|
| `audio/sfx/land_<meat/noodle/leaf/default>_<table/ceramic/food>_<01–03>.wav`（36 個） | `audio/source/sfx_build_m6.py` 程序生成（Python 標準函式庫合成：低頻撞擊＋濾波噪音＋落點共鳴分音） | 本專案（Claude，遊戲邏輯程式 session） | 自製，專案所有 | 是 |
| `audio/sfx/discard_last.wav` | 同上：以既有 `discard.wav` 疊加升五度、升八度兩聲與閃亮尾音 | 本專案 | 同 `discard.wav`（Kenney CC0 1.0＋自製） | 是 |

- 響度：落地音效最響 50 ms 約 -19 dBFS（葉菜 -23），遊戲中再乘 0.7（-3 dB）；「叮」`discard.wav` 約 -14.8 dBFS，落地最大聲時仍比「叮」小 7 dB 以上（企劃書 4.4 要求至少 3 dB）。
- 起音：36 個落地音效與 `grab_chopsticks`、`grab_tweezers`、`scoop` 起音都 ≤ 10 ms（量測：0.1–7.5 ms），不需要裁切。
- 觸發規則已併入 `audio_trigger_table.md`。
