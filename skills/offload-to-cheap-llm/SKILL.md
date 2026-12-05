---
name: Offload to a cheap LLM first
description: >-
  Use before bulk or mechanical text work (extracting fields, tagging or sorting
  items, summarizing long text, first drafts, reformatting, boilerplate code) to
  send it to a cheap or local model and save frontier-model tokens.
---
# Offload to a cheap LLM first

A cheap or local model costs little per token. Send grunt work to it; keep the frontier model for planning, judgment, final review, and anything user-facing that needs care. Pairs with the `llm-offload` CLI in this org.

## How to call
```
echo "<input text + instructions>" | python3 llm_offload.py --task <task> [--json] [--system "..."]
```

| task | model tier | use for |
|---|---|---|
| `extract` | fast | pulling fields out of emails and postings (add `--json`) |
| `bucket` | fast | shortlist / skip, tagging, classifying |
| `draft` | smart | short replies, summaries, rewrites |
| `general` | smart | anything else mechanical |

If it exits with code 2 the backend is down: do the work normally.

## Rules
1. Put every rule the model needs into the prompt (thresholds, deny lists, required points, output schema). Small models follow explicit rules well and guess poorly.
2. Never send fast-tier output to anyone. Anything that goes out uses `draft` and is reviewed first.
3. Spot-check the result; redo it yourself only if it is wrong.
4. Batch several items into one call when you can.
5. Never paste secrets into prompts.
6. Keep cloud reasoning for plans, decisions and final quality.
