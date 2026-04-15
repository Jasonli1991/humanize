# 開源模型與依賴說明

這個專案的目標是：用戶可以在本地安裝、使用，並且不需要綁定閉源 API。

## 模型清單

| 用途 | 預設選擇 | 來源 | 許可證 | 是否随倉庫打包 |
| --- | --- | --- | --- | --- |
| 本地評分模型 | `BAAI/bge-reranker-v2-m3` | [Hugging Face](https://huggingface.co/BAAI/bge-reranker-v2-m3) | Apache-2.0 | 否，首次 bootstrap 自動下載 |
| 文案生成模型 | 可檢測到的宿主 active model 或本地 OpenAI-compatible endpoint | 由用戶選擇 | 取决于用戶選擇的模型 | 否 |

## 重要說明

`humanize` 自己不會把閉源大模型打包进倉庫，也不會強制呼叫某個雲模型。

生成候選文本時，它預設優先呼叫可檢測到的宿主 active model。當前倉庫已經内置 CoPaw active model 桥接；其他 agent 可以通過本地 OpenAI-compatible endpoint 接入自己的模型。也就是說：

- 如果你在 CoPaw 裡選擇的是本地開源模型，那麼這条鏈路就是本地 / 開源模型鏈路。
- 如果你在 CoPaw 裡選擇的是雲 API 模型，那麼生成側會跟隨你的 CoPaw 配置使用该模型。
- 如果你在 OpenClaw、Claude Code 或普通終端裡使用，可以配置本地 OpenAI-compatible endpoint。

為了完全開源、儘量離線使用，建議在宿主的模型管理頁面選擇本地開源模型。以 CoPaw 為例，可以在「模型」頁面選擇本地模型，或者使用 CoPaw CLI 下載本地模型：

```bash
copaw models download Qwen/Qwen2-0.5B-Instruct-GGUF --source modelscope
copaw models set-llm
```

上面的模型只是 CoPaw 官方 CLI 幫助裡給出的示例之一。`Qwen/Qwen2-0.5B-Instruct-GGUF` 在 Hugging Face 上標註為 Apache-2.0。實際使用時，請根據機器配置選擇合適的本地開源模型。

CoPaw 本身是開源專案，官網標註 Apache-2.0，並支持本地 LLM。參考：[CoPaw 官網](https://copaw.bot/)。

非 CoPaw 環境可以這样指定本地生成模型：

```bash
export HUMANIZE_GENERATION_BACKEND=local
export HUMANIZE_LLM_BASE_URL=http://127.0.0.1:54841/v1
export HUMANIZE_LLM_MODEL=<your-local-model-id>
```

## 沒有生成模型時會怎样

如果沒有檢測到可用的宿主 active model 或本地 OpenAI-compatible endpoint，`humanize` 不會在入口处直接失敗。

它會降級到：

```text
heuristic-only
```

這意味着：

- 對社群通知、客服回覆、產品宣傳文案、常見 AI 套話長文案等已覆蓋的場景，仍然可以跑完整流程。
- 對非常開放、複雜、沒有模板特征的新任務，建議先配置 CoPaw 本地模型，以獲得更好的泛化能力。

## Python 依賴

核心依賴來自常見開源生態：

- `torch`
- `transformers`
- `huggingface-hub`
- `PyYAML`
- `safetensors`

這些依賴不會 vendoring 到倉庫裡，而是在 `scripts/bootstrap_runtime.py` 建立的獨立 venv 中安裝。

## 本地目錄

模型和 runtime 預設存放在：

```text
${COPAW_WORKING_DIR:-~/.copaw}/models/humanize/
```

倉庫 `.gitignore` 已經排除了：

- `runs/`
- `logs/`
- `models/`
- `.copaw/`
- Python cache

避免把本地模型、運行報告、日誌和機器狀態誤傳到開源倉庫。
