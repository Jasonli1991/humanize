# Humanize Skill

中文文案「去 AI 味」skill，可以在 OpenClaw、Claude Code，或者任何能讀取 `SKILL.md` 並執行本地 shell 命令的 agent 裡使用。

它的本體不是某個平台的私有外掛，而是：

```text
SKILL.md + Python CLI + 本地評分 runtime
```

OpenClaw 這類 agent 的使用方式大多本質上是一樣的：讓 agent 讀取 `SKILL.md`，然後呼叫同一個 CLI。

倉庫裡提供的 `scripts/install_to_copaw.py` 只是一個便利腳本，用來同步到我當前能驗證的 CoPaw workspace 路徑；它不是另一套 skill 協議。

它不是簡單讓模型重寫一遍，而是把文案優化做成一個可檢查的迭代閉環：

```text
baseline -> direct candidate + heuristic candidates -> 本地評分 -> keep / discard -> 必要時繼續 repair
```

v2 裡，`humanize` 不是和主模型直出競爭。它會把主模型直出也納入 candidate pool，再通過本地 scorer + repair loop 選擇更穩的版本。

適合用來優化：

- 客戶催進度回覆
- 售後 / 退款 / 物流溝通
- 面試跟進郵件
- 微信式短訊息
- 社群通知
- 產品推薦文案
- 自媒體長文案
- 其他中文溝通類文本

核心目標很簡單：

> 讓中文內容更像真人會說的話，減少模板腔、客服腔、公告腔和過度 AI 潤色感，同時保留原意和必要事實。

---

## 快速開始

### CoPaw 用戶：直接從 Skills Hub 匯入

在 CoPaw 控制台進入「技能」頁面，點擊「從 Skills Hub 匯入技能」，輸入：

```text
https://clawhub.ai/self-evolving-humanize-zh
```

也可以直接搜尋精確 slug：

```text
self-evolving-humanize-zh
```

匯入後回到聊天視窗，直接說：

```text
用 humanize 幫我把這段自媒體文案改得更像真人會說的話。
原文：在當下這個充滿不確定性卻又蘊含巨大機會的時代……
```

### 終端用戶：直接 clone 後運行

如果你不用 CoPaw，也可以直接在終端跑：

```bash
git clone https://github.com/Jasonli1991/humanize.git
cd humanize
python3 scripts/bootstrap_runtime.py
python3 humanize.py --text "用 humanize 幫我把這段話改自然一點。原文：感謝您的耐心等待與理解支持，如有任何疑問歡迎隨時聯絡我們。"
```

第一次運行會建立獨立 runtime，並下載預設本地 scorer 模型。生成側會優先跟隨宿主 active model；沒有可用生成模型時，會降級到 `heuristic-only`。

### 調整最大迭代輪數

預設 `max_rounds=3`。這是上限，不是強制跑滿 3 輪；如果第 1 輪已經通過品質門，會提前停止。

臨時調高到 5 輪：

```bash
python3 humanize.py --max-rounds 5 --text "用 humanize 幫我把這段話改自然一點。原文：..."
```

或者用環境變數：

```bash
HUMANIZE_MAX_ROUNDS=5 python3 humanize.py --text "用 humanize 幫我把這段話改自然一點。原文：..."
```

當前實現會把輪數限制在 `1..5`，避免因為品質門問題無限循環。一般建議：

- 快速聊天回覆：`1` 到 `2` 輪。
- 普通郵件和短文案：預設 `3` 輪。
- 明顯 AI 味的長文案：可以臨時設成 `5` 輪。

### 你會看到什麼

輸出不是只給一句最終結果，而是會展示：

- baseline
- 每一輪 candidate
- `direct-rewrite`（主模型直改）是否參與比較
- 每個 candidate 的分數
- failure tags
- selected candidate
- keep / discard / continue 原因
- 最終結果

也就是說，用戶能看到它為什麼停、為什麼繼續、為什麼選中這一版。

---

## 這個 skill 解決什麼問題

現在很多模型都能寫文案，但輸出經常有幾個問題：

- 一次好，下一次又回到模板腔。
- 句子看起來正確，但不像真人會說。
- 抽象詞太多，比如「底層邏輯」「認知升級」「成長閉環」。
- 客服回覆經常出現「感謝您的理解與支持」「我們將竭誠為您服務」。
- 用戶看不到中間過程，不知道最後結果為什麼被選中。

`humanize` 的思路不是賭模型第一次就寫對，而是讓它自己試：

1. 先拿到 baseline。
2. Round 1 預設生成 1 個 `direct-rewrite`（主模型直改）候選，並生成 `heuristic-natural` / `heuristic-balanced` 候選。
3. 用本地評分器和通用規則打分。
4. 比 baseline 更好就 keep。
5. 如果分數提升了但還有結構性問題，就繼續下一輪。
6. 第二輪以後不是重寫原文，而是在上一輪最優結果上繼續 repair；預設候選是 `direct-repair`、`heuristic-natural`、`heuristic-balanced`。

這件事的重點是：

> 不是為了強行多跑幾輪，而是只有在確實需要修的時候，才進入下一輪。

乾淨結果一輪就停。
殘留明顯問題時，才進入 `best_so_far -> repair`。

---

## 原理

這個 skill 借鑑的是 AutoResearch 式閉環：

```text
提出候選 -> 跑評測 -> 看指標 -> 保留有效改動 -> 繼續下一輪
```

在這裡，優化物件不是模型訓練程式碼，而是智慧體生成文案的策略和候選文本。

### v2 候選池

rewrite 模式下，主模型直改不會直接返回給用戶，也不會替代 skill 流程。它只是候選之一：

```text
Round 1:
- direct-rewrite（主模型直改）
- heuristic-natural（啟發式自然版）
- heuristic-balanced（啟發式平衡版）

Round 2+（仅品質門触發）:
- direct-repair（主模型修復 best-so-far）
- heuristic-natural（啟發式自然版）
- heuristic-balanced（啟發式平衡版）
```

如果 `direct-rewrite` 分數最高，skill 可以選它；如果 heuristic 更穩，也會選 heuristic。沒有可用生成後端時，會自動降級到 `heuristic-only`。

流程大致如下：

```mermaid
flowchart TD
  A["用戶輸入任務 / 原文"] --> B["解析為 spec 和 session mode"]
  B --> C["生成或讀取 baseline"]
  C --> D["對 baseline 打分"]
  D --> E["生成多個 challenger"]
  E --> F["本地 scorer + 規則評分"]
  F --> G{"是否明顯更好？"}
  G -->|是| H["keep，更新 best_so_far"]
  G -->|否| I["discard，保留當前 best_so_far"]
  H --> J{"是否還有結構性問題？"}
  J -->|否| K["停止並輸出完整過程"]
  J -->|是| L["基於 best_so_far repair"]
  L --> E
  I --> K
```

### 評分訊號

最終分數不是一個單純的「AI 檢測器」分數，而是一個綜合分：

- `model_score`：候選文本和任務目標、自然度要求的匹配程度。
- `rule_score`：長度、必須保留資訊、禁用詞、模板短語、格式、覆蓋度等規則訊號。
- `failure_tags`：給下一輪 repair 使用的失敗標籤。

預設本地評分模型：

```text
BAAI/bge-reranker-v2-m3
```

模型和運行環境會安裝在：

```text
${COPAW_WORKING_DIR:-~/.copaw}/models/humanize/
```

### 模型是否開源

這個專案預設自動下載的評分模型是：

- [`BAAI/bge-reranker-v2-m3`](https://huggingface.co/BAAI/bge-reranker-v2-m3)
- Hugging Face 標註許可證：Apache-2.0

文案生成側不在倉庫裡打包閉源模型，也不強制綁定任何雲 API。預設優先呼叫可檢測到的宿主 active model；如果當前宿主沒有可檢測的 active model，也可以通過本地 OpenAI-compatible endpoint 呼叫自己的模型。

如果你希望整條鏈路都儘量本地 / 開源，請在宿主的模型管理頁面選擇本地開源模型。以 CoPaw 為例，可以在「模型」頁面選擇本地模型，或者用 CoPaw CLI 下載本地模型：

```bash
copaw models download Qwen/Qwen2-0.5B-Instruct-GGUF --source modelscope
copaw models set-llm
```

上面這個示例模型 `Qwen/Qwen2-0.5B-Instruct-GGUF` 在 Hugging Face 上同樣標註為 Apache-2.0。

如果沒有檢測到可用的宿主 active model 或本地 OpenAI-compatible endpoint，`humanize` 會降級到 `heuristic-only`，對已覆蓋的常見文案場景仍然可以跑完整流程；複雜開放任務建議先配置一個本地模型。

非 CoPaw 環境也可以設定本地 OpenAI-compatible endpoint：

```bash
export HUMANIZE_GENERATION_BACKEND=local
export HUMANIZE_LLM_BASE_URL=http://127.0.0.1:54841/v1
export HUMANIZE_LLM_MODEL=<your-local-model-id>
```

更完整的開源模型和依賴說明見 [OPEN_SOURCE.md](./OPEN_SOURCE.md)。

### Best-so-far 迭代

這個版本重點修了一個關鍵問題：

> Round 2 以後不能再從原文重新寫，而必須從上一輪最優結果繼續修。

所以現在 rewrite case 的兩個輸入源是分開的：

- `source_text`：原文，用作原意和評分參考。
- `current_best_text`：當前最佳版本，用作下一輪 repair 的基礎。

最終展示裡也會明確標出：

```text
修訂模式：rewrite / repair
本輪修訂來源：source / best_so_far
```

你能直接看到：

- 第 1 輪：`source -> rewrite`
- 第 2 輪：`best_so_far -> repair`

---

## 安裝

### 0. 選擇使用方式

你可以用下面幾種方式使用這個 skill。核心機制都一樣，區別只在於你的 agent 把 skill 放在哪個 workspace 目錄裡：

- **CoPaw / OpenClaw**：把倉庫放到對应 workspace 的 `skills/humanize` 目錄，或者直接在倉庫目錄裡按 `SKILL.md` 呼叫 `python3 humanize.py --text ...`。
- **Claude Code**：打開倉庫後按 `CLAUDE.md` / `SKILL.md` 呼叫命令，也可以直接在終端運行 CLI。

### 1. 準備 CoPaw（可選，但推薦）

如果你還沒裝 CoPaw，可以先安裝並打開控制台：

```bash
pip install copaw
copaw init --defaults
copaw app
```

然後打開：

```text
http://127.0.0.1:8088/
```

CoPaw 本身是開源專案，官網標註 Apache-2.0，並支持本地 LLM。參考：[CoPaw 官網](https://copaw.bot/)。

### 2. 克隆倉庫

當前開源倉庫：

```bash
git clone https://github.com/Jasonli1991/humanize.git
cd humanize
```

### 3. 初始化本地 runtime

第一次運行前執行：

```bash
python3 scripts/bootstrap_runtime.py
```

這一步會建立獨立 venv，並下載預設本地 scorer 模型。

如果你只想先準備 Python runtime，不想立刻下載評分模型：

```bash
python3 scripts/bootstrap_runtime.py --skip-model
```

### 4. 安裝到 agent workspace（可選）

如果你用的是 CoPaw，並且 workspace 是 `default`，可以直接用倉庫自帶腳本同步：

```bash
python3 scripts/install_to_copaw.py --workspace default --enable
```

安裝後 skill 會同步到 CoPaw 當前約定的 workspace 路徑：

```text
~/.copaw/workspaces/default/skills/humanize/
```

如果你用的是 OpenClaw 或其他相容 OpenClaw / CoPaw skill 結構的 agent，就把這個倉庫放到它對应 workspace 的 `skills/humanize` 目錄即可。

如果你不確定宿主的 workspace 路徑，不需要強行安裝，直接在倉庫目錄運行 CLI 也可以：

```bash
python3 humanize.py --text "{完整用戶請求}" --output-root ./runs
```

---

## 讓其他用戶安裝：應該選哪種方式

CoPaw 技能頁面裡幾個入口的可靠性不一樣：

| 入口 | 適合做什麼 | 是否適合公開分發 |
| --- | --- | --- |
| 從技能池載入 | 從本機已有 skill pool 載入到當前 workspace | 不適合，只對本機有效 |
| 同步到技能池 | 把當前 workspace 的 skill 同步回本機 skill pool | 不適合，只對本機有效 |
| 通過 zip 上傳 | 临時發給別人测試，或者離線安裝 | 可以當備用方案，但不利於版本更新 |
| 從 Skills Hub 匯入技能 | 從公開倉庫 / Hub 安裝 | 最適合作為普通用戶安裝入口 |
| 建立技能 | 在介面裡新建本地 skill | 只適合开發调試 |

所以發布時最穩的策略是：

1. 把這個專案發布成公開 GitHub 倉庫，作為原始碼和備份安裝源。
2. 確保倉庫根目錄有 `SKILL.md`、`README.md`、`LICENSE`，不要把本地模型、runs、logs 提交進去。
3. 把 skill 發布到 Skills Hub / ClawHub，這样 CoPaw 用戶才能在介面裡搜尋和匯入。
4. 讓用戶在 CoPaw 裡點「從 Skills Hub 匯入技能」，優先搜尋或輸入：`https://clawhub.ai/self-evolving-humanize-zh`。
5. 如果 Hub 暂時不可用，再使用 GitHub 穩定版本 URL：`https://github.com/Jasonli1991/humanize/tree/v0.1.6`。
6. 同時提供 zip release，作為離線安裝和临時测試的備用方案。

一句話：

> GitHub URL 匯入能保證“可安裝”；進入 Skills Hub / ClawHub 索引，才能保證“可搜尋”。

推薦給普通用戶的安裝入口：

```text
https://clawhub.ai/self-evolving-humanize-zh
```

也可以在 CoPaw 的 Skills Hub 搜尋框裡直接搜：

```text
self-evolving-humanize-zh
```

注意：CoPaw 的 Skills Hub GitHub 匯入不要使用 `.git` 後缀。推薦使用版本 tag URL：

```text
https://github.com/Jasonli1991/humanize/tree/v0.1.6
```

倉庫根 URL `https://github.com/Jasonli1991/humanize` 也可以匯入，但 `main` 分支可能受到 GitHub raw 快取影響；公開分發時優先給 Hub URL 或 tag URL。

`.git` 後缀只適合 `git clone`：

```bash
git clone https://github.com/Jasonli1991/humanize.git
```

如果只是把 skill 同步到你自己的本地技能池，其他用戶不會看到。

---

## 在不同 agent 裡怎麼用

### CoPaw / OpenClaw

安裝到 workspace 後，進入聊天視窗，直接說自然語言即可。

agent 讀取 `SKILL.md` 後，應該呼叫：

```bash
cd {this_skill_dir} && python3 humanize.py --text "{entire_user_request}" --output-root ./runs
```

如果當前宿主沒有提供可檢測的 active model，可以配置一個本地 OpenAI-compatible endpoint：

```bash
export HUMANIZE_GENERATION_BACKEND=local
export HUMANIZE_LLM_BASE_URL=http://127.0.0.1:54841/v1
export HUMANIZE_LLM_MODEL=<your-local-model-id>
```

沒有可用生成模型時，會降級到 `heuristic-only`。

### Claude Code

在 Claude Code 裡打開這個倉庫，然後直接讓它按 `CLAUDE.md` 或 `SKILL.md` 呼叫：

```bash
python3 humanize.py --text "{完整用戶請求}" --output-root ./runs
```

不要讓 Claude Code 手寫 challenger，也不要自己主觀挑 winner。它應該只呼叫官方入口，最終返回 `=== HUMANIZE_FINAL_RESPONSE_BEGIN ===` 和 `=== HUMANIZE_FINAL_RESPONSE_END ===` 中間的內容。

---

## 示例

下面這些例子在 CoPaw / OpenClaw / Claude Code 裡都可以用。區別只是 agent 怎麼幫你執行 CLI。

### 例子 1：客戶催進度郵件

```text
用 humanize 幫我生成並優化一條中文溝通訊息。
任務：給催進度客戶發郵件回覆。
原文：尊敬的客戶，您好。针對您當前諮詢的進度事項，我方已經同步協調財務相關同事進行進一步核實與推進。現階段整體流程正在有序處理中，預計會在明天下午為您提供更加清晰和完整的回饋說明。感謝您的耐心等待與理解支持，如後续您有任何疑問，歡迎随時與我們聯絡，我們將竭誠為您服務。
```

預期行為：

- 通常一輪就能停。
- 輸出會包含 baseline、candidate、分數、failure tags、最終選擇。
- 最終結果會更自然，減少客服模板腔。

### 例子 2：需要兩輪的自媒體長文案

這個例子通常會触發第 2 輪 repair：

```text
用 humanize 幫我把這段自媒體文案改得更像真人會說的話。
補充偏好：整體意思別偏，但更自然一點，尤其想把底層邏輯、成長閉環、低品質勤奮這種詞換掉。

原文：在當下這個充滿不確定性卻又蘊含巨大機會的時代，每一個普通人都比以往任何時候更需要重新思考成長這件事的底層邏輯。很多人表面上看起來很努力，也投入了大量時間與精力，但最終卻沒有獲得預期中的結果。為什麼會這樣？我認為，核心原因並不在於努力本身，而在於有沒有建立起一套真正適合自己的認知升級系統和行動迭代機制。一個人真正拉開差距的，從來都不是短期的爆發，而是長期穩定的自我優化能力。那些能夠持續復盤、持續修正、持續精進的人，往往更容易在複雜環境中找到自己的節奏，並不斷放大自己的優勢。相反，如果一個人只是重複舊有路徑、依賴慣性前進，那麼即便看起來很忙，也很可能只是停留在低品質勤奮的循環之中。所以我想告訴大家的是，未來真正重要的能力，不只是執行力，不只是學習力，也不只是單點突破的能力，而是把認知、方法、回饋和行動連接起來，形成一個真正可以持續運轉的成長閉環。只有這樣，一個人才有可能在變化中不斷完成自我更新，並在長期競爭中獲得更大的確定性。如果你最近也正在經歷迷茫、焦慮或者遲遲找不到突破口的階段，我真心希望你可以認真想一想：你現在所堅持的東西，到底是在幫助你走向更高品質的成長，還是只是在消耗你的時間和注意力。希望今天這段分享，能夠給你帶來一點新的思考和啟發。如果你也有類似感受，歡迎在評論區分享你的看法。
```

重點看輸出裡的過程：

```text
第 1 輪：rewrite / source / continue
第 2 輪：repair / best_so_far / keep
```

最終結果裡應該不再保留：

- `底層邏輯`
- `成長閉環`
- `低品質勤奮`

### 例子 3：產品文案

```text
用 humanize 幫我把這段產品文案改得更像真人推薦，不要標準宣傳稿的感覺。
原文：這款產品採用高品質原材料與先進工藝打造，兼顧功能性、舒適性與美學表現。無論是在日常通勤、家庭使用還是多場景切換中，都能夠為用戶提供穩定、輕鬆且高效率的使用體驗。我們希望通過更加細緻的設計與持續優化的細節打磨，為用戶帶來真正意義上的品質升級。
```

---

## 命令行用法

你也可以不經過 CoPaw，直接運行：

```bash
python3 humanize.py --text "用 humanize 幫我把這段話改自然一點。原文：感謝您的耐心等待與理解支持，如有任何疑問歡迎隨時聯絡我們。"
```

推薦入口：

```bash
python3 humanize.py --text "{完整用戶請求}" --output-root ./runs
```

不要傳：

```bash
--mode rewrite
```

rewrite / generate 會自動推斷：

- 有 `原文`、`原稿`、`正文`、`draft` 或長文本：進入 rewrite。
- 只有任務和約束：進入 generate。

---

## 輸出包含什麼

每次運行會輸出一個完整的中文過程報告，包括：

- 最終結果
- baseline
- final challenger
- 每一輪 candidate
- 每個 candidate 的分數
- failure tags
- selected candidate
- keep / discard / continue 決策
- delta
- 結果品質門
- report.html 路徑
- session-trace.json 路徑

典型欄位：

```text
修訂模式：rewrite（從原文重寫）
本輪修訂來源：source（原文）
```

或：

```text
修訂模式：repair（基於上一輪最佳版本繼續修復）
本輪修訂來源：best_so_far（上一輪最佳版本）
```

---

## 目錄結構

```text
.
├── SKILL.md
├── README.md
├── OPEN_SOURCE.md
├── AGENTS.md
├── CLAUDE.md
├── humanize.py
├── __main__.py
├── scripts/
│   ├── bootstrap_runtime.py
│   ├── run_from_brief.py
│   ├── local_generation.py
│   ├── scoring_core.py
│   ├── run_regression_suite.py
│   └── install_to_copaw.py
├── examples/
│   ├── regression_cases.json
│   └── demo_spec.yaml
├── references/
│   ├── scoring.md
│   └── presets.md
└── requirements.lock.txt
```

---

## 回歸测試

運行本地回歸：

```bash
python3 scripts/run_regression_suite.py \
  --cases examples/regression_cases.json \
  --output-root ./runs/regression-local \
  --timeout 240
```

編譯檢查：

```bash
python3 -m py_compile \
  humanize.py \
  scripts/run_from_brief.py \
  scripts/local_generation.py \
  scripts/run_regression_suite.py
```

安裝到 CoPaw 後，也可以檢查已安裝版：

```bash
python3 -m py_compile \
  ~/.copaw/workspaces/default/skills/humanize/humanize.py \
  ~/.copaw/workspaces/default/skills/humanize/scripts/run_from_brief.py \
  ~/.copaw/workspaces/default/skills/humanize/scripts/local_generation.py \
  ~/.copaw/workspaces/default/skills/humanize/scripts/run_regression_suite.py
```

---

## 重名檢查

截至 2026-04-12，我做了兩類檢查：

1. 本地 CoPaw skill pool 裡，除了當前專案同步出來的 `humanize`，沒有發現另一個同名 skill。
2. GitHub repository search 查詢以下關鍵詞，當時沒有發現明確的 CoPaw 同名 skill 衝突：
   - [`copaw humanize skill`](https://github.com/search?q=copaw+humanize+skill&type=repositories)
   - [`copaw-skill-humanize`](https://github.com/search?q=copaw-skill-humanize&type=repositories)
   - [`CoPaw humanize`](https://github.com/search?q=CoPaw+humanize&type=repositories)

但是 `humanize` 本身是一個非常通用的英文詞，公開生態裡存在大量類似的人類化文本工具、NLP 包、AI humanizer 專案。

所以當前命名策略是：

- skill 內部名繼續叫 `humanize`，便於 CoPaw 裡自然呼叫。
- 開源倉庫使用你已經建立的 [`Jasonli1991/humanize`](https://github.com/Jasonli1991/humanize)，README 中明確它是 CoPaw / OpenClaw / Claude Code 可用的中文文案 humanize skill。

這不是商標檢索，只是公開倉庫和本地 skill 名稱層面的衝突檢查。

---

## 設計原則

### 1. 不過度工程化用戶輸入

用戶沒有給約束，就不要替用戶發明約束。

例如：

```text
給催進度客戶發郵件回覆
```

這裡的「郵件」屬於任務語義，不是用戶必須手寫的硬約束。skill 應該自動理解它更接近郵件回覆，而不是微信短句。

### 2. 不為了多輪而多輪

多輪不是目的。

目標是：

- 乾淨結果：一輪停。
- 分數提升但仍有結構性問題：繼續 repair。
- 第二輪失敗：保留上一輪 best-so-far，不回退。

### 3. Round 2 以後基於 best-so-far

第二輪不是重新拿原文寫一篇。

它應該：

- 保留第一輪已經變自然的表達。
- 只修殘留問題。
- 不重新引入原文模板短語。
- 不把完整文案壓縮成一句話。
- 不把局部問題擴大成整篇重寫失敗。

### 4. 用戶必須能看到過程

這個 skill 的輸出不是只給一句最終答案。

它應該讓用戶看到：

- 為什麼這版贏了。
- 哪些候選失敗了。
- 失敗原因是什麼。
- 為什麼繼續下一輪。
- 為什麼停止。

---

## 限制

- 評分器不是绝對美學裁判，它只是一個穩定的輔助訊號。
- 對非常專業、強風格、強品牌語氣的文案，建議用戶明確說明風格偏好。
- 本地 scorer 首次運行需要下載模型，第一次會慢一些。
- 生成側優先跟隨可檢測到的宿主 active model；可以通過本地 OpenAI-compatible endpoint 接入自己的模型。
- 沒有生成模型時會進入 `heuristic-only` 降級，常見模板化文案仍可用，但開放式複雜任務建議配置本地模型。
- agent 有時會先讀 `SKILL.md` 再執行命令，這是正常行為；最終結果以 `=== HUMANIZE_FINAL_RESPONSE_BEGIN ===` 和 `=== HUMANIZE_FINAL_RESPONSE_END ===` 之間的 canonical block 為准。

---

## License

MIT
