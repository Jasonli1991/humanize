---
name: humanize
description: Chinese Copy Humanizer - Use this skill when the user wants to generate or optimize Chinese communication copy so it sounds more human, more natural, less templated, and less like polished AI writing. 中文文案去 AI 味和人味優化 skill，適合自媒體文案、客戶郵件、微信回覆、售後溝通、面試跟進、上级汇报、產品宣傳和社群通知。The user normally only needs to provide the task and constraints. If they also provide an original draft, the skill switches to rewrite mode automatically.
metadata:
  version: "0.1.6"
  copaw:
    emoji: "📝"
    requires:
      bins:
        - python3
---

> Important: all `scripts/` paths are relative to this skill directory.
> Preferred entrypoint: `cd {this_skill_dir} && python3 humanize.py --text "{entire_user_request}" --output-root ./runs`
> Lower-level scripts still work via: `cd {this_skill_dir} && python3 scripts/...`
> The runtime and model cache live under `${COPAW_WORKING_DIR:-~/.copaw}/models/humanize/`.
> In agent shell calls, prefer one-line commands. Do not paste backslash-continued multi-line commands. Always set the shell tool timeout to at least `120` seconds for `python3 humanize.py`.
> 用戶可見輸出硬規則：如果 `python3 humanize.py ...` 打印 `=== HUMANIZE_FINAL_RESPONSE_BEGIN ===` / `=== HUMANIZE_FINAL_RESPONSE_END ===`，這兩個標記中間的 markdown 就是最終答案。必須原樣粘貼給用戶，不能總結、不能改寫、不能只給最終文案、不能寫“已經幫你優化完成了”。用戶要看的就是完整過程。
> Final relay rule: if `python3 humanize.py ...` prints `=== HUMANIZE_FINAL_RESPONSE_BEGIN ===` / `=== HUMANIZE_FINAL_RESPONSE_END ===`, return exactly the markdown between them as the final answer. Do not summarize it, do not paraphrase it, and do not add any explanation.
> Fallback relay rule: if the shell output is truncated or the final response block is not visible, open the latest `user-visible.md` in the run directory and return that markdown exactly.
> Invocation rule: do not build helper JSON or temporary Python snippets to call this skill. Invoke `python3 humanize.py` directly.
> Forbidden invocation: do not call `copaw skills run humanize`, `python -m skills.humanize...`, or any package-style wrapper. Do not pass `--mode`; rewrite mode is inferred automatically from the full `--text` request or `--original`. They are not the canonical entrypoint for this skill.
> Preservation rule: pass the user's full request verbatim via `--text` by default. If the request contains `原文`, `原稿`, `正文`, `draft`, or a long draft body, never reinterpret it into separate `--task` / `--constraints` arguments and never drop the original draft.
> Compatibility rule: this skill is not CoPaw-only. CoPaw / OpenClaw style agents should use the same `SKILL.md + python3 humanize.py --text ...` flow. The CoPaw installer is only a convenience sync script for the currently known CoPaw workspace path, not a separate skill protocol. Claude Code and other local coding agents can invoke the same CLI after reading this `SKILL.md`.

# Humanize

## What This Skill Does

This skill is a practical AutoResearch-style loop for one narrow job:
optimize Chinese communication copy until it reads more like something a real
person would send.

The user normally only needs to define:

- `task`: what situation this message is for
- `constraints`: hard limits such as length, phrases to keep, or phrases to avoid

Optional:

- `original draft`: only when the user wants rewrite mode instead of generate mode

This skill then:

1. Bootstraps a local runtime and downloads the default local scorer model
2. Normalizes the user's input into a spec and session mode
3. Creates a run folder with the spec and drafts
4. Generates a baseline when the user did not provide one
5. In rewrite mode, adds `direct-rewrite` from the current main model to the candidate pool
6. Generates heuristic challenger drafts such as `heuristic-natural` and `heuristic-balanced`
7. Scores every candidate in one unified pool with the official local scorer
8. If the best candidate improves but fails the quality gate, repairs best-so-far with `direct-repair` plus heuristic repair candidates
9. Persists a small strategy state so the next run starts from the better policy bias
10. Records each round in JSON and renders a visible report so the process is inspectable

V2 product rule:

```text
humanize is not competing against the main model's direct rewrite.
It includes the main model's direct rewrite in the candidate pool,
then uses the local scorer + repair loop to choose the steadier version.
```

## First Run

Before the first evaluation, bootstrap the local runtime:

```bash
cd {this_skill_dir} && python3 scripts/bootstrap_runtime.py
```

This installs a dedicated venv under CoPaw's working directory and downloads
the default scorer model:

- `BAAI/bge-reranker-v2-m3`

## Inputs You Need From The User

Always collect or infer these before you start iterating:

- `task`
- `hard_constraints.min_chars` / `hard_constraints.max_chars` when length matters
- `hard_constraints.must_include` when facts must be preserved
- `hard_constraints.banned_phrases` for phrases the user dislikes

Optional:

- `original draft`

Default assumptions for V1:

- `goal`: built in, unless the user explicitly overrides it
- `max_rounds`: defaults to `3`, and stops early when the quality gate passes
- `style_notes`: infer from the task and constraints unless the user adds special tone requirements
- `session_mode`: `generate` unless the user provides an original draft

If the user does not explicitly give a spec file, create one in the run folder.
If the user does not provide a custom `goal`, use the built-in default goal internally:

```text
更像真人自然發送的中文溝通訊息，減少模板腔、客服腔、公告腔和過度AI潤色感。保持清楚、可信、有分寸。
```

## Product Semantics

This skill follows one product rule:

- the user only needs to express intent and necessary boundaries

Split inputs into two layers.

### Task Semantics: infer automatically

These are part of the task itself, not extra user constraints.
Infer them automatically from the user's intent.

Examples:

- `給催進度客戶發郵件回覆` means:
  - output should look like an email reply, not a one-line chat message
  - recipient is a customer
  - tone should be professional, natural, and clear
  - structure should usually include greeting + current progress + next step / time point

- `給催進度客戶發微信回覆` means:
  - output should look like a short WeChat-style message
  - recipient is a customer
  - tone should be natural, concise, and human

- `給老板汇报進度` means:
  - recipient is a manager
  - tone should be direct, stable, and not too casual

Do not ask the user to restate these semantics as constraints.
If the task already says `郵件`, `微信`, `客戶`, `上级`, `面試官`, or similar, the skill should understand the output form and default tone on its own.

### User Constraints: only when explicitly stated

Only treat something as a hard constraint if the user clearly says it.

Examples:

- `保留“明天下午”和“財務”`
- `控制在 90 字內`
- `不要出現“感謝您的耐心等待”`
- `不要太像模板回覆`
- `更強势一點`
- `不要承諾今天回覆`

If the user did not state a constraint, do not invent one.
No hidden hard limits. No forced formatting rules beyond what the task semantics already imply.

### Priority Order

When these layers interact, apply them in this order:

1. user explicit constraints
2. task semantic defaults
3. built-in humanize defaults

Example:

- task = `給催進度客戶發郵件回覆`
- constraint = `控制在 60 字內`

Then the output should still try to behave like an email reply, but the explicit length limit wins.

## Default Behavior

When this skill is triggered, treat the following as the default workflow.
The user should **not** need to restate these execution steps each time.

Unless the user explicitly asks for a different mode, always:

1. Normalize the user's message with `scripts/prepare_run.py`
2. If `session_mode = generate`, generate exactly one baseline draft from task + constraints
3. If `session_mode = rewrite`, treat the user's original message as `baseline`
4. Generate multiple challenger drafts with different profiles
5. In rewrite mode, include `direct-rewrite` as a candidate, not as the automatic return value
6. If the best candidate improves but still fails the quality gate, run repair from best-so-far with `direct-repair` plus heuristic repairs
7. Run the full visible session
8. Show the user:
   - baseline text
   - every round's candidate texts
   - final challenger text
   - baseline score
   - every candidate's score
   - failure tags
   - selected candidate per round
   - challenger score
   - delta
   - keep/discard decision
   - session trace
   - a human-readable process summary
   - report.html path

These are default responsibilities of the skill.
Do not ask the user to additionally request the full process.
When the skill runs, always reveal the optimization process by default.
After the official run finishes, do not append a second manual rewrite that overrides the skill result.
Relay the official humanize output first. Only provide an extra manual suggestion if the user explicitly asks for another variant.

For normal QwenPaw / CoPaw execution, call the skill with the raw user request:

```bash
cd {this_skill_dir} && python3 humanize.py --text "{entire_user_request}" --output-root ./runs
```

Do not summarize the user's request into `--task` and `--constraints` unless the user did not provide an original draft and the request is already a simple generation task. If there is any `原文` / draft content, `--text` is mandatory so the parser can switch to rewrite mode itself.

If the user only says something like "generate a more human customer reply",
you should still follow the full visible session flow automatically.

## Non-Negotiable Rules

- Do **not** replace the official local scorer with ad-hoc rule-only scoring just because `torch` or `transformers` look complex.
- `scripts/score_copy.py`, `scripts/compare_candidates.py`, and `scripts/run_session.py` automatically re-enter the managed runtime. Use them as-is.
- If the runtime is missing, run `python3 scripts/bootstrap_runtime.py` once. If scoring still fails, report the failure. Do not invent a fake keep/discard result.
- If `run_from_brief.py` succeeds and prints `HUMANIZE_USER_VISIBLE_SUMMARY`, treat that as the canonical result. Do not overwrite it with a separate handcrafted rewrite or a conflicting final answer.
- If the tool output contains `=== HUMANIZE_FINAL_RESPONSE_BEGIN ===` and `=== HUMANIZE_FINAL_RESPONSE_END ===`, your final user-facing reply must be exactly the markdown between those markers. Do not summarize it, do not paraphrase it, and do not add another conclusion after it.
- After relaying that block, stop immediately. Do not append praise, explanation, bullets, follow-up questions, or any extra sentence after the block.
- For normal use, do **not** switch into a debug flow with `prepare_run.py` + handwritten `challenger.txt` + manual compare loops. That is only for debugging when the user explicitly asks for debugging.
- If `python3 humanize.py ...` times out, retry the same official command once with a longer timeout. Do not fall back to manual candidate writing, manual scoring, or subjective winner selection.
- Do not run a sequence like "prepare run -> handwrite several challengers -> compare them manually -> recommend a lower-scoring rewrite". That violates the skill's canonical flow.
- Do not generate ad-hoc `python -c` wrappers, JSON builders, or helper scripts just to pass the user's text into this skill. Use the top-level `python3 humanize.py` command directly.

## Default Workflow

### Preferred: Run One Full Visible Session

Preferred single-entry command:

```bash
cd {this_skill_dir} && python3 humanize.py --text "用 humanize 幫我生成並優化一條中文溝通訊息。任務：給催進度客戶發微信回覆。約束：保留"明天下午"和"財務"，控制在90字內。" --output-root ./runs
```

This command:

- `spec.yaml`
- `source.txt`
- `parse-result.json`
- `baseline.txt`
- `challenger.txt`
- `baseline.generation.json` and `challenger.generation.json` when drafts are auto-generated
- `session-trace.json`
- `session-trace.md`
- `user-visible.md`
- `user-visible.html`
- `strategy-state.before.json`
- `strategy-state.after.json`
- `compare-result.json`
- `report.html`

Mode behavior:

- If the user provided an original draft, `run_from_brief.py` automatically uses the original draft as baseline and only auto-generates the challenger unless explicitly overridden.
- In rewrite mode, Round 1 defaults to `direct-rewrite` + `heuristic-natural` + `heuristic-balanced` when a generation backend is available.
- In rewrite repair rounds, the model repair candidate is `direct-repair`, based on best-so-far rather than a fresh rewrite from the original.
- If the user did not provide an original draft, `run_from_brief.py` automatically generates both baseline and challenger unless explicitly overridden.
- The iteration budget defaults to `max_rounds=3`; this is a ceiling, not a requirement to run all rounds.
- The run stops early when the selected candidate improves beyond the margin and passes the quality gate.
- To override the ceiling, call `python3 humanize.py --max-rounds 5 --text "..."` or set `HUMANIZE_MAX_ROUNDS=5`. Values are clamped to `1..5`.
- Extra rounds are driven by failure tags such as copied baseline, source-template carryover, bad splice, placeholder output, or over-compression.
- The skill persists a lightweight strategy state under `${COPAW_WORKING_DIR:-~/.copaw}/models/humanize/strategy-state.json`.
- At the end, prefer showing `user_visible_summary_markdown` directly to the user instead of only listing file paths.
- `run_from_brief.py` now prints a human-readable process summary to stdout before the JSON payload. Prefer relaying that summary directly.
- When relaying results, do not collapse the run into a one-line summary. Show baseline, round-by-round candidates, scores, failure tags, selected candidate, and the final decision by default.
- `--baseline-text` and `--challenger-text` are optional override hooks for debugging, not the default UX.
- In rewrite mode, prefer passing the full raw request through `--text`. Do not split a request containing `原文` into `--task` / `--constraints` / `--original-draft` unless you are explicitly debugging parser behavior.

If you need to inspect planning before running the score, prepare the run first.
This is a debug-only path, not the default user flow:

```bash
cd {this_skill_dir} && python3 scripts/prepare_run.py --text "用 humanize 幫我生成並優化一條中文溝通訊息。任務：給催進度客戶發微信回覆。約束：保留"明天下午"和"財務"，控制在90字內。" --output-root ./runs
```

This creates a full run directory containing:

- `spec.yaml`
- `source.txt`
- `baseline.txt`
- `challenger.txt`
- `baseline.score.json`
- `challenger.score.json`
- `compare-result.json`
- `best.txt`
- `rounds.jsonl`
- `report.md`
- `report.html`

Use this flow whenever you want the entire optimization process to be visible.

## Minimal UX For The User

The preferred user input is only:

- the task / recipient context
- any hard constraints that matter

Optional:

- the original message, if the user wants rewrite mode

This means the default product UX is:

```text
用 humanize 幫我生成並優化一條中文溝通訊息。

任務：給催進度客戶發微信回覆
約束：保留"明天下午"和"財務"，控制在 90 字內
```

Loose fallback input is also valid. For example:

```text
用 humanize 幫我生成一條更像真人發的客戶微信，保留"明天下午"和"財務"，控制在90字內。
```

Rewrite mode is also valid. For example:

```text
用 humanize 幫我把這段話改得更像真人一點：
您好，這邊已經和財務同事再次確認過了，預計明天下午會給到您明確回饋。感謝您的理解與支持，如有任何問題請隨時聯絡我。
```

When fields are not labeled, infer:

- `task`: default to a generic Chinese communication optimization task
- `constraints`: only from obvious signals such as `90字內` or quoted keep/avoid phrases
- `original draft`: only when the remaining text looks like a real message body

The mode rule is:

- if the user provides an original draft: `rewrite`
- if the user only provides task + constraints: `generate`

Do not ask the user for a `goal` by default.
Only ask for it when the user explicitly wants a different direction from the
built-in "humanize this Chinese message" behavior.

Do **not** require the user to manually request:

- baseline vs challenger
- score comparison
- keep/discard
- run directory creation
- report.html output

Those are the skill's default responsibilities.

### Manual: Step By Step

#### 1. Create a run folder

```bash
cd {this_skill_dir} && python3 scripts/init_run.py --spec examples/demo_spec.yaml --source examples/demo_baseline.txt --output-root ./runs
```

This prints a run directory path such as `./runs/20260409-130000-demo`.

#### 2. Put the baseline draft into the run folder

Save the current best draft into `baseline.txt`.

#### 3. Score the baseline

```bash
cd {this_skill_dir} && python3 scripts/score_copy.py --spec ./runs/<run-id>/spec.yaml --candidate ./runs/<run-id>/baseline.txt --source ./runs/<run-id>/source.txt
```

#### 4. Generate a challenger

Write one revised draft into `challenger.txt`.

When revising, optimize for:

- more human and believable Chinese phrasing
- less template tone
- less service-script language
- less "perfectly polished AI" feel
- still preserving hard constraints and required facts

#### 5. Compare baseline vs challenger

```bash
cd {this_skill_dir} && python3 scripts/compare_candidates.py --spec ./runs/<run-id>/spec.yaml --baseline ./runs/<run-id>/baseline.txt --challenger ./runs/<run-id>/challenger.txt --source ./runs/<run-id>/source.txt
```

Interpret the result:

- `decision = keep`: promote challenger to best version
- `decision = discard`: keep the existing baseline

#### 6. Record the round

```bash
cd {this_skill_dir} && python3 scripts/record_round.py --run-dir ./runs/<run-id> --result ./runs/<run-id>/compare-result.json
```

Repeat only when the user explicitly asks for more than one round.

#### 7. Render a readable report

```bash
cd {this_skill_dir} && python3 scripts/render_run_report.py --run-dir ./runs/<run-id>
```

This generates `report.md` and `report.html`.

## What The Local Score Means

The exposed score is a single `final_score`, but internally it is a composite:

- `model_score`: how well the candidate matches the user's task + naturalness rubric
- `rule_score`: hard constraints, banned phrases, template-phrase penalties, formatting penalties

This is not an "AI detector" score. It is a "human-like Chinese communication
fit" score.

See:

- `references/scoring.md`
- `references/presets.md`

## Keep / Discard Rule

Default behavior:

- keep only if challenger passes hard constraints
- keep only if challenger beats baseline by at least the configured margin
- otherwise discard and try a different rewrite direction

## Best Practices

- Keep each challenger intentionally different; do not make tiny random edits
- Preserve required facts with `must_include`
- Do not overfit to one phrase-level rule; optimize overall believability
- Show the user the baseline score, challenger score, and keep/discard decision

## Files In This Skill

- `scripts/bootstrap_runtime.py`: first-run installer and model downloader
- `scripts/parse_user_brief.py`: normalize structured or loose user input into spec + session mode
- `scripts/prepare_run.py`: create a run directory from a raw user brief and decide `generate` vs `rewrite`
- `scripts/run_from_brief.py`: one-command wrapper that prepares the run and executes the official scorer
- `scripts/score_copy.py`: score one candidate
- `scripts/compare_candidates.py`: compare baseline vs challenger
- `scripts/create_spec.py`: create a spec file from simple task/constraint inputs, with goal optional
- `scripts/init_run.py`: create a run directory
- `scripts/record_round.py`: append round results to a log
- `scripts/run_session.py`: one-shot visible run with scores, decision, and report
- `scripts/render_run_report.py`: render a human-readable report
- `scripts/install_to_copaw.py`: copy this skill into local CoPaw and enable it
