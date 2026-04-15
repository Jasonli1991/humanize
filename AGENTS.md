# Agent 使用說明

這個倉庫是一個通用的中文文案 humanize skill，不綁定單一 agent。

CoPaw / OpenClaw 這類 agent 的使用方式本质相同：讀取 `SKILL.md`，在 skill 目錄裡執行 CLI。倉庫裡的 `scripts/install_to_copaw.py` 只是把文件同步到當前已知的 CoPaw workspace 路徑，不代表 CoPaw 使用另一套協議。

适用環境：

- CoPaw
- OpenClaw
- Claude Code
- 任何能讀取 `SKILL.md` 並執行本地 shell 命令的 agent

## 規範入口

預設只呼叫這個命令：

```bash
python3 humanize.py --text "{完整用戶請求}" --output-root ./runs
```

如果在 skill 目錄外執行，先進入倉庫根目錄：

```bash
cd /path/to/humanize
python3 humanize.py --text "{完整用戶請求}" --output-root ./runs
```

## 不要這样做

- 不要手寫 `challenger.txt` 來迴避官方流程。
- 不要自己主觀挑 winner。
- 不要傳 `--mode rewrite`，rewrite 會自動從 `--text` 或 `--original` 推斷。
- 不要把用戶的長 `原文` 丟掉，只傳一個總結後的 `--task`。
- 不要在命令成功後再附加一版手工改寫。

## 輸出規則

如果命令輸出：

```text
=== HUMANIZE_FINAL_RESPONSE_BEGIN ===
...
=== HUMANIZE_FINAL_RESPONSE_END ===
```

最終回覆用戶時，只返回兩個 marker 中間的 markdown。

## 生成模型

預設優先使用可檢測到的宿主 active model；當前倉庫已内置 CoPaw active model 桥接。

如果當前 agent 沒有提供可檢測的 active model，可以配置本地 OpenAI-compatible endpoint：

```bash
export HUMANIZE_GENERATION_BACKEND=local
export HUMANIZE_LLM_BASE_URL=http://127.0.0.1:54841/v1
export HUMANIZE_LLM_MODEL=<your-local-model-id>
```

沒有生成模型時，系統會降級到 `heuristic-only`，常見模板化文案仍可跑完整流程。
