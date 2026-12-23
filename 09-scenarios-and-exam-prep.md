# 9. Scenarios & Exam Prep — Domain 1

## Quick-reference cheat sheet
- Simplest thing that works: single call → workflow → agent → multi-agent.
- Workflow = code controls flow; Agent = model controls flow.
- Patterns: Chain, Route, Parallel (sectioning/voting), Orchestrator-workers (dynamic), Evaluator-optimizer.
- Loop: call → append full assistant content → run tools → ONE user msg of all `tool_result`s → repeat until `end_turn`.
- Always: max iterations, budget, timeout, error-as-`is_error`, verifier.
- Memory: caching (cost) · context editing (clear) · compaction (summarize) · memory tool (persist, client-side) · subagents (isolate).
- Cost levers: cache → trim → batch → model size → effort → loop caps.

## Official exam facts (from Exam Guide v1.1, Dec 2026)
- Domain 1 = **17%** of scored items. 70 items (60 scored), 120 min, scenario-based multiple choice, pass = scaled 720/1000.
- Three tested skills: **Architecture & Runtime Selection** (file 11), **Agent SDK Construction & Hooks** (file 10), **Agent Pattern Diagnosis** (file 12).
- Item style: describe a defect/trace/requirement, ask for the *most direct* fix. Distractors fix the symptom (raise limits, retry, stronger prompt wording) or expand scope (extra tools/agents). The correct option fixes the root cause at the right layer.
- Neighbouring domains overlap with this one: context management (D6), prompt-cache breakpoints & cost (D5), guardrails/least privilege (D7), tool design (D8).

## Scenario questions (with answers)

**S1.** A pipeline extracts fields from invoices, validates totals, then posts to an ERP. Volume is high; steps never change. Best design?
→ Prompt-chaining workflow (possibly single call + code validation). Not an agent: fixed steps, cost/latency sensitive. Use Batch API if non-urgent.

**S2.** Support bot: 70% simple FAQs, 30% complex billing disputes needing tool lookups. Cost is rising.
→ Routing: cheap model (Haiku) handles FAQs; complex route goes to a tool-using agent on a stronger model.

**S3.** Agent repeatedly calls the same search tool with near-identical queries, burning tokens.
→ Add max iterations + repeated-call detection, return informative tool results ("0 results; try different terms"), budget cap, clearer success criteria in prompt.

**S4.** A research task needs to read 40 documents; the main agent's context fills up and quality drops.
→ Orchestrator + subagents (each reads some docs, returns summaries); or context editing/compaction; store findings in memory/files.

**S5.** Long-running coding agent loses earlier decisions after compaction.
→ Persist key decisions to the memory tool / progress file; instruct what compaction should preserve; ensure `compaction` blocks are kept (append `response.content`).

**S6.** Your loop appends only `response.content[0].text` to messages and later gets 400 errors about `tool_result`.
→ Must append the full assistant content (including `tool_use` blocks); results go in the next user message with matching `tool_use_id`.

**S7.** Parallel tool results are sent as three separate user messages; Claude stops making parallel calls.
→ Return all `tool_result`s in a single user message.

**S8.** Same 30K system prompt + tool defs on every request; cache hit rate is 0.
→ Look for silent invalidators (timestamp in system prompt, nondeterministic JSON ordering, changing tools); put volatile content after the last cache breakpoint; verify `cache_read_input_tokens`.

**S9.** Generate 3 independent reviews of a PR for security, style, performance, then merge them.
→ Parallelization (sectioning), aggregator step in code or an LLM.

**S10.** Translation quality must be near-perfect; clear rubric exists.
→ Evaluator-optimizer with capped rounds.

**S11.** A multi-agent system costs 15× the single-agent baseline with no quality gain.
→ Collapse to a single agent; use subagents only for parallelizable/isolatable work; measure cost per successful task.

**S12.** Agent must delete production records.
→ Human approval gate (in `run()` or between iterations), least-privilege tools, dry-run mode, audit logging.

**S13.** Should we adopt framework X?
→ Start with raw API/Tool Runner; adopt only if it adds clear value; ensure you can see prompts and control the loop.

**S14.** Response has `stop_reason: "max_tokens"` and the last block is a partial `tool_use`.
→ Don't execute; increase `max_tokens` (stream for large values) and retry the turn.

**S15.** The session must remember user preferences next week.
→ Memory tool (or your own store) — context window/compaction don't persist across sessions.

## Practice MCQs
1. Which pattern fits "subtasks unknown until runtime"? **Orchestrator-workers.**
2. Which clears stale tool results without summarizing? **Context editing.**
3. Who executes a client tool? **Your application code.**
4. Cheapest way to run 100k non-urgent classifications? **Batch API (+ small model, caching).**
5. Memory tool storage is held by…? **Your application (client-side).**
6. Which is NOT a valid stop guard? **Relying on `max_tokens` as a loop budget.**
7. Best first step before building an agent? **Check if a single call/workflow suffices; verify complexity, value, viability, cost of error.**
8. Subagent doesn't know earlier conversation. Why? **Fresh context; pass everything needed in the task prompt.**

## Study plan
1. Read topics 01–03 → run `hands-on/02` and `03`.
2. Read 04–05 → run `hands-on/04` and `05`.
3. Read 06–08 → run `hands-on/06` and `08`.
4. Re-answer scenarios without looking; explain *why* wrong options fail.
5. Cross-check against the official exam guide PDF in `docs/` (not parsed here — verify weighting and terminology).
