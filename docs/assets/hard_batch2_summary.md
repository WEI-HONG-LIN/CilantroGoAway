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

| 料理 | 來源 | 物件 | 備註 |
|---|---|---|---|
| 海鮮粥 seafood_congee | Tripo | `food_fish_slice` | 米白魚片，原始 3,029 面 |
| 海鮮粥 seafood_congee | Tripo | `food_ginger_shred` | 很細的薑絲一撮；貼圖太黃，Blender 降飽和 |
| 海鮮粥 seafood_congee | 重用 | `food_shrimp`（3-1）、`food_oyster_a`／`_b`（2-4） | 只在關卡引用，不複製 |
| 海鮮粥 seafood_congee | Blender | `bowl_seafood_congee` | 約 16 cm，共用回紋貼圖，碰撞 `-colonly` |
| 花生粉豬血糕 pig_blood_cake | Tripo | `food_pig_blood_cake` | 深色方塊＋竹籤，原始 2,884 面；加 `Anchor_PigBloodCake_Under_01`～`03` |
| 花生粉豬血糕 pig_blood_cake | Blender | `deco_peanut_powder_cover` | 貼在糕體頂面的薄殼，貼圖用刈包花生粉；撥開遮罩由程式處理（7.8） |
| 花生粉豬血糕 pig_blood_cake | Blender | `plate_pig_blood_cake` | 由 `plate_gua_bao` 改成長方形 |

規格同前：1 單位 = 10 cm、原點在底部中心、≤ 3,000 面、`-convcolonly` 凸包 ≤ 40 點、`Anchor_*`、會進粥的物件有 `Buoyancy_*`。清理與匯出在使用者電腦上進行，完成後在此補上實際尺寸與面數。
