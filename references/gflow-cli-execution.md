# Google Flow 雙引擎實拍執行規範（預設瀏覽器模式 × 選配 `gflow-cli`）

本文件規範階段三用戶確認「開始製作／直接出片」後的雙軌執行規則。

---

## 一、預設主線：Google Flow 瀏覽器端到端實拍（優先採用）

1. **真實動態演出優先（嚴禁簡報式替代）**：
   - 當用戶要求「開始製作／直接產出成片」時，**必須直接透過瀏覽器開啟 `https://flow.google.com/` 跑完完整流程**。
   - **人機協作斷點**：由用戶於開啟的 Flow 專案中手動登入 Google 帳號並批次拖曳／點選上傳 `_clean.png` 白模圖或外部素材；其餘生圖（Nano Banana 3）、首尾幀鎖定、`Omni 1.2 Flash`／`Veo 3.1` 動態影片生成與下載皆由 Agent 接手完成。
   - **嚴禁未經用戶同意擅自以靜態關鍵幀做 Ken Burns 推拉簡報充當成片**，避免浪費 3D 白模與喪失真實表演。
2. **精密產品與多道具鏡強制首尾幀防崩壞**：
   - 凡涉及精密家電外觀、開蓋／旋鈕狀態切換，或桌面上有多組餐盤／道具的鏡頭，優先從已確認首幀單圖編修產出**像素級鎖定尾幀**，改採 `First / Last Frame` 生成動態影片，防止 3D 產品變形崩壞或物件雙重重疊。
3. **點數與解析度省流策略**：
   - 空間疑慮一律先在步驟 1.5 灰模零成本調完；確認空間與首幀零穿幫後，高難度動作鏡可先以標準解析度／較短秒數驗證，確認無誤再跑 10–15s 長鏡與 1080p／4K 升頻。
4. **雙階段網頁修補優勢**：
   - `②b`：Nano Banana 3 靜態局部修補單一道具、服裝或光影。
   - `④b`：影片出現小穿幫時，優先在 Flow 畫布用 **Lasso 套索移除物件**或 **Camera Motion 微調運鏡**，不必整段重抽。

---

## 二、預設關閉選配：`gflow-cli` 終端機批次加速引擎

> **觸發條件**：預設**不啟用**。僅在「用戶明確要求批次跑片（例如 6–12 鏡長片）且本機已完成 `gflow-cli` 安裝與本人登入授權」時使用。

### 1. 風險與授權邊界（誠實揭露）
- **`gflow-cli`**（上游開源專案 [`ffroliva/gflow-cli`](https://github.com/ffroliva/gflow-cli)，MIT License）屬於非官方社群工具，底層透過本地 Playwright Chromium 操作 Flow 網頁。
- **嚴禁代簽授權**：`gflow auth login --browser chrome` 與 `gflow auth accept-upload-terms` 必須由帳號本人親自執行，Agent 絕不得代點或繞過。
- **無縫降級原則**：若遇到登入過期、CAPTCHA、網頁改版選取器失效、或需要 `④b` Lasso 視覺修補時，**立即停用 CLI、保留已備妥的提示詞與素材，無縫降級回預設瀏覽器模式**。

### 2. 啟用前環境檢查（唯讀指令）
```bash
which gflow && gflow auth status && gflow credits user
```
若未登入或報錯，直接改走瀏覽器模式或請用戶本人執行一次登入。

### 3. 模型與模式參數矩陣（強制防呆規則）

| CLI 模型代號 | 適用定位 | `r2v` 參考上限 | `--duration` | `--resolution` | 注意事項 |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **`veo-lite`** | 單首幀 `i2v` 與雙角色 `r2v` 主力 | 3 張 | `4`/`6`/`8`（預設 `8`） | **嚴禁傳入**（傳了會 exit 11） | 性價比最高 |
| **`veo-fast`** | 動態複雜度較高鏡頭 | 3 張 | `4`/`6`/`8` | **嚴禁傳入** | 送件前以 `gflow models` 確認可用性 |
| **`veo-quality`** | 關鍵主視覺鏡頭 | **不支援 `r2v`** | `4`/`6`/`8` | **嚴禁傳入** | 僅限 `t2v` / `i2v`，點數高 |
| **`omni-1.2-flash`** | 變動秒數、`9:16` 短片、`360p` 走位預演 | **7 張** | **`3..15` 逐秒**（首尾幀上限 `10s`） | `360p`（預演）或 `720p` | 支援 `video edit` 與多素材參考 |

**三大必守參數鐵律**：
1. **必帶 `--aspect`**：`gflow-cli` 預設 `--aspect` 為 **`9:16`**，橫式專案**務必顯式傳 `--aspect 16:9`**。
2. **必帶 `--max-credits`**：每筆計費呼叫都必須帶明確上限（例 `--max-credits 10`），防止點數暴走。
3. **無 `--negative-prompt` / `--seed`**：絕不虛構不存在的旗標；排除項目一律依 5.3 規則寫進提示詞內，視覺一致性靠首幀（`-i`）、首尾幀（`-i` + `-e`）、參考圖（`--ref`）與角色卡（`--reference-entity`）鎖定。

### 4. 常用批次指令範本
```bash
# 單首幀 i2v（跨鏡切景別優先，留空 -e 防變形）
gflow video i2v "<獨立英文 I2V 提示詞，結尾含 no music.>" \
  -i work/stills/shot_01.jpg \
  --aspect 16:9 --model veo-lite --count 1 --max-credits 10 \
  --project "<PROJECT_ID>" --out-file work/clips/shot_01.mp4 --json

# 同機位首尾幀（精密產品狀態切換、多道具防崩壞）
gflow video i2v "<狀態過渡英文提示詞，結尾含 no music.>" \
  -i work/stills/shot_02_start.jpg -e work/stills/shot_02_end.jpg \
  --aspect 16:9 --model veo-lite --count 1 --max-credits 10 \
  --project "<PROJECT_ID>" --out-file work/clips/shot_02.mp4 --json

# Omni 1.2 Flash 360p 低點數走位預演（確認動線再跑 720p）
gflow video i2v "<動作提示詞，結尾含 no music.>" \
  -i work/stills/shot_03.jpg \
  --aspect 16:9 --model omni-1.2-flash --duration 6 --resolution 360p \
  --max-credits 12 --project "<PROJECT_ID>" --out-file work/drafts/shot_03_360p.mp4 --json

# 1080p 升頻（避免誤觸 --scale 4k 額外扣點）
gflow video upscale "<MEDIA_ID>" --scale 1080p
```
- **圖片輸出副檔名提醒**：Flow CDN 回傳靜態圖為 JPEG，呼叫 `gflow image` 時 `--out-file` 一律用 `.jpg` 並從 `--json` 讀取 `local_path`。
