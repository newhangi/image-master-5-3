# 配音、配樂與三軌後製剪輯交付規範

本文件涵蓋階段三表四之音訊製作與成片剪輯路線。所有獨立腳本皆位於本技能目錄的 `scripts/` 內。

---

## 一、音訊隔離、配音與配樂路線

1. **鐵律：I2V 與 Extend 一律 `no music.`**
   - 保護 Veo 3.1 / Omni 原生對白與環境音（ASMR / Foley），絕不讓背景音樂在生片階段黏死在影片裡。
2. **旁白與對話配音（三選一）**
   - **Flow 原生角色開口**：於表三 I2V 寫明 `@Name speaks ...`，並保留原生音軌。
   - **Google AI Studio Gemini TTS（`scripts/generate_gemini_tts.py`）**：支援單講者語氣／語速控制（`--tone`、`--pacing`、`--speed` 範圍 `0.5–2.0`）與雙講者多角色對話（`--speakers`）：
     ```bash
     uv run --with "google-genai>=2.33.0" python3 scripts/generate_gemini_tts.py \
       --text-file work/script.txt \
       --model gemini-2.5-pro-preview-tts --voice Charon \
       --tone "沉穩溫暖的電影敘事旁白" --pacing "從容自然，句間略留呼吸" \
       -o work/audio/narration.wav
     ```
   - **用戶自備錄音或外部工具**。
3. **背景配樂 BGM（三選一）**
   - **軌道 A｜Google Flow Music（Lyria 4）**：依表四時間軸 Song Plan 生成並採 **Stem 分軌匯出**，方便母帶避讓對白頻段。
   - **軌道 B｜Gemini Lyria 3 / 3.5（`scripts/generate_gemini_bgm.py`）**：可附加首幀圖片定調生成純樂器配樂：
     ```bash
     uv run --with "google-genai>=2.33.0" python3 scripts/generate_gemini_bgm.py \
       --prompt "Purely instrumental warm acoustic guitar and soft strings, subtle cinematic mood, 74 BPM, no vocals, no lyrics" \
       --image work/stills/shot_01.jpg \
       --model lyria-3-clip-preview \
       -o work/audio/bgm.mp3
     ```
   - **外部配樂素材庫**。
4. **API 金鑰安全**：`generate_gemini_tts.py`、`generate_gemini_bgm.py` 與多模態品管腳本會自動讀取本機受保護路徑 `~/.config/google-flow/.env` 內的 `GEMINI_API_KEY`，**嚴禁將金鑰寫入任何專案檔或 Git 倉庫**。

---

## 二、後製成片三軌分流（依專案性質擇一）

### 路線 A｜確定性 FFmpeg 一條龍合片（`scripts/assemble_video.py`｜最推薦用於高穩定度成片與繁中字幕）

```bash
python3 scripts/assemble_video.py work/timeline.json \
  -o work/final_1080p.mp4 \
  --export-srt work/final_1080p.srt \
  --export-vtt work/final_1080p.vtt
```

內建廣播級確定性能力（與 5.3 實拍原則完全對齊）：
- **實拍剪輯優先**：主體皆為通過 Gate 2 / Gate 3 的 Google Flow 實拍影片；**僅限明確設計的「片頭卡／章節卡／片尾卡」**可使用 3× 超取樣無抖動緩推（`gentle_push` / `gentle_pull` / `pan_left` / `pan_right`），嚴禁以靜態圖替代實拍演出。
- **畫質與救援**：Lanczos 縮放、強制廣播標準 TV-range `yuv420p`、單鏡下緣瑕疵裁切救援（`crop_bottom_ratio`）、精選 `xfade` 轉場。
- **繁體中文／雙語／直排字幕排版**：
  - 自動鎖定 `Noto Serif TC` 粗體（遍歷 `.ttc` 並逐字 `getmask()` 驗證零缺字方塊）；
  - 支援中英混合防孤字自動換行、雙語上下堆疊、講者名牌／步驟標籤、`pill`（圓角半透明底框）／`scrim`（漸層底襯）／`stroke`（描邊）、以及直排中文標點（`︽︾﹁﹂︱`）；
  - 直式 `9:16` 自動避開手機與社群 Reels／Shorts 底部進度條安全區（底部預留 22% / `≥ 200px`）；
  - 同步匯出 **`.srt` 與 `.vtt`** 外掛字幕檔。
- **專業三軌混音與母帶響度**：
  - 旁白主軌 ＋ BGM 自動無縫循環（`bgm.loop: true`）＋ **`sidechaincompress` 側鏈閃避**（旁白開口自動壓低配樂、句間停頓自然揚起）＋ Veo／Omni 原生環境音（Foley）＋ J/L-cut 音畫錯位（`audio_offset`）；
  - 結尾平滑自然淡出（嚴禁突兀斷點）；
  - **EBU R128 `loudnorm` 響度標準化**（橫式 `16:9` 鎖定 `-16 LUFS`；直式 `9:16` 鎖定 `-14 LUFS`）＋ `48 kHz` 立體聲 AAC ＋ `alimiter`。

> **離線回歸驗證**：若曾調整 `assemble_video.py`，隨時可在零網路環境跑 `PYTHONDONTWRITEBYTECODE=1 python3 scripts/test_assemble_video.py` 驗證全功能。

---

### 路線 B｜Remotion 動態字卡與高設計感特效剪輯
- 適用：需要複雜動態圖表、品牌動態字卡、自訂動態 CTA 或視覺設計動畫的商業廣告／社群短片。
- 規範：仍須先通過 Gate 2（`--decode`）與 Gate 3（0.5 秒接觸表切除穿幫），旁白對齊切點，BGM 明顯低於旁白與 ASMR 且尾韻平滑淡出，直式 9:16 底部字卡與 CTA 上移 `bottom ≥ 200px`。

---

### 路線 C｜Adobe Premiere Pro 人工精剪交付
- 適用：需要人工細修調色、多軌音效精剪的商業或旗艦長片。
- **防卡死必做交棒**：Google Flow／Veo／Omni 匯出的 MP4 帶有 C2PA Content Credentials（`cr` 標章），直接匯入 Premiere Pro 容易卡在 `Validating ingredients 100%`；請先呼叫 **`flow-to-pr-clean`** 技能批次清除 C2PA 並統一轉為 `bt709`、CFR 固定幀率與 `48kHz` 立體聲 AAC 後再匯入 PR。
