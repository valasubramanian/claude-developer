# Domain 2 — Scenarios, Cheat Sheet & Practice Questions

## Cheat sheet

| Topic | Key facts |
|---|---|
| **Stop reasons** | `end_turn` ✅ · `max_tokens` ⚠️ truncated · `tool_use` → run tools · `pause_turn` → resend · `refusal` (HTTP 200!) · `stop_sequence` · `model_context_window_exceeded` |
| **Stream** | `message_start` → `content_block_start`/`delta`/`stop` ×N → **`message_delta`** (stop_reason, cumulative usage) → **`message_stop`** (terminal) |
| **Caching** | Prefix match; order tools → system → messages; ≤4 breakpoints; read 0.1× / write 1.25× (5 min) or 2× (1 h); min prefix 512–4096 tokens; verify `cache_read_input_tokens`; breakpoint at the end of each independently-changing segment; volatile text last |
| **Realtime vs batch** | Batch = 50% off, ≤24 h, no streaming, arbitrary order → join by `custom_id` |
| **Errors** | 400/413/422 fix request (never retry) · 401/403 credentials · 404 model ID · 429 your rate → `retry-after` + jitter · 529 capacity → retry/fallback · 5xx retry · 504 shrink/stream. SDK retries 2× by default — don't stack loops |
| **Structured output** | `output_config.format` json_schema or strict tool; still check `stop_reason`; validate |
| **Files** | Block type ↔ MIME; PDF/text → `document`, images → `image`, Office → convert first; delete/expire files; not on Bedrock/Vertex |
| **Config** | CLAUDE.md = context (stacks); settings.json = enforcement (deny > ask > allow; managed > CLI > local > project > user). Pin full model IDs in CI/prod. Version prompts with an eval gate. Headless CI must pre-allow tools |
| **Spec** | Functional (what) vs infrastructure (how much/where) → simplest Claude mechanism |

## Worked scenarios
**S1 — Support chat truncation.** Users see answers end mid-sentence. Handler ends at first `content_block_stop`. → Read `stop_reason` in `message_delta`, finish on `message_stop`, flag `max_tokens` (offer "continue"), maybe raise `max_tokens`. *Most direct fix is event semantics, not bigger limit or non-streaming.*

**S2 — Doc review cost.** System+tools (5k) static; per-customer policy changes a few times/day; question varies. One breakpoint after the question → no reuse. → BP after tools/system, BP after policy, question after. Optionally `ttl:"1h"` for the policy if gaps > 5 min.

**S3 — Nightly classification.** 300k tickets, results needed by morning. → Batch API; shared instructions cached (1 h TTL); `custom_id = ticketId`; handle `errored/expired` per item; poll or webhook-less polling; Haiku tier.

**S4 — 429 storm.** After a marketing spike, workers retry every 1 s. → honor `retry-after`, jittered exponential backoff, concurrency cap/queue, monitor `anthropic-ratelimit-*`, request limit increase. *Not* "switch to a bigger model".

**S5 — Overloaded fallback.** 529s at peak. → bounded retries then fallback to an eval-validated alternative model (or queue); keep structured-output validation; accept cache cold-start; alert.

**S6 — Mixed uploads.** Users upload PDF, PNG, DOCX, XLSX. → MIME sniff; PDF→`document`, PNG→`image`; DOCX/XLSX→convert (text/PDF) or code-execution; reject unknowns; Files API for >inline limits; delete after.

**S7 — Works locally, not in CI.** `claude -p` hangs/denies. → headless can't prompt: allowlist tools, `--max-turns`, secrets, pinned model, plugin installable.

**S8 — "Claude ignores our rule".** Rule in CLAUDE.md. → move to `permissions.deny` / hook; keep CLAUDE.md for guidance.

**S9 — Prod broke after weekend.** Config used alias `sonnet`; new model rejects `temperature`. → pin full ID; eval gate before bumping; remove removed params.

## Practice questions (answers at the end)

**Q1.** A streaming handler appends `text_delta` text and finishes on the first `content_block_stop`. Responses containing a text block followed by a `tool_use` block never run the tool. Most direct fix?
A. Add a retry when no tool call is seen. B. Keep consuming until `message_stop` and read `stop_reason` from `message_delta` to decide whether to run tools. C. Switch to non-streaming and set `tool_choice` to force the tool. D. Increase `max_tokens`.

**Q2.** Logs show: `400 invalid_request_error: prompt is too long` followed by five retries with exponential backoff, then failure. Best correction?
A. Increase the backoff cap. B. Fall back to a cheaper model. C. Stop retrying; count tokens before sending and trim/compact the input (or chunk). D. Raise the SDK `maxRetries`.

**Q3.** A service wraps `client.messages.create` in a loop of 3 attempts and leaves the SDK default retries. During an outage the API receives roughly 9 requests per call. Fix?
A. Add jitter only. B. Set one layer's retries to 0 (or tune `maxRetries`) so retries are owned once. C. Replace with a longer timeout. D. Catch `Error` and inspect message text.

**Q4.** Which error is the right trigger for switching to a fallback model?
A. 400 for a removed parameter. B. 401. C. 529 `overloaded_error` that persists after backoff. D. 404 because the model string is misspelled.

**Q5.** A user uploads a `.docx` and the code sends it as `{type:"document", source:{type:"file",file_id}}` → 400. Correct correction?
A. Use an `image` block. B. Convert to text or PDF (or analyse it via code execution) before sending. C. Base64 encode it inline. D. Retry with a larger `max_tokens`.

**Q6.** Batch job results are zipped to inputs by array position and a few rows are mismatched. Why and fix?
A. Batches are FIFO; add sleep. B. Results arrive in any order; join by `custom_id`. C. Use streaming. D. Set `temperature` to 0.

**Q7.** A team keeps "never modify files under /migrations" in CLAUDE.md; a teammate's run edits them. Fix?
A. Make the CLAUDE.md line bold. B. Add a `permissions.deny` rule (or PreToolUse hook) in committed `.claude/settings.json`. C. Put it in `~/.claude/settings.json`. D. Lower the model effort.

**Q8.** Prod suddenly returns 400s on calls that worked last week; code uses `model: "sonnet"` alias and `temperature: 0`. Most likely cause and fix?
A. Network issue; retry. B. Alias floated to a newer model that rejects sampling params; pin a full model ID and remove the params after eval. C. Raise rate limits. D. Disable streaming.

**Q9.** Stream ends (socket closes) after `content_block_delta`s but before `message_delta`. The UI shows the text as the final answer. Defect?
A. Missing `message_stop`/`stop_reason` ⇒ incomplete; treat as failed/partial and retry or continue. B. `max_tokens` too low. C. Wrong `anthropic-version`. D. None; connection close means done.

**Q10.** Requirement: "Return JSON matching our ERP schema; failures must not corrupt the ERP." Which design is strongest?
A. Ask nicely for JSON. B. `output_config.format` json_schema + check `stop_reason` ≠ max_tokens/refusal + validate before writing. C. Prefill `{`. D. Temperature 0.

**Q11.** A chat app resends the entire history each turn and cost rises linearly. Cheapest meaningful improvement without changing behaviour?
A. Smaller model. B. Cache breakpoint at the end of the stable history prefix (system/tools/earlier turns), verify `cache_read_input_tokens`. C. Shorter `max_tokens`. D. Batch API.

**Q12.** Which statement about "business → build requirements" is correct?
A. Infrastructure requirements say what the feature does. B. Functional = what/acceptance behaviour; infrastructure/quality = how much and where (latency, throughput, cost, residency); both drive model/API choices. C. Choose the agent architecture first, then derive requirements. D. Requirements are unnecessary if the prompt is good.

**Q13.** CI job `claude -p "review"` stalls. Likely cause?
A. Tool needing approval can't be answered headlessly; pre-allow tools / set `--max-turns` and run in a sandbox. B. API key too long. C. Streaming disabled. D. CLAUDE.md too short.

**Q14.** 429 with header `retry-after: 12`. Correct behaviour?
A. Immediately retry on a different model. B. Wait ≥12 s (plus jitter) before retrying and reduce concurrency. C. Treat as invalid request. D. Retry 10× at 100 ms.

### Answers
1 **B** · 2 **C** (400 never retried; token count & trim) · 3 **B** · 4 **C** · 5 **B** · 6 **B** · 7 **B** · 8 **B** · 9 **A** · 10 **B** · 11 **B** · 12 **B** · 13 **A** · 14 **B**

## Rapid-fire: "which is the *most direct* fix?"
Exam distractors are usually *plausible-but-indirect*: raise limits, switch model, retry, increase lifetime, shorten prompt. Ask: **what exact fact in the stem is wrong?** (never read stop_reason → read it; one breakpoint → two; retrying 400 → don't; two retry layers → one; wrong block type → right block/convert.)

## Further practice (hands-on)
- Break `02-streaming-terminal-events.ts` in a new way (drop `message_delta`) and write the test first.
- Add a `circuit breaker` to `04-resilient-client.ts` (open after 5 consecutive 529s for 30 s).
- Build a 20-item golden set and a CI script that runs it against a pinned model on each prompt change.
