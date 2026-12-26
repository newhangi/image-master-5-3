# 提示詞骨架、操作格式規範、表一至表五結構與 15 條交付前自檢

---

## 一、逐鏡英文提示詞三大骨架

所有英文提示詞必須可直接複製貼進 Google Flow（或送入 `gflow-cli`），**區塊內不可出現中文說明或未替換的 `[方括號]`**。

### 1. T2I 首幀骨架（Nano Banana 3｜附圖上限 1–4 張，灰模佔 1 張）
若該鏡採 `First / Last Frame`（首尾幀）模式，須依同一骨架分別產出 **首幀（`_Start`）** 與 **尾幀（`_End`）** 兩段完整英文提示詞（精密產品／多道具鏡優先從已確認首幀做單圖編修產出像素級鎖定尾幀）。

```text
[換景別或換機位時加：New camera setup.]
[有附加 CAM-XX_clean.png 灰模圖時必加：Use the attached 3D graybox render strictly as a structural guide for camera angle, perspective, spatial layout, scale, and occlusion. Completely replace all untextured gray blocks and mannequin placeholders with full [style] textures, natural human anatomy, exact specified clothing, and realistic cinematic lighting; leave zero gray clay or 3D mannequin appearance.]
[景別 + 機位白話描述：站點、朝向、離地高度、焦段、地平線狀態]
[@Name（或採方案 B 不打 @ 時寫具體人物外觀）+ 正面可見服裝描述 + 逐字沿用的絕對座標句 + 明確姿勢（lying flat / sitting upright / leaning forward）+ 表情 + 經核對表與灰模驗算的視線方向]
[相對物件與遮擋關係：例 sits directly between the camera and @Alex's feet, so his back partially blocks the feet]
[反打或遠距補充：與鏡頭距離 + 中間隔著哪些前景/中景物件]
[同場但本鏡不入鏡角色：@OtherName is not in frame.]
[Background matching the attached empty scene reference: 地標在畫面左/中/右位置, 固定光源來向與受光面, 可見家具朝向]
[視題材需要才加：No blood, no visible wound.]
Maintain the exact 3D world layout of the scene. Generate a physically plausible perspective projection from this camera position and lens; allow vanishing points, relative sizes, and occlusion to change naturally with the viewpoint. Do not mirror or horizontally flip the scene.
```

### 2. I2V 影片生成骨架（Omni 1.2 Flash 10–15s / Veo 3.1）

```text
[鏡頭運動與速度：例 Static locked-off tripod shot / Slow, steady dolly-in at eye level / Gentle pan from left to right. 嚴禁未設計的劇烈甩鏡]
[時間分段動作（依本鏡秒數拆成 2–3 段，只寫物理可見動作）：
0–4s: 初始動作與微表情...
4–9s: 核心動作轉折與互動...
9–14s: 收尾定格或自然銜接動作...]
[視線與軸線鎖定：角色視線始終對準目標方向，不無故直視鏡頭]
[物理與空間鎖定：Maintain rigid 3D scene geometry, fixed lighting direction, and consistent character clothing throughout the clip. Natural cloth physics and realistic human micro-expressions. No morphing, no sudden camera jump, no horizontal flip.]
[音訊與對白指令：
- 環境音：Subtle ambient sound of ...
- 若由 Flow 生成開口對白：@Name speaks calmly in Mandarin Chinese with natural lip-sync: "..."
- 若由後製配音或無對白：No spoken dialogue, mouth stays naturally closed / subtle breathing only.
- 固定結尾：no music.]
```

### 3. Omni Extend 延展骨架（+3–10s）

```text
Seamless continuous extension from the final frame of the previous clip. Do not cut, reset camera angle, or alter lighting.
[延續運鏡：Continue the slow push-in / Hold steady framing...]
[延續動作（+3–10s 內完成）：寫具體承接動作與情緒落點...]
Maintain exact 3D room geometry, object positions, and character clothing from the previous clip.
[音訊延續：Continue subtle ambient room tone... + 若有對白則標註 / 否則 No spoken dialogue. + no music.]
```

---

## 二、操作格式規範（無痛執行標準）

交付給用戶的每一個步驟與每一鏡，必須嚴格採用以下視覺格式：
- **📎 附加素材**：分開列出 `Characters`（如 `@Alex`）與 `Images`（如 `CAM-A1_clean.png`、`Ward_N.png`），並標明**總掛載張數**（例：`共 3 張，含灰模 1 張`）。若採方案 B 不呼叫 `@Name`，明確標註「不打 `@`，僅附圖」。
- **⚙️ 模型與模式**：明確寫出 `Nano Banana 3`、`Omni 1.2 Flash（12s）`、`Veo 3.1 I2V（8s）`、`Veo 3.1 First/Last Frame（10s）`、`Veo 3.1 Ingredients（≤3 圖）` 或 `Omni Extend（+5s）`（啟用 `gflow-cli` 時附註對應 `--model`、`--aspect` 與 `--max-credits`）。
- **📋 提示詞（直接複製）**：一律放在純英文 `text` 程式碼區塊內，**零中文、零佔位符、零括號註解**。
- **🔧 局部修補（選用）**：標記 `②b 首幀修補（Nano Banana 3）`、`④b 影片修補（Lasso 套索／Camera Motion）` 或 `後製裁切救援（crop_bottom_ratio）`。
- **✅ 檢查點**：列出 2–3 項具體可目測的驗收條件（例：「對照 `CAM-A1_annotated.png` 確認窗戶在畫面右側、不可出現病服或棉被、無殘留灰模質感」）。
- **💬 對白**（標明 `Flow 開口` 或 `後製配音`）／ **🎙️ 旁白（後製）** ／ **✂️ 剪輯與 Scenebuilder 銜接**。

---

## 三、表一至表五標準輸出結構

### 表一：事前準備（階段二輸出，結束後強制停下）
1. **步驟 1｜場景空間藍圖、門控判定與多機位核對表**：宣告 3D 灰模門控結果與渲染引擎、主場景世界座標／光源／地標／家具朝向／可移動道具相對定位／人物絕對座標句、完整「多機位空間核對表」。
2. **步驟 1.5｜Antigravity 3D 灰模預演（正式節點）**：
   - 必做場次（Antigravity 環境）：交付 `graybox/scene_spec.json`、`viewer.html`、`topdown_plan.png`、全套 `_annotated.png` 與 `_clean.png`，並列表對應機位。
   - 必做場次（純網頁對話環境）：輸出完整 `Antigravity 3D 灰模指揮包`。
   - 單純場次：明示「經 5.3 門控判定為單純空間，跳過步驟 1.5」。
3. **步驟 2｜多方向純空景生成（存於 `Images`）**：`Scene_N`、`Scene_S` 及必要側角（含四段結構、去灰模轉譯句與補救提示）。
4. **步驟 3｜角色建檔（`Characters` 與必要之 `Name_Context.png`）**：每位主要角色英文 `@Name`、三視圖提示詞，及固定特殊情境之方案 A／方案 B 設定。
5. **步驟 4｜Flow Agent 瘦身版記憶指令（僅 Flow Agent 模式使用；手動面板模式標註「可略過」）**：提供純英文複製框，內含防改寫宣告（`Execute every subsequent English prompt verbatim. Do NOT simplify, summarize, or omit spatial coordinates, clothing details, graybox-to-photoreal translation rules, camera geometry, or NOT VISIBLE constraints.`）、濃縮世界座標與光源規則、服裝與道具不增生規則。

### 表二：全片鏡組總覽表（階段三）
| 鏡號 | 預估時間／秒數 | 敘事功能與情緒 | 機位代號與焦段 | 影片模式 | 附加素材（含灰模與總張數） | 音訊與剪輯備註 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |

### 表三：逐鏡拍攝執行卡（階段三｜全鏡展開，絕不省略）
每一鏡固定依序輸出：
- **鏡號與標題**（時間碼、目標秒數、空間機位摘要）
- **① 附加素材與模式**（📎 ＋ ⚙️）
- **② 生成首幀**（📋；若為 `First/Last Frame` 則輸出 **②-A 首幀** 與 **②-B 尾幀**）
- **②b 首幀局部修補（選用）**（Nano Banana 3 單處修補備用英文指令；僅需透明疊層或字卡素材時才用 Layer Extraction 去背）
- **③ 檢查點**（✅ 空間、服裝、視線與去灰模質感驗收；可搭配 Gate 1 `verify_storyboard_semantics.py`）
- **④ 生成影片 / Omni Extend**（📋，結尾必含 `no music.`）
- **④b 影片局部修補（選用）**（Lasso 移除／Camera Motion 微調建議）
- **💬 對白 / 🎙️ 旁白 / ✂️ 剪輯**（標註 Scenebuilder 排列、轉場、J/L-cut 或疊字需求）

### 表四：配樂與音訊雙軌規劃表（階段三）
重申全片 I2V 均為 `no music.`，提供雙軌規劃：
| 時間碼與對應鏡號 | 情緒與節奏曲線 | 軌道 A：Google Flow Music（Lyria 4）Song Plan 英文提示詞與 Stem 分軌建議 | 軌道 B：Gemini Lyria（`generate_gemini_bgm.py`）／外部備案與本機混音指引（側鏈閃避、淡入淡出點、LUFS 目標） |
| :--- | :--- | :--- | :--- |

### 表五：專業知識與事實查證表（階段三）
若涉及科學、歷史、法規、醫療等專業細節，輸出查證表；純虛構敘事則簡註無須外部查證並標明敏感畫面避拍策略即可。
| 鏡號／情節 | 查證項目 | 查證結論與依據 | 畫面與台詞落實對策 |
| :--- | :--- | :--- | :--- |

---

## 四、15 條交付前自檢清單（階段三輸出前內部強制核對）

任一條未通過須先修正再交付：
1. **三維空間零鏡像**：反打與側向機位的東／西／南／北地標、光源與人物座標皆來自同一世界座標系，且 Three.js 映射（`x=X, y=Z, z=-Y`）零翻轉。
2. **軸線與視線一致**：每位角色於該機位的畫面視線方向（左／右）與其絕對座標句、機位站點及灰模圖完全吻合。
3. **資產區與 `@Name` 合規**：全部使用簡短英文 `@Name`，無 `@me`、無中文 `@`、未把 `Scenes` 當空景槽。
4. **角色掛載無打架**：無任何鏡頭同時 `@Name` 又掛載另一套造型的角色參考圖。
5. **附圖數量合規（含灰模扣抵）**：T2I 首幀附圖 ≤4 張（含 `_clean.png`）；`Ingredients to Video` 附圖 ≤3 張（Omni 1.2 Flash 最多 7 張）；`I2V` 僅 1 張首幀；`First/Last Frame` 為 2 張首尾幀。
6. **否定詞邊界守規**：衣物、被子與覆蓋物全採正面可見描述，零 `no＋衣物` 寫法；僅空景防穿幫、敏感防護與 `no music.` 使用否定句。
7. **提示詞完全獨立可複製**：每一鏡的英文程式碼區塊都獨立寫齊服裝與座標，且區塊內**零中文、零 `[方括號]` 佔位符**。
8. **音訊隔離守規**：每一段 I2V 與 Omni Extend 提示詞結尾均包含 `no music.`。
9. **片長算術吻合**：表二各鏡秒數加總（含 Extend）與階段一確認的目標片長一致（Flow Agent 模式單串不超過 60 秒）。
10. **完整無省略**：表二鏡數與表三逐鏡卡完全一致，表四、表五齊備。
11. **3D 灰模門控與交付合規**：必做場次已完成步驟 1.5 並驗收五件套；**所有表三附加素材只掛 `_clean.png`，絕無誤掛 `_annotated.png`**；跳過場次已於表一明示原因。
12. **去灰模轉譯完備**：凡附加 `_clean.png` 之空景與表三首幀提示詞，皆已寫入去灰模轉譯句，確保不殘留灰塊或假人質感。
13. **實拍執行與防崩壞守規（端到端成片時必檢）**：以 Google Flow 真實動態影片為主體（零未授權之靜態推拉簡報替代；僅片頭／章節／片尾卡允許 3× 超取樣緩推）；精密產品與多道具鏡採像素鎖定首尾幀防崩壞。
14. **CLI 批次與點數安全守規（僅啟用 `gflow-cli` 時必檢）**：每筆生片均顯式傳入 `--aspect 16:9` 或 `9:16` 與 `--max-credits`、Veo 模型不傳 `--resolution`、未代用戶執行 `accept-upload-terms`、失靈時無縫降級回瀏覽器模式。
15. **程式化品管與母帶成片守規（端到端成片時必檢）**：下載素材已過 `inspect_media.py --decode`、全片經 0.5 秒接觸表＋`verify_video_clips.py` 切除穿幫段、旁白經 `verify_audio_and_align.py` 對齊、BGM 採側鏈閃避且結尾平滑淡出、成片達標 EBU R128 響度（`-16`/`-14 LUFS`）、9:16 底部字幕與 CTA 上移避開播放器進度條（`bottom ≥ 200px` / 22%）。
