# 03 — Scenario-Based Problems & Practice Questions

Try each before opening the answer. Format: **Scenario → Your task → Answer (hidden reasoning in "Solution")**.

---

## Part A — Evaluation Design scenarios

### A1. Support bot invents refund policies
A support assistant answers from a 200-page KB. Stakeholders: "It must never invent policy." You have 3 weeks and 2 SMEs.
**Task:** design the eval.

<details><summary>Solution</summary>

- **Goal → criteria:** groundedness ≥ 98% of claims; 0 fabricated policy in critical set; abstains when KB lacks answer; helpfulness not degraded.
- **Dataset:** 150 cases from real tickets (stratified by intent) + 30 unanswerable (not in KB) + 20 adversarial (user pressures "just tell me yes") + every historical incident. Held-out 30%.
- **Graders:** code — cited passage IDs exist and quoted spans appear in KB; judge — faithfulness (one criterion, source-provided, PASS/FAIL/UNSURE); judge — abstention correctness on unanswerables (can be code: contains "couldn't find" pattern + no policy claim).
- **Calibration:** SMEs label 100 outputs; compute judge κ and *recall on FAIL*; iterate rubric until κ ≥ ~0.7 and FAIL recall high; freeze set.
- **Metrics:** fabrication rate (primary), groundedness, abstention precision/recall, helpfulness win-rate vs baseline; per-intent slices.
- **Gate:** zero tolerance on critical set; else ≤ 2pp drop vs baseline; 3 trials.
</details>

### A2. Judge looks great (94% agreement) but ships bad outputs
Human FAIL rate in the sample is 8%. Judge flags only 3 of 12 human-FAIL items.
**Task:** diagnose and fix.

<details><summary>Solution</summary>

Class imbalance inflates raw agreement. FAIL recall = 3/12 = 25% → judge is lenient. κ will be low. Fix: report per-class recall/precision; oversample FAIL cases in calibration set; anchored rubric with explicit FAIL examples (from disagreements); require quoted evidence; use stronger/different judge; re-measure on frozen set. Consider code checks for objectively detectable failures.
</details>

### A3. Prompt tweak "improved" the average score from 82 → 84
n = 40, single run.
**Task:** is it a real improvement?

<details><summary>Solution</summary>

Probably not demonstrable: small n, single run, nondeterminism. Do k=3–5 trials, per-case diff (which cases flipped?), paired comparison/bootstrap CI, check slices, check for regressions in critical cases. Increase n where variance is high. Also confirm you didn't tune on the same set (use held-out).
</details>

### A4. Choose the grader
For each, pick code / LLM judge / human and justify:
1. Output must be valid JSON matching schema.
2. "Is the summary faithful to the transcript?"
3. "Does the tone feel empathetic to a grieving customer?" (new criterion, high stakes)
4. Agent should call `cancel_order` only after `verify_identity`.

<details><summary>Solution</summary>

1 code (schema validation). 2 LLM judge, source-provided, calibrated (+ code span check). 3 human first to define/anchor rubric, then judge calibrated against those labels, ongoing spot-checks. 4 code (trajectory assertion on tool-call order).
</details>

### A5. Model upgrade
You're moving from one Claude model to a newer one. Outline regression process.

<details><summary>Solution</summary>

Freeze dataset + baseline scores with old model; run new model with *same* prompt (isolate model effect) then with retuned prompt; diff per case; review newly failing; check API-surface changes (removed params, forced tool_choice, prefill → 400s are integration breakages, not quality); sweep effort/max_tokens; compare cost/latency; canary rollout with monitoring; gate on critical set.
</details>

### A6. Safety classifier component
Classifier flags harmful requests for a moderation pipeline. Metrics?

<details><summary>Solution</summary>

Recall on harmful (miss cost high) and precision / over-refusal on benign (user friction). Report PR curve, threshold choice tied to cost ratio, per-category slices, adversarial paraphrases, and calibration of any confidence score. Accuracy alone is misleading with imbalance.
</details>

---

## Part B — Failure-Mode Diagnosis scenarios

Use **Type → Origin → Trace → Recover** for each.

### B1. 429s at 9am daily
Batch of 5,000 summaries fired concurrently from a cron job; ~40% fail with 429; the code retries immediately in a tight loop.

<details><summary>Solution</summary>

- Type 429. Origin: your code (burst volume + retry storm). Trace: request rate vs limits; retry loop amplifies.
- Recover: throttle with concurrency limit/queue; exponential backoff + jitter honoring `retry-after`; since non-latency-sensitive → Message Batches API; consider prompt caching to cut token throughput; request limit increase if sustained.
</details>

### B2. JSON parse error, intermittent
`json.loads` fails ~3% of the time. Raw outputs end mid-object. `stop_reason` = `max_tokens` in those cases.

<details><summary>Solution</summary>

Origin: your `max_tokens` too small for long records (not model format drift). Trace: stop_reason first. Recover: raise `max_tokens` (stream if large), use structured outputs, add schema-valid-rate + truncation alerts. Not: regex repair.
</details>

### B3. "Order #123 has shipped" — it hadn't
Trace:
```
user: where is order 123?
assistant: tool_use get_order(id=123)
user: tool_result "" (empty)         ← your code caught a TimeoutError, returned ""
assistant: "Order #123 has shipped and arrives Friday."
```

<details><summary>Solution</summary>

Type: hallucination. Origin: integration (swallowed error produced empty result; model filled the gap). Trace pinpoint: tool_result hop. Recover: return `is_error: true` with message ("order service timed out; no data"), retry the tool call in code with backoff, instruct model to report inability rather than guess; add test: tool failure → response must not assert status. Fix the cause (error handling), not "don't make things up".
</details>

### B4. Agent stops after step 1 of 5
Prompt: "Process these 5 invoices." Model outputs "I'll process invoice 1 now…" then conversation ends. `stop_reason` = `end_turn`; no tool_use blocks.

<details><summary>Solution</summary>

Type: under-acting. Check: is the tool in `tools`? Is `tool_choice` none? Does the loop exit on first text? If tools present and loop fine → prompt/tool description lacks completion criteria. Recover: define explicit done condition, instruct to proceed without asking for confirmation between items, clearer tool description, programmatic completion check that re-prompts with remaining items, raise effort if multi-step reasoning is shallow. If `stop_reason` had been `max_tokens`, raise it instead.
</details>

### B5. 400 after upgrading model
Same code worked on previous model. Now: `400 invalid_request_error`. Request ends with an assistant message `{"role":"assistant","content":"{"}` and sets `temperature`.

<details><summary>Solution</summary>

Origin: your request — assistant prefill and sampling params are rejected on newer models. Not retryable. Recover: remove prefill; use structured outputs / prompt for JSON; drop unsupported sampling params; re-run regression suite. Read model-specific migration notes.
</details>

### B6. Forgets the user's allergy
20-turn recipe assistant: turn 2 user says "I'm allergic to peanuts." Turn 18 suggests satay. Logging shows your app keeps only the last 10 messages.

<details><summary>Solution</summary>

Context loss, origin integration (window truncation). Recover: persist durable user facts in system prompt/profile or memory; summarize/compact rather than drop blindly (preserve compaction blocks); test "constraint retention at turn N" in eval.
</details>

### B7. Inconsistent triage labels
Same ticket gets "billing" vs "account" across runs ~25%. Prompt: "Classify the ticket into a category."

<details><summary>Solution</summary>

Origin: underspecified categories (model output variance on ambiguous task). Trace: request byte-identical across runs → not integration. Recover: define categories with decision rules + borderline examples, enum-constrained structured output, canonical input formatting; measure agreement over N runs; for truly ambiguous items allow `needs_review`. Calibrate with human labels.
</details>

### B8. Valid JSON, missing `due_date`
Schema requires `due_date`; model sometimes omits when the source lacks a date.

<details><summary>Solution</summary>

Model output issue (not an API error). The schema/instruction doesn't say what to do when absent. Fix: allow `null` explicitly with instruction "use null if not stated", make field required via structured outputs, validate in code. Don't force a fake date.
</details>

### B9. Over-refusal
Medical-education platform; model refuses to discuss drug dosage thresholds. Same prompt w/o system prompt context.

<details><summary>Solution</summary>

Origin: prompt lacks legitimate context (and perhaps classifier-level behavior). Add deployment context (audience: clinicians/students, purpose), scope, and expected style; test benign set for over-refusal rate; handle `stop_reason: refusal` explicitly; don't spam retries.
</details>

### B10. Tool call args hallucinated
`send_email(to="john@acme.com")` — user never gave an address; none in context.

<details><summary>Solution</summary>

Model fabricated required arg. Fixes: tool description says "ask user if recipient not provided"; make lookup tool available (`find_contact`); validate args in code (reject → `is_error` with "recipient unknown, ask user"); confirmation gate for outbound actions; eval case: missing-info → asks clarifying question.
</details>

---

## Part C — Exam-style questions (answers at bottom)

**1.** A request returns 400. What is the most appropriate recovery?
A. Retry with exponential backoff  B. Fix the request  C. Switch to a bigger model  D. Wait for `retry-after`

**2.** Response JSON is valid but a required field is missing. Origin?
A. Your code  B. Claude output mistake  C. Network  D. Rate limit

**3.** Which grader should be tried first for checking that output matches a JSON schema?
A. Human  B. LLM judge  C. Code-based  D. Pairwise judge

**4.** An LLM judge shows 95% agreement with humans on a set where 95% of items are PASS. What should you check next?
A. Nothing, it's great  B. Per-class recall/κ  C. Increase temperature  D. Add verbosity

**5.** The tool call errored; your code returned an empty string; the model reported success. Best fix?
A. Add "never hallucinate" to prompt  B. Return `is_error` result with message and handle failure  C. Lower max_tokens  D. Use bigger model

**6.** Which is transient and appropriate to retry?
A. 400  B. 401  C. 529  D. 404

**7.** Which change is a regression-test best practice?
A. Rerun only failed cases  B. Compare per-case results against a pinned baseline  C. Only track average  D. Update golden answers to match new outputs automatically

**8.** `stop_reason` is `max_tokens` and JSON is cut off. Fix?
A. Regex-repair  B. Raise `max_tokens` / stream  C. Ask model to be polite  D. Retry same request

**9.** Best defense against position bias in a pairwise judge?
A. Longer prompt  B. Swap answer order and require consistent verdict  C. Lower temperature only  D. Use the same model

**10.** The model forgets a constraint from turn 2 at turn 25. First diagnostic step?
A. Switch model  B. Inspect the exact request sent at turn 25 for the constraint  C. Increase temperature  D. Add more tools

**11.** Which metric pair is appropriate for a refusal/safety eval?
A. BLEU and ROUGE  B. Recall on harmful + over-refusal on benign  C. Latency only  D. Perplexity

**12.** The agent describes an action but never calls the tool, `stop_reason` = `end_turn`, tool is registered. Most likely?
A. Rate limit  B. Under-acting from prompt/tool description ambiguity  C. Network error  D. Context overflow

**13.** In Debug Flow, "Trace" means:
A. Log the error name  B. Find where in Req → Tool call → Tool result → Res the first wrong step occurred  C. Retry  D. Switch provider

**14.** Same input yields different category labels across runs; requests are identical. First lever?
A. Retry until match  B. Tighten category definitions + enum-constrained output + examples  C. Bigger max_tokens  D. Remove system prompt

**15.** Why keep a frozen human-labeled calibration set for the judge?
A. To train the judge  B. To detect judge regressions when its prompt/model changes  C. To reduce cost  D. To increase score

### Answers
1 B · 2 B · 3 C · 4 B · 5 B · 6 C · 7 B · 8 B · 9 B · 10 B · 11 B · 12 B · 13 B · 14 B · 15 B

---

## Part D — Rapid-fire recall
- Debug Flow? **Type → Origin → Trace → Recover**
- Retry-worthy statuses? **429, 500, 529, network/timeouts**
- Never-retry-unchanged? **400, 401, 403, 404, 413**
- Judge calibration metrics? **% agreement, Cohen's κ, per-class precision/recall**
- Grader preference? **Code > LLM judge > human (human calibrates)**
- Strongest fix for format drift? **Structured outputs / strict schema**, then validate + targeted retry
- Strongest fix for hallucination? **Grounding + abstention permission + fix upstream retrieval/tool errors + verify claims**
- Context loss fix? **Fix history assembly; durable facts in system/memory; compaction preserved**
