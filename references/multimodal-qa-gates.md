# 四道程式化多模態品管閘門與逐幀審片規範

所有腳本皆位於本技能目錄的 `scripts/` 下（執行多模態 Gemini 查驗時需先設定 `~/.config/google-flow/.env` 內的 `GEMINI_API_KEY`；若未設定，則跳過遠端 Gemini API 查驗，改以本地 `inspect_media.py --decode` ＋ 0.5 秒接觸表目測審片完成把關，不阻塞工作流）。

---

## Gate 1｜生片前分鏡圖雙重把關（0 影片點數損耗）

在花費任何影片點數前，對所有已生成的首幀／尾幀執行：
1. **5.3 空間與灰模對照**：對照 `graybox/<CAM_ID>_annotated.png`，核對牆面東西南北、角色位置與視線、正面服裝、無殘留灰模質感。
2. **程式化語意與安全區查驗（選用，需 `GEMINI_API_KEY`）**：
   ```bash
   uv run --with "google-genai>=2.33.0" python3 scripts/verify_storyboard_semantics.py \
     --genre history-doc \
     --manifest work/semantic_manifest.json \
     --out-json work/semantic_qa.json
   ```
   - 攔截：科學／歷史／劇情時序錯誤、跨鏡道具／服裝跑掉、AI 亂碼文字、以及 `16:9` 下緣或 `9:16` 手機底部 22% 安全區被主體遮擋。
   - 未通過者優先以 `②b` 靜態局部修補或重抽首幀，絕不帶病生片。

---

## Gate 2｜下載即驗解碼（每支影片必跑，零網路／零成本）

每下載完成一支 Google Flow 影片，立刻驗證容器與影格完整性：
```bash
python3 scripts/inspect_media.py work/clips/shot_01.mp4 --decode
```
確保無截斷檔、無解碼錯誤，並記錄實際解析度、幀率與秒數。

---

## Gate 3｜合片前動態去穿幫（0.5 秒接觸表 ＋ 起／中／尾關鍵幀查驗）

嚴禁無腦串接原始下載素材！進入剪輯前必跑雙軌檢查：

1. **5.3 硬規則：0.5 秒間隔抽幀接觸表目測審片**
   - 用 FFmpeg 以 `fps=2`（每 0.5 秒一幀）為每支實拍片段產出接觸表（`tile=4x4` 或 `5x4`）檢視每一拍動態：
     ```bash
     ffmpeg -y -i work/clips/shot_01.mp4 -vf "fps=2,scale=480:-2,tile=4x4" work/qa/shot_01_contact.jpg
     ```
   - 果斷記錄需裁切的時間區間，**切除手部多指／穿幫、產品變形、道具雙重重疊、情緒跑掉或空白拖戲段**。
2. **程式化動態關鍵幀與切點連貫性查驗（選用，需 `GEMINI_API_KEY`）**：
   ```bash
   uv run --with "google-genai>=2.33.0" python3 scripts/verify_video_clips.py \
     --manifest work/clip_qa_manifest.json \
     --out-json work/clip_qa_report.json
   ```
   - 自動抽取保持比例的起／中／尾關鍵幀，核對單鏡內角色／道具穩定度，以及 `Clip N 尾幀 → Clip N+1 首幀` 切點連貫性（嚴重穿幫會回傳 `exit code 3` 擋下合片）。

### 瑕疵分層處置優先序（省點數原則）
1. **純頭尾拖戲或末尾穿幫**：直接於剪輯時間軸 `trim` 截短。
2. **僅畫面最下緣出現小浮水印或邊緣異常**：於 `assemble_video.py` 設定該鏡 `crop_bottom_ratio`（`0.05–0.20`）無損裁切救回。
3. **畫面局部小物件穿幫**：回 Flow 畫布做 **`④b` Lasso 套索移除**。
4. **嚴重換臉、產品崩壞或空間錯亂**：重抽該鏡（精密產品優先改走 `First / Last Frame` 像素鎖定尾幀）。

---

## Gate 4｜語音逐字校驗 ＋ 毫秒級字幕自動對齊（有旁白／配音時必跑）

若成片包含 Gemini TTS 或錄製旁白，送進 `assemble_video.py` 前執行：
```bash
uv run --with "google-genai>=2.33.0" python3 scripts/verify_audio_and_align.py \
  --genre history-doc \
  --audio work/audio/narration.wav \
  --lines "第一句字幕文案" "第二句字幕文案" \
  --update-timeline work/timeline.json \
  --out-json work/audio_qa.json
```
- 先由 Gemini 實際聽取音檔核對漏字、錯字或奇怪斷句；
- 再把實測毫秒起迄時間自動寫入 `timeline.json`（含相鄰字幕防碰撞 clamping），告別手估字幕時間軸。

---

## 最終交付檢核與誠實邊界

1. 成片匯出後必跑一次最終解碼驗檔與成片抽幀視覺檢核：
   ```bash
   python3 scripts/inspect_media.py work/final_1080p.mp4 --decode
   ```
2. **驗證邊界誠實聲明**：程式化閘門與 `--decode` 能保證檔案無損、無明顯語意與穿幫錯誤；但**中文破音字細微聲調自然度、配樂閃避聽感與表演節奏韻味，仍須交由用戶本人做最後一次完整視聽簽核**。
