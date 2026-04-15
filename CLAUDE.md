# Claude Code 使用說明

這個倉庫可以直接在 Claude Code 中使用。

當用戶要求使用 `humanize` 優化中文文案時，執行：

```bash
python3 humanize.py --text "{完整用戶請求}" --output-root ./runs
```

如果是第一次使用，可以先運行：

```bash
python3 scripts/bootstrap_runtime.py
```

注意：

- 保留用戶完整輸入，尤其是 `原文`、`原稿`、`正文` 後面的長文本。
- 不要傳 `--mode rewrite`。
- 不要手寫 challenger。
- 不要自己總結替代官方輸出。
- 如果輸出中有 `=== HUMANIZE_FINAL_RESPONSE_BEGIN ===` 和 `=== HUMANIZE_FINAL_RESPONSE_END ===`，最終只返回 marker 中間的 markdown。

如果當前環境沒有可檢測的宿主 active model，可以配置本地 OpenAI-compatible endpoint：

```bash
export HUMANIZE_GENERATION_BACKEND=local
export HUMANIZE_LLM_BASE_URL=http://127.0.0.1:54841/v1
export HUMANIZE_LLM_MODEL=<your-local-model-id>
```

沒有生成模型時，系統會降級到 `heuristic-only`，常見模板化文案仍可跑完整流程。
