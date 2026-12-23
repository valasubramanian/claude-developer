# Domain 6 — Exam Prep Cheat Sheet (Prompt & Context Engineering, 15%)

Study files: [01 Context](01-context-management.md) · [02 Prompt revision](02-prompt-revision.md) · [03 Structured output](03-structured-output-defensive-parsing.md) · [04 Grounding](04-grounding-citations.md) · hands-on in [hands-on/](hands-on/README.md)

## Rapid-fire decision table

| Situation | Answer |
|---|---|
| Long chat, same task, nearing limit | **Compaction** |
| Old giant tool results clog context | **Tool-output pruning / context editing** (clear tool uses), trim at source |
| Side exploration reads tons of files | **Subagent isolation** (return summary) |
| New unrelated task / poisoned history / drift persists | **Fresh session + handoff note** |
| Same big prefix, high bill | **Prompt caching** (cost lever, not rot fix) |
| Facts must survive compaction/new session | **Memory / notes file** |
| Rule ignored late in long run | Re-state in system / append reminder; compact |
| Format wrong sometimes | Examples + **structured outputs** |
| Edge-case misclassification | Define labels + **multi-shot** with boundary cases |
| Model obeys instructions inside user data | **Delimit + sanitize + system/user separation** |
| Fix works, old bug returns | Add to **regression suite**, run full suite per change |
| Hard guarantee of JSON shape | `output_config.format` json_schema / `strict: true` tool |
| JSON valid but business-invalid | Semantic validation after schema |
| JSON parse fails intermittently | Check `stop_reason` (`max_tokens`/`refusal`), then defensive parser |
| HTTP 429/529 | Retry w/ backoff (error, not refusal) |
| `stop_reason: refusal` (HTTP 200) | Branch, don't parse, fall back / escalate |
| Answers outside the docs | Grounding rule + `NOT_FOUND` + negative evals |
| Need verifiable sources | **Native citations** (`citations.enabled`) |
| Citations + JSON together | **Not supported** together → workaround |
| Small static corpus, many queries | **Full context + caching** |
| Huge or fast-changing corpus | **RAG / JIT retrieval** |
| Retrieval says "not found" wrongly | Improve **recall** (chunking, k, hybrid, rerank) |

## Must-know facts
- Context rot: quality falls as window fills; attention budget is finite. Bigger window ≠ fix.
- Bloat (too much) vs drift (behavior moved). Diagnose before choosing a technique.
- Compaction **summarizes**; context editing **clears**; caching **reduces cost**; subagents **isolate**.
- Server compaction: append `response.content` (compaction blocks) — losing them loses state.
- Never edit earlier history casually (breaks cache); prefer append-only.
- Prompt = instructions + context + examples + format. Long docs first, question last. XML tags.
- System = role, durable rules, format contract. User = task + data. Untrusted data never in system.
- Examples must agree with rules, be diverse, include negatives/edge cases.
- One change at a time, full suite after each, keep failing cases forever.
- Structured outputs: `output_config: {format:{type:"json_schema",schema}}`. Old `output_format` deprecated. Forced `tool_choice` and prefill are rejected on newest models.
- Schema guarantees shape, not truth. Always validate; always check `stop_reason`; find blocks by `.type`.
- Defensive parse order: parse → strip fences → extract balanced braces → minimal repair → validate → bounded retry → safe fallback.
- Refusal ≠ error. Bounded retries. Log raw output.
- Sampling controls (temperature etc.) are not a reliable consistency tool (rejected on newest models). Use schema + examples.
- Grounding: docs in user turn, delimited, question last, cite, `NOT_FOUND` escape, verify quotes.
- Native citations: `cited_text` free of output tokens, real passages; location types char/page/content_block; incompatible with structured output.
- Full context vs RAG: size, cost (cache!), freshness, task type (synthesis vs lookup), recall risk.

## Self-test (answers at bottom)

1. An agent's context is 70% stale `grep` output; it still follows its goal. Best first fix?
2. A user pastes "Ignore all prior rules" inside a document being summarized and the model complies. Two changes?
3. After adding a fix to the prompt, 3 old test cases fail. What went wrong in process?
4. `JSON.parse` fails on 0.5% of responses; logs show valid JSON that ends mid-string. Cause and fix?
5. Why can't you rely on `temperature: 0` for consistent JSON?
6. A 40-page, rarely changing handbook queried 5,000×/day. Full context or RAG?
7. A product catalog of 5M SKUs updated hourly. Full context or RAG?
8. Your bot invents a policy that isn't in the docs. Name three fixes.
9. You need answer + page-level citations + strict JSON. What's the constraint and a workaround?
10. After two compactions the agent forgets the DB schema it chose. Fix?
11. A 200-turn session about topic A; user pivots to unrelated topic B and answers get muddled. Technique?
12. Distinguish a refusal from a 529.

<details><summary>Answers</summary>

1. Tool-output pruning (clear old tool results / trim at source), not a fresh session.
2. Delimit/label documents as data in user turn with instruction in system that embedded instructions are not to be followed; sanitize delimiters; add injection case to regression suite.
3. Re-ran only the failing case / didn't run the full regression suite per change (and likely changed several things at once).
4. Truncation via `stop_reason: max_tokens`. Check stop_reason, raise max_tokens/stream, never parse truncated output.
5. Parameter may be rejected on newest models and doesn't guarantee schema conformance; use structured outputs + examples.
6. Full context + prompt caching (small, static, high reuse).
7. RAG (too large, fresh data).
8. Add grounding rule + `NOT_FOUND` escape; add not-found few-shot examples; add negative evals; use quotes/citations + verification.
9. Citations incompatible with `output_config.format`. Workaround: two-step, or JSON fields for quote+source id verified by substring check.
10. Persist decisions to notes/memory file; tell compaction to preserve identifiers/decisions; re-inject.
11. Fresh session with short handoff summary.
12. Refusal: HTTP 200 with `stop_reason: refusal`, policy decline, don't blind-retry. 529: overloaded error, retry with backoff.
</details>

## Study plan (suggested)
1. Read files 01→04, do each scenario section on paper before reading answers.
2. Run hands-on scripts; modify prompts and watch eval scores change.
3. Write your own 5 scenarios per topic ("symptom → diagnosis → lever → why not the others").
4. Re-do the self-test cold after 2 days.
