# 第三章第二批資產（海鮮粥、花生粉豬血糕）

**負責：** 04 3D 美術　**日期：** 2027-01-02　**對應：** 企劃書 3.6、7.5 (5)、7.8；`docs/levels/第三章關卡設計表.md` 3-4、3-5

## 1. Tripo 點數

| 項目 | 點數 |
|---|---:|
| 開工前餘額 | 2,590 |
| 參考圖（GPT 2.5 Sunflare，免費額度） | 0 |
| 3 個模型 × P1.0 Fast 35 | 105 |
| 3 個模型 × 貼圖 20 | 60 |
| **剩餘** | **2,425** |

三個模型生成時都確認設為 Private（付費方案、可商用）；證明留在本機 `art/source/licenses/tripo/`。判斷成果時對照網路上的真實料理照片（只留本機，不當 Tripo 輸入）。

## 2. 模型清單（`art/models/<dish_id>/`）

| 料理 | 來源 | 物件 | 尺寸（cm） | 面數 | 凸包點數 | 備註 |
|---|---|---|---|---:|---:|---|
| 海鮮粥 seafood_congee | Tripo | `food_fish_slice` | 3.07×5.5×1.34 | 2,975 | 30 | density 1.05 |
| 海鮮粥 seafood_congee | Tripo | `food_ginger_shred` | 3.3×4.0×1.31 | 2,974 | 19 | 貼圖降飽和 40%，density 0.8 |
| 海鮮粥 seafood_congee | Blender | `bowl_seafood_congee` | 16×16×7.5 | 3,072 | `-colonly` | 容器，略超過 3,000 |
| 海鮮粥 seafood_congee | 重用 | `food_shrimp`（3-1）、`food_oyster_a`／`_b`（2-4） | — | — | — | 只在關卡引用 |
| 花生粉豬血糕 pig_blood_cake | Tripo | `food_pig_blood_cake` | 7.5×2.5×2.0（糕體 4.65×2.44×2.0） | 2,884 | 37 | density 1.1；`Anchor_PigBloodCake_Under_01`～`03` 在糕面下 0.5 mm |
| 花生粉豬血糕 pig_blood_cake | Blender | `deco_peanut_powder_cover` | 4.69×2.42×0.58 | 1,016 | — | 撥開遮罩由程式處理（7.8） |
| 花生粉豬血糕 pig_blood_cake | Blender | `plate_pig_blood_cake` | 22×14×2.29 | 2,688 | `-colonly` | 由 `plate_gua_bao` 改 |

三個 Tripo 食物都有 `Anchor_*_Top/Side/Bottom_01`、`Buoyancy_01`～`04`、根節點 `density` 與 `dish_id`。Blender 原始檔與產生腳本在本機 `art/source/hard_batch2/`（`hard_batch2.blend`、`build_hard_batch2.py`），Tripo 原始 GLB 在 `art/source/seafood_congee/`、`art/source/pig_blood_cake/`。物理材質：豬血糕、蝦、魚片、蚵仔用 `food_meat`。
