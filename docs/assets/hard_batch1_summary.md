# 高難度第一批三道料理建模總清單（3D 美術，2026-12-25）

> 企劃草案：[香菜退散 高難度章節與新料理企劃（草案）](https://claude.ai/artifact/9SFUryTQC1KhLqPe7siwvU)。使用者 2026-12-25 選定第一批：泰式涼拌海鮮、潤餅、麻辣火鍋。
> dish_id 與物件 ID 都是 3D 美術的提案，待遊戲企劃確認後登記到企劃書 3.1。
> 模型、原始檔、預覽圖只在本機（決策 D-20261023-02）。

## 1. 點數

| 項目 | 數量 | 點數 |
|---|---:|---:|
| 參考圖（GPT Image 2，每個物件 2 張） | 14 批 28 張 | 0（免費額度） |
| Tripo 生成 3D（Smart Mesh P1.0、三角面 3000、Private） | 14 | 490 |
| 貼圖（Texture） | 14 | 280 |
| **合計** | | **770** |

開始前 3,200 點，用完剩 **2,430** 點。

## 2. 模型清單（`art/models/<dish_id>/`）

| 料理（暫定 dish_id） | 可互動食物 | 誘餌 | 容器 |
|---|---|---|---|
| 泰式涼拌海鮮 `thai_seafood_salad` | food_shrimp、food_squid_ring、food_tomato_wedge、food_red_onion | decoy_celery_sprig（芹菜葉）、decoy_culantro（刺芫荽） | plate_thai_seafood_salad（22 cm，`plate_gua_bao` 放大） |
| 潤餅 `runbing` | food_runbing_roll（合起來的一段）、food_runbing_wrapper（打開的餅皮，Blender 做）、food_cabbage_shred、food_egg_ribbon、food_tofu_strip | — | plate_runbing（18.8×12.4 cm，`plate_century_egg_tofu` 放大） |
| 麻辣火鍋 `mala_hotpot` | food_duck_blood、food_enoki、food_fish_dumpling | decoy_crown_daisy（茼蒿） | pot_mala_hotpot（24 cm 不鏽鋼鍋，雙耳，Blender 做） |

尺寸（cm）：蝦 4.5、透抽圈 3.5、番茄角 4.0、紫洋蔥 4.5、芹菜葉 4.5、刺芫荽 6.0、潤餅段 6.0（直徑 5.6）、餅皮 14×10、高麗菜絲 4.5、蛋絲 4.5、豆干絲 4.5、鴨血 2.8、金針菇 7.0、魚餃 4.5、茼蒿 5.0。參考：香菜整株 2.85。

共通規格：1 單位 = 10 cm、原點在底部中心、食物 ≤ 3,000 三角面、葉子 ≈ 600、貼圖 512²；每個物件都有 `-convcolonly` 凸包（≤ 40 個頂點，避免先前「凸包點數太多造成抖動」）、`Anchor_<物件>_Top_01／Bottom_01`（非葉子另有 `Side_01`）、`Buoyancy_01–04`；根物件自訂屬性 `density`、`dish_id`。容器碰撞 `-colonly`。

原始檔：`art/source/hard_batch1/hard_batch1.blend`（三道共用；raw／food／containers 三個集合；用 Blender 5.3 存檔，5.2 打開會有版本提示）。參考圖與 Tripo 原始檔在 `art/source/<dish_id>/ref_*.png`、`tripo_*.glb`。預覽：`art/source/hard_batch1/preview_*.png`。

## 3. 需要接手的事項

### 06 遊戲邏輯程式
1. 匯入與組裝 FoodItem 場景；`-convcolonly` 搬到 RigidBody 底下。
2. **透抽圈有 4 片管壁凸包**（`food_squid_ring_wall1–4-convcolonly`），全部放在同一個 RigidBody 下，中間的洞才是空的。
3. **潤餅打開**：建議做法是把 `food_runbing_roll` 換成 `food_runbing_wrapper`＋三種內餡團（換模型，不做真的展開動畫）；餅皮上有 `Anchor_RunbingWrapper_Top_01／02` 可放香菜碎葉。
4. **火鍋紅湯**：預覽的灰階圖中，香菜和紅湯的亮度差偏小，湯色定案時要用 3.5 的邊緣光補足 0.25。翻滾對流與冒泡是企劃草案的新難點。
5. 建議密度：蝦 1.05、透抽圈 1.05、番茄 1.0、紫洋蔥 0.95、潤餅段 0.9、餅皮 0.6、高麗菜絲 0.8、蛋絲 0.9、豆干絲 1.0、鴨血 1.05、金針菇 0.9、魚餃 0.95、葉子誘餌 0.7。

### 03 關卡設計
1. 三種新誘餌是刻意和香菜相像的「高難度誘餌」，只能靠葉形分辨：
   - 貼圖灰階中位數：芹菜葉 0.49、茼蒿 0.42、刺芫荽 0.33。香菜亮綠 0.44、深綠 0.35。
   - 分辨方式：芹菜葉有粗的淺綠空心莖；茼蒿比香菜大將近一倍、莖粗；刺芫荽是細長全緣鋸齒葉。
2. 魚餃是直立擺放（摺邊朝上），和水餃一致。

### 02 遊戲企劃
1. 確認 dish_id、物件 ID、掛點名稱並登記到企劃書 3.1。
2. 新誘餌（芹菜葉、刺芫荽、茼蒿）是否列入誘餌清單，以及第一次出現時的說明文字。
3. 每種食物目前只有一個造型；需要第 2 種造型時，用 Blender 從同一個模型改，不必再花 Tripo 點數。

### 08 QA
1. 在 Godot 裡確認碰撞、浮力取樣點、掛點方向。
