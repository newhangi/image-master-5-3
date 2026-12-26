# Antigravity 3D 灰模預演協議（Graybox Pre-vis Protocol｜步驟 1.5）

本章為階段二「表一步驟 1.5」的強制工程規格。凡觸發門控必做時，Antigravity 須嚴格依本協議建構、算圖與交付；不得任意簡化為手繪示意圖或純文字描述。

---

## 一、門控規則與雙態執行機制

### 門控判定（於階段一判定並於表一明示）
- **強制必做**：多牆面室內場景（教室、病房、會議室、辦公室、居家客廳等）、≥2 位角色正反打對話、單場景機位 ≥3 組、或包含越軸／大幅運鏡。
- **允許跳過**：純單鏡特寫、無固定空間地標的開闊外景、或非敘事抽象情緒畫面（跳過時仍須於表一步驟 1.5 明示「經 5.3 門控判定為單純場次，跳過 3D 灰模」）。

### 雙態執行機制
- **Antigravity 本機執行態（預設）**：直接依步驟 1 世界座標生成 `graybox/scene_spec.json` 與 **Three.js 單檔場景＋無頭瀏覽器批次算圖**（免裝 3D 軟體、同時產出本地互動預覽器 `viewer.html`）；若本機具備 Blender 且用戶指定進階物理光影，可切換 **Blender CLI (`bpy`)**。
- **外部純對話降級態**：若於無程式碼執行能力的環境中使用，步驟 1.5 自動輸出標準化「**Antigravity 3D 灰模指揮包**（完整 `scene_spec.json` ＋ 執行指令與五件套驗收標準）」，讓用戶一鍵貼回 Antigravity 執行。

---

## 二、座標轉換與鏡頭換算硬標準（零鏡像防呆）

世界座標為右手 Z-up（`+X=East, +Y=North, +Z=Up`）。轉換至 **Three.js（右手 Y-up）** 時，**必須**嚴格套用下列唯一映射公式，確保東西南北完全不翻轉：

- `three.x = world.X`（東為 `+X`）
- `three.y = world.Z`（垂直高度為 `+Y`）
- `three.z = -world.Y`（北為 `-Z`，南為 `+Z`）
- **驗算標準**：攝影機位於南側朝北（`-Z`）看時，東牆（`+X`）必在畫面右側、西牆（`-X`）必在畫面左側；反打朝南（`+Z`）看時，東牆必在畫面左側、西牆必在畫面右側。

**36mm 全片幅等效垂直視角（`vFOV`）換算公式**：
- **橫式 16:9**（36mm × 20.25mm）：`vFOV = 2 * atan(20.25 / (2 * lens_mm)) * (180 / PI)`（例：24mm ≈ 45.7°、35mm ≈ 32.3°、50mm ≈ 22.9°、85mm ≈ 13.6°）。
- **直式 9:16**（20.25mm × 36mm，長邊為垂直）：`vFOV = 2 * atan(36 / (2 * lens_mm)) * (180 / PI)`。

---

## 三、標準 `scene_spec.json` 資料契約（單一真相來源）

每個需預演的主場景須產出 `graybox/scene_spec.json`：

```json
{
  "project": "string",
  "aspect_ratio": "16:9 | 9:16",
  "units": "meters",
  "coordinate_note": "estimated | measured",
  "room": {
    "size_xyz": [6.0, 8.0, 3.0],
    "origin_description": "room floor center",
    "openings": [
      { "id": "east_window", "type": "window", "wall": "E", "center_xyz": [3.0, 0.0, 1.5], "size_wh": [4.0, 1.4] }
    ]
  },
  "primary_light": {
    "world_direction_from": "E",
    "position_xyz": [6.0, 0.0, 3.5],
    "target_xyz": [0.0, 0.0, 0.8]
  },
  "fixtures": [
    { "id": "west_bed", "center_xyz": [-1.4, 1.2, 0.35], "size_xyz": [1.0, 2.0, 0.7], "facing": "S", "headboard_end": "N" }
  ],
  "movable_props": [
    { "id": "wooden_stool", "relative_to": "west_bed footboard", "initial_xyz": [-1.4, -0.3, 0.25], "size_xyz": [0.4, 0.4, 0.5] }
  ],
  "characters": [
    { "id": "@Alex", "height_m": 1.72, "pose": "lying | sitting | standing", "anchor_xyz": [-1.4, 1.2, 0.7], "facing": "S", "gaze_target_xyz": [-1.4, -0.3, 1.1] }
  ],
  "interaction_axes": [
    { "id": "axis_main", "from": "@Alex", "to": "@Visitor", "camera_side": "E" }
  ],
  "cameras": [
    { "id": "Scene_N", "type": "empty_scene", "position_xyz": [0.0, -3.5, 1.5], "target_xyz": [0.0, 2.0, 1.3], "roll_deg": 0, "lens_mm": 24, "shot_size": "wide", "hide_characters": true },
    { "id": "CAM-A1", "type": "shot", "position_xyz": [1.6, -2.4, 1.45], "target_xyz": [-1.4, 0.6, 0.95], "roll_deg": 0, "lens_mm": 35, "shot_size": "medium", "hide_characters": false }
  ]
}
```

---

## 四、強制交付檔案與雙版本算圖規格

所有檔案統一輸出至專案目錄下的 `graybox/`，不得漏項：

1. **`graybox/scene_spec.json`**：完整場景與機位規格檔。
2. **`graybox/viewer.html`**：Three.js 單檔本地互動預覽器（內建機位切換選單、顯示當前 XYZ／目標點／焦段／vFOV，方便用戶拖曳微調後讀回座標）。
3. **`graybox/topdown_plan.png`**：俯視平面配置圖（高對比清楚標出 N／S／E／W 羅盤、原點 O、門窗與地標、家具朝向、人物與視線箭頭、180° 互動軸線、以及全部攝影機位置與視錐 Frustum）。
4. **`graybox/<CAM_ID>_annotated.png`（檢核版｜每個機位各一張）**：依目標比例（16:9 或 9:16）算圖，疊加地平線、三分線、左上角機位資訊（`CAM_ID` / 焦段 / 站位）以及角色 `@Name` 與牆面方位標籤 → **專供階段二用戶目測驗收與 Gate 1 對照，嚴禁上傳至 Google Flow**。
5. **`graybox/<CAM_ID>_clean.png`（純淨構圖版｜每個空景與機位各一張）**：**零文字、零框線、零輔助線、零方向箭頭**；全場採中性淺灰無貼圖幾何塊（門窗開口以明暗區隔）、單一固定方向主光＋柔和陰影、人物採簡化中性灰人體比例代理（頭＋軀幹＋四肢以明確辨識姿勢與朝向）；空景機位（`hide_characters: true`）隱藏人物代理 → **直接上傳至 Google Flow `Images` 作為幾何鎖定圖**。

---

## 五、灰模轉 Google Flow 防溢出規則（去灰模轉譯）

凡表三任一鏡或空景附加了 `<CAM_ID>_clean.png` 時，必須同時遵守：
- 該張灰模圖**計入 Nano Banana 3 單鏡 1–4 張附圖上限**（例：`1 張灰模圖 + 1 張空景材質圖 + 1–2 位角色`；超量先拿掉畫面中最小或背對鏡頭的角色，並於表二註明）。
- 英文提示詞必須包含**去灰模轉譯句**：
  ```text
  Use the attached 3D graybox render strictly as a structural guide for camera angle, perspective, spatial layout, scale, and occlusion. Completely replace all untextured gray blocks and mannequin placeholders with full [style] textures, natural human anatomy, exact specified clothing, and realistic cinematic lighting; leave zero gray clay or 3D mannequin appearance.
  ```
- 若屬「首尾幀控制（`First / Last Frame`）」，起點與終點可各自出一張對應灰模圖鎖定 `_Start` 與 `_End`。
- 凡有空間疑慮的機位一律先在步驟 1.5 灰模零成本調完，確認無誤才進 Google Flow 扣點生成。
