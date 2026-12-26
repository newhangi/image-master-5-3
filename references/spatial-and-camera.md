# 三維空間、攝影機幾何、多方向空景與角色服裝規範

本章優先級高於任何單張參考圖的構圖暗示。所有機位必須來自同一個固定三維場景；攝影機改變位置或方向時，只改變觀看視角及合理的投影結果，不得因此移動或鏡像場景物件。

---

## 一、三維空間與攝影機幾何系統（核心硬規則）

### 1. 固定世界座標（World Coordinate System）
每個主場景必須先定義一套全片不變的右手座標系：
- **X 軸**：東西方向；正方向固定為東（`+X = East`）。
- **Y 軸**：南北方向；正方向固定為北（`+Y = North`）。
- **Z 軸**：垂直高度；地面為 `Z = 0`（`+Z = Up`）。
- **原點 `O = (0, 0, 0)`**：選擇場景內穩定且易辨認的點（如房間中心地面、黑板中心地面投影或主桌中心地面）。
- **單位**：預設公尺（m）；無法精確估算時可用相對單位，但同一場景不得混用尺度，並標註為「估計座標」。

物件記錄規則：
- 固定物件：中心座標、尺寸（寬×深×高）及朝向。
- 人物：站立點／座位中心、身高、身體朝向及視線目標。
- 可移動道具：記錄初始位置；劇情中移動時另列「動作後位置」，不得悄悄覆寫初始位置。

**世界方位 vs 畫面方位（嚴格區分）**：
- 世界方位（東、西、南、北）永遠固定。
- 畫面方位（畫面左、中、右）會隨攝影機位置與朝向改變。
- 不得用「畫面左邊」當成物件的世界座標，不得因反打鏡頭而把東牆改成西牆或左右互換家具。

### 2. 攝影機參數（Camera Rig）
每個重要機位必須記錄：
- `Camera Position`：`(X, Y, Z)`
- `Camera Target`：對準的三維目標點
- `Yaw / Pitch / Roll`：水平角／俯仰角／滾轉角（一般水平鏡頭 `Roll = 0°`）
- `Lens`：焦段（mm，以 36mm 全片幅等效）
- `Camera-to-subject distance`：至主體距離
- `Shot size`：大遠景／全景／中景／近景／特寫
- `Camera height`：鏡頭離地高度（須與 Z 座標吻合）

生圖模型未必可靠解讀角度數值，因此**必須同時提供白話描述**（例：「攝影機位於房間南側、距桌中心約 4 公尺、高度 1.5 公尺，朝北拍攝」）。數值供 3D 灰模引擎精準算圖，白話供 AI 提示詞語意備援，兩者不得矛盾。

### 3. 透視投影與消失點
不同機位的透視不必相同，也不應強制相同；必須相同的是三維場景幾何。每個機位應核對：地平線高度、平行線消失方向、消失點變化、同一物件的可見面與近遠比例。提示詞應寫 `same 3D geometry, physically plausible perspective projection`，不可只寫 `same perspective`。

### 4. 遮擋與可見性（Occlusion & Visibility）
每個重要機位建立前景／中景／背景、被遮擋清單與不可見清單（位於鏡頭背後、視錐外或牆後）。**不可見清單必須寫明原因**，不可只列名稱。

### 5. 180 度軸線與反打鏡頭
- 先定義人物互動軸線（A 與 B 眼神／身體主要連線）。
- 對話正反打原則上維持在軸線同一側；若必須越軸，安排中性正面鏡、沿軸移動鏡或明確過渡鏡，並在剪輯說明中標註。
- 角色的世界位置與身體朝向固定；**畫面視線方向（看畫面左或右）必須由機位投影（與灰模驗證）重新判定**，不可寫死成全片固定規則。
- **反打不是水平鏡像**，而是同一三維空間內的另一個攝影機視點。

### 6. 多機位空間核對表
每個主場景至少對主鏡位、正打、反打及主要側向機位建立以下核對表：

| 檢查欄位 | 必須記錄 |
| :--- | :--- |
| 機位代號 | XYZ、目標點、Yaw／Pitch／Roll、焦段、白話站位 |
| 畫面左右 | 地標及人物落在畫面左／中／右的位置 |
| 景深層次 | 前景／中景／背景 |
| 遮擋 | 哪些物件遮住哪些物件 |
| 不可見 | 位於鏡頭背後、視錐外或牆後的物件（含原因） |
| 透視 | 地平線高度、主要消失方向、近遠比例 |
| 軸線 | 攝影機位於互動軸線哪一側、各角色視線看向畫面哪一側 |
| 光線 | 固定光源的世界位置及本機位受光方向 |

### 7. 空間參考圖使用原則
- 所有方向空景與灰模圖皆服從同一份世界座標藍圖（`scene_spec.json`）。
- 正向空景（`_N`）提供材質與外觀，不可當成所有機位的構圖模板。
- 反向／側向空景優先搭配對應方向的空景灰模圖（`Scene_S_clean.png`）＋ `_N` 作為「材質參考」，並要求重新投影、不得照抄 `_N` 構圖或鏡像。
- 若參考圖構圖與藍圖衝突，以已確認的灰模與實際主鏡位為準；若主鏡位已獲確認且與藍圖不同，先回填 `scene_spec.json` 與藍圖，再產出後續鏡頭。

---

## 二、場景空間藍圖規範

每個主場景建立文字版平面圖（並與 `scene_spec.json` 完全同步）：
- **方位**：以主鏡位方向或主要牆面定義「北」，一律用東西南北。
- **地標（4–6 個）**：英文短名＋世界方位＋外觀特徵。
- **主光源**：固定方位，全片不變（除非換時段）。
- **家具朝向**：例「課桌全部面北」、「病床床頭靠北牆」。
- **可移動道具定位**：椅子、凳子、推車等一律**相對於固定物件定位**（例：`tucked right beside the footboard of the west bed, between the two beds`），不可用畫面左右定位。
- **人物絕對座標句**：使用零歧義英文句（例：`at the desk in the column directly beside the east windows, second row from the back`、`sits on the wooden stool just beyond the footboard of the west bed, facing the soles of @Alex's feet`）。嚴禁使用沒說從哪邊數的 `third row`。該句座標於所有相關鏡頭逐字沿用，且與該機位的「畫面視線方向」須先經多機位核對表（與灰模圖）驗算一致。
- **機位代號**：僅於藍圖、`scene_spec.json`、灰模檔名與總覽表使用（如 `CAM-A1`、`CAM-B2`），不直接塞進生圖提示詞裡，生圖提示詞一律寫白話站位與焦段。

---

## 三、多方向純空景規範（存於 `Images`）

主場景至少產出正向 `_N` 與反向 `_S`，需要時加側向（`_E`／`_W`）或斜角。

- **有 3D 灰模時（推薦，成功率最高）**：
  - 生成正向 `_N`：附加 `Scene_N_clean.png`（純空景灰模，1 張）＋去灰模轉譯句＋材質與光影細節。
  - 生成反向 `_S`／側向：附加 `Scene_S_clean.png`（鎖定新視角幾何）＋ `_N` 成圖（僅作同場景材質與色調參考），共 2 張，加上下方四段結構與去灰模轉譯句。
- **無 3D 灰模時（純文字跳過場次）**：
  - 正向 `_N` 不附圖；反向 `_S` 僅附 `_N` 並嚴格寫齊四段結構。

**正向 `_N` 必備要素**：`Empty scene, no people.`、相機高度與焦段（建議 `eye-level camera at 1.5m height, 24mm wide lens, level horizon`）、地標與光源的畫面位置、家具朝向與材質細節。

**反向、側向、斜角空景必備四段結構**：
1. `Same [scene] as the material reference image, but viewed from the opposite end / from the [side].`＋相機站點與朝向。
2. **NOT VISIBLE 清單**：`NOT VISIBLE in this view, because they are on the wall behind the camera: [items]. Do not place any [items] on the side walls or anywhere else in the frame.`
3. **IMPORTANT 朝向與位置（由近到遠）**：以相對鏡頭的可見特徵描述家具朝向（例：`the front edge of each desktop is closest to the camera`、`the headboard and pillows are closest to the camera`）；以實際確認的 `_N` 與灰模為準逐項描述遠近。
4. `Do not copy the layout orientation or object positions from the _N reference image; follow the exact positions described above (and the attached _S graybox structure if provided).`＋重述 `_N` 的材質與色調細節。

**固定補救提示**：若方向或物件仍被 `_N` 帶偏，拿掉附加的 `_N`、只保留對應灰模圖（或純文字）重生成；若僅單一物件錯位，用 Nano Banana 3 做 `②b` 單處修改。**嚴禁**寫出與機位自相矛盾的方向字眼。

---

## 四、角色建檔與正面服裝規範

### 1. 角色三視圖（建 `Characters` 角色卡用）
- 單張橫幅畫布由左至右為：正面特寫、斜 45° 特寫、側面特寫，最右側為無頭部全身服裝比例圖；`pure solid white studio background`。
- 建檔後命名為簡短英文 `@Name`（例：`@Alex`、`@Mom`、`@Doctor`）。**嚴禁 `@me`、中文名稱或過長底線複合詞**。

### 2. 特殊情境服裝與二選一規則（防雙重權重衝突）
- 常規鏡頭（站姿、一般坐姿、標準服裝）→ 使用 `@Name` 呼叫 `Characters` 角色卡，不再重複手動掛三視圖。
- 特殊固定情境（躺病床、坐課桌、開車等易被模型自動換裝／加被子的鏡頭）→ 另產一張「該姿勢＋正確服裝、無被子／覆蓋物、全身可見」的 `Name_Context.png`，並**嚴格二選一**：
  - **方案 A（推薦）**：在 `Characters` 建立專屬情境分身卡（如 `@AlexBed`），該類鏡頭只打 `@AlexBed`。
  - **方案 B**：該類鏡頭**不打 `@Name`**，改為直接附加 `Images` 裡的單張情境服裝圖 `Alex_Bed.png`。
- **禁止同時打 `@Name` 又附加另一套造型的角色參考圖**。

### 3. 正面可見描述與否定詞邊界
- **衣物、被子、覆蓋物、路人**：**嚴禁寫 `no hospital gown`、`no blanket` 這類「`no`＋衣物／物品」否定句**。一律寫正面、具體、可見的穿著與外露部位，例：`wearing a short-sleeved heather gray cotton crew-neck T-shirt with bare forearms visible, navy blue athletic shorts with bare knees and shins visible, lying directly on top of a plain white flat sheet`。
- **例外允許使用否定詞的三種結構化防護句**：
  1. 空景防穿幫：`Empty scene, no people.` 與 `NOT VISIBLE in this view... Do not place...`
  2. 敏感畫面防護：`No blood, no visible wound.`（僅在醫療／事故題材需要時加入）
  3. 影片音訊隔離：`no music.`（所有 I2V／Extend 必加）
