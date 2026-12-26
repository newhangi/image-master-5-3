# 影像大師 5.3 (`image-master-5-3`)

> **Google Flow 2026 × Antigravity 3D 灰模預演 × 端到端實拍 × 程式化品管與確定性 FFmpeg 合片版**  
> A director-grade AI filmmaking, 3D graybox blocking, Google Flow live production, multimodal QA, and deterministic FFmpeg post-production skill for **Google Antigravity**, **Claude Code**, and **OpenAI Codex**.

- **Version**: `5.3.0`
- **License**: [MIT](LICENSE)（第三方腳本授權與出處見 [scripts/THIRD_PARTY_NOTICES.md](scripts/THIRD_PARTY_NOTICES.md)）
- **Supported Agents**: Google Antigravity (`~/.agents/skills/`), Claude Code (`~/.claude/skills/`), OpenAI Codex (`~/.codex/skills/`)

---

## 核心特色

1. **三維片場空間零穿幫（固定世界座標 × 180° 軸線 × 反打防鏡像）**
   - 建立全片固定右手座標系（`+X=東, +Y=北, +Z=上`）與完整攝影機參數（XYZ、目標點、焦段、遮擋與不可見清單），徹底解決 AI 多機位正反打常見的左右鏡像與家具漂移問題。
2. **Antigravity Three.js 3D 灰模正式預演（步驟 1.5）**
   - 多牆面室內場景、多人正反打或 ≥3 組機位時強制先產出 `graybox/scene_spec.json`、本地互動預覽器 `viewer.html`、俯視平面圖 `topdown_plan.png`、`*_annotated.png`（檢核版）與 `*_clean.png`（純淨幾何鎖定版），**零點數驗收空間後再進 Google Flow 寫實化**，搭配去灰模轉譯句防止殘留灰塊質感。
3. **實拍優先與精密產品防崩壞**
   - 嚴禁未經同意以靜態圖 Ken Burns 推拉簡報充當成片；精密家電／多道具鏡強制由已確認首幀編修像素鎖定尾幀、走 `First / Last Frame` 防變形；保留 `②b` 靜態局部修補與 `④b` Flow 畫布 Lasso 動態修補。
4. **模組化按需載入架構（Progressive Disclosure）**
   - 精簡核心 `SKILL.md` 入口搭配 6 份 `references/` 深度規範按階段讀取，大幅減少長對話遺忘規則的問題，並內建**表一至表五**與**15 條交付前自檢**。
5. **雙引擎執行（預設瀏覽器實拍 ＋ 選配 `gflow-cli` 批次加速）**
   - 預設走最穩的 Google Flow 瀏覽器模式；多鏡長片時可選擇啟用 `gflow-cli` 批次執行（強制 `--max-credits` 點數上限與顯式 `--aspect`，異常立即降級回瀏覽器模式）。
6. **四道程式化品管 ＋ 確定性 FFmpeg／Remotion／Premiere 三軌後製**
   - 結合 0.5 秒抽幀接觸表目測審片與程式化多模態閘門（生片前審圖、`--decode` 驗檔、起中尾關鍵幀連貫性、語音逐字校驗與毫秒級字幕對齊）；
   - 內建確定性 FFmpeg 合片引擎（`Noto Serif TC` 繁中／雙語／直排字幕、`.srt`/`.vtt` 匯出、下緣裁切救援、BGM 側鏈閃避與 EBU R128 響度標準化），並相容 Remotion 與 Premiere Pro 精剪交付。

---

## 工作流架構

```mermaid
flowchart TD
    S1["階段一：規格確認（11 項）與 3D 灰模門控判定"] --> S2["階段二：世界座標藍圖 ＋ 步驟 1.5 Three.js 3D 灰模五件套"]
    S2 --> T1["輸出表一（事前準備）並強制停下驗收"]
    T1 -- "零成本微調機位" --> S2
    T1 -- "確認空間與正反向空景" --> Check["階段三：15 條交付前自檢"]
    Check --> T25["完整展開表二至表五"]
    T25 --> G1["Gate 1：首尾幀對照 _annotated.png ＋ 程式化審圖"]
    G1 --> Flow["Google Flow 實拍（預設瀏覽器 / 選配 gflow-cli）"]
    Flow --> G23["Gate 2 & 3：--decode 驗檔 ＋ 0.5s 接觸表 ＋ 起中尾關鍵幀去穿幫"]
    G23 -- "局部修補" --> Rescue["②b / ④b Lasso / crop_bottom_ratio"]
    G23 --> G4["Gate 4：語音逐字校驗與毫秒級字幕對齊"]
    Rescue --> G4
    G4 --> Post["三軌後製：FFmpeg 確定性合片 / Remotion / Premiere Pro"]
```

---

## 安裝教學

### Step 1：安裝 Skill 至你的 AI Agent

```bash
git clone https://github.com/newhangi/image-master-5-3.git
cd image-master-5-3

# A. 安裝至 Google Antigravity（或通用 ~/.agents 目錄）
mkdir -p ~/.agents/skills
cp -R . ~/.agents/skills/image-master-5-3

# B. 安裝至 Claude Code
mkdir -p ~/.claude/skills
cp -R . ~/.claude/skills/image-master-5-3

# C. 安裝至 OpenAI Codex
mkdir -p ~/.codex/skills
cp -R . ~/.codex/skills/image-master-5-3
```

> 安裝完成後，請在 AI Agent 中**新開一個對話視窗**讓技能索引生效。

### Step 2：本機後製環境（若要使用 FFmpeg 字幕合片與驗證腳本）

```bash
# macOS (Homebrew)
brew install ffmpeg fontconfig uv
brew install --cask font-noto-serif-tc
pip3 install Pillow
```

### Step 3（選用）：啟用 Gemini 配音／配樂與多模態自動品管

前往 [Google AI Studio API Keys](https://aistudio.google.com/apikey) 取得 `GEMINI_API_KEY`，寫入本機受保護路徑（腳本會自動讀取，且不會進入 Git）：

```bash
mkdir -p ~/.config/google-flow && chmod 700 ~/.config/google-flow
printf 'GEMINI_API_KEY="貼上你的_GEMINI_API_KEY"\n' > ~/.config/google-flow/.env
chmod 600 ~/.config/google-flow/.env
```

### Step 4（選用）：安裝 `gflow-cli` 批次跑片引擎

預設走瀏覽器模式即可使用；若有多鏡批次跑片需求再安裝並由帳號本人親自登入授權：

```bash
uv tool install gflow-cli
uv tool run --from gflow-cli playwright install chromium
gflow auth login --browser chrome
gflow auth accept-upload-terms
```

---

## 快速開始（對話範例）

在新的對話視窗直接呼叫 `image-master-5-3`：

> 請使用 `image-master-5-3` 技能，幫我企劃一支 45 秒 `16:9` 寫實電影感的咖啡館雙人對話短片（2 位角色正反打、固定室內窗光）。請先跟我確認階段一規格，再產出 3D 灰模預演與表一。

---

## 專案目錄結構

```text
image-master-5-3/
├── SKILL.md                                  # 精簡核心總指揮入口（按需路由）
├── README.md                                 # 專案介紹與安裝使用指南
├── LICENSE                                   # MIT 開源授權條款
├── .gitignore                                # 排除金鑰、暫存與影音產物
├── references/                               # 6 份模組化深度規範（按需載入）
│   ├── spatial-and-camera.md                 # 世界座標系、機位參數、180° 軸線、空景四段式、正面服裝
│   ├── graybox-protocol.md                   # Antigravity Three.js 3D 灰模協議與五件套規格
│   ├── prompt-templates-and-tables.md        # T2I/I2V/Extend 骨架、表一至表五與 15 條自檢
│   ├── gflow-cli-execution.md                # 預設瀏覽器實拍 vs 選配 gflow-cli 批次執行
│   ├── multimodal-qa-gates.md                # 四道程式化品管閘門與 0.5s 接觸表審片
│   └── post-production-audio-subtitles.md    # 配音／配樂與 FFmpeg／Remotion／Premiere 三軌後製
└── scripts/                                  # 10 支獨立封裝工具腳本（MIT）
    ├── THIRD_PARTY_NOTICES.md                # 上游開源專案版權與完整 MIT 授權聲明
    ├── assemble_video.py                     # 確定性 16:9 / 9:16 FFmpeg 合片、字幕與 R128 混音
    ├── compile_flow_prompts.py               # Flow / Veo / Omni 提示詞語法編譯器
    ├── generate_gemini_bgm.py                # Gemini Lyria 純樂器配樂生成
    ├── generate_gemini_tts.py                # Gemini 單／雙講者配音生成
    ├── genre_presets.py                      # 教學／敘事類型參數預設
    ├── inspect_media.py                      # ffprobe 與完整 --decode 驗檔
    ├── verify_audio_and_align.py             # 語音逐字校驗與毫秒級字幕自動對齊
    ├── verify_storyboard_semantics.py        # 生片前分鏡語意與安全區查驗
    ├── verify_video_clips.py                 # 合片前動態關鍵幀與切點連貫性查驗
    └── test_assemble_video.py                # 離線全功能合成單元測試（零網路、零點數）
```

---

## 離線回歸測試

在無網路、零 API 點數消耗環境下驗證合片、排版、安全區與混音引擎：

```bash
PYTHONDONTWRITEBYTECODE=1 python3 scripts/test_assemble_video.py
```

---

## 致謝與開源歸屬（Credits & Attribution）

本專案之原創導演工作流、世界座標系統、Three.js 3D 灰模預演協議、實拍與防崩壞規範、表一至表五與 15 條交付前自檢由作者自 4.0–5.2 持續演進至 5.3；並於 5.3 整合與致謝以下 MIT 開源專案：

1. **[`FW1201/google-flow-skill-for-education`](https://github.com/FW1201/google-flow-skill-for-education)**（MIT License）—— 感謝提供 `scripts/` 內多模態查驗閘門、Gemini TTS／Lyria 輔助腳本、語音自動對齊與確定性 FFmpeg 繁中／雙語／直排字幕合片引擎，完整授權條文詳見 [scripts/THIRD_PARTY_NOTICES.md](scripts/THIRD_PARTY_NOTICES.md)。
2. **[`ffroliva/gflow-cli`](https://github.com/ffroliva/gflow-cli)**（MIT License）—— 感謝提供可選之 Google Flow 終端機／MCP 批次自動化生態系與 `--max-credits` 安全設計。
