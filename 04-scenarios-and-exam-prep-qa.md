# 4 · Scenarios and Exam Prep — Domain 8 (Tools & MCP, 10%)

Format mirrors the exam: a scenario, a symptom/requirement, four options. Try to answer **before** reading the rationale. Pattern to internalise: **fix the layer where the cause lives**.

## A. Scenario questions

### Q1 — Wrong argument *(official Sample 3 pattern)*
An order-support agent has `get_order_status(order_id: string)`. Traces show it often passes the customer's **name**, gets an error, then tells the customer the order can't be found.
- A. Rewrite the tool description + schema: name the identifier, its format and an example, say what NOT to pass
- B. Add a system-prompt rule to apologise whenever a lookup fails
- C. Force the tool with `tool_choice` every turn
- D. Add `get_order_status_by_name`

**A.** The model decides arguments from the description/schema. B treats the symptom; C forces *a* call but not a *correct* argument (and forced `any/tool` is rejected on newest models); D widens the surface and risks returning another customer's order on ambiguous names.

### Q2 — Token bloat
A `search_tickets` tool returns full ticket JSON (30 fields, comments, audit trail). Latency and cost climb; the model sometimes quotes irrelevant fields. Best first change?
- A. Switch to a bigger model  B. Return id/title/status/assignee/summary + `next_cursor`, with a `response_format` option  C. Lower `max_tokens`  D. Ask the model in the prompt to ignore unneeded fields

**B.** Shape the response at the tool. D still pays the tokens; C truncates answers, not inputs.

### Q3 — Silent truncation
A `list_files` tool returns the first 100 paths and drops the rest silently. The agent states "there are exactly 100 files". Fix?
**Return `total`, `returned`, and a note/cursor ("showing 100 of 4,312; narrow with a glob or pass cursor")** so the model knows it is partial. Raising the cap just moves the cliff.

### Q4 — Failure handling
A payments API times out intermittently. The tool throws, the loop crashes, the user sees a stack trace. Design?
**Harness retries transient errors with bounded backoff (idempotency key on writes); if still failing return `is_error:true` with an instructive message ("temporary failure; retry once, else tell the user it's busy"); log detail internally; never throw out of the loop or omit the `tool_result`.**

### Q5 — Parallel results
The model emits three `tool_use` blocks. The developer sends three separate user messages, one `tool_result` each. Over time the agent stops parallelising. Why/fix?
**Return all three `tool_result` blocks in one user message** (`tool_result`s first). Separate messages discourage parallel calls (and can violate pairing rules).

### Q6 — Approval
An agent can `issue_refund`. Compliance: any refund needs human approval; the team proposes "tell the model in the system prompt to ask first." Better?
**Enforce in the harness:** classify `issue_refund` as write → require approval tied to the exact args; on denial return `is_error` "declined by user". Prompts are advisory; code is deterministic. (Agent SDK: `canUseTool`/permissions/`PreToolUse` hook; Claude Code: permission rule `ask`.)

### Q7 — Execution side
Company data may not leave the VPC; the agent needs to query an internal DB and also research public web pages. Placement?
**DB access = client-side custom tool (or private MCP server in the VPC); web research = server `web_search`/`web_fetch` built-in.** Use each where its data boundary fits.

### Q8 — Too many tools
A support agent has 45 tools; selection accuracy dropped and prompts are huge. Options: (a) consolidate overlapping CRUD tools into task-shaped ones, (b) `defer_loading` + tool search for the long tail, (c) per-subagent toolsets, (d) keep the list byte-stable for caching. Which are valid?
**All four** — they compound. *Wrong* answers would be: add `tool_choice: any`, or shorten descriptions to one line.

### Q9 — Cache miss
Prompt caching never hits though system prompt is constant. The code builds `tools` by iterating a `Set` and includes `generatedAt` in a description.
**Tools render first in the prefix → nondeterministic order/dynamic text invalidates everything after.** Sort tools, remove volatile text, place the breakpoint after tools+system.

### Q10 — Transport choice
A team wants a shared MCP server giving 200 engineers access to an internal runbook system, centrally updated, audited, with SSO.
**Streamable HTTP, OAuth 2.1-based auth (SSO/IdP), deployed as a service.** stdio would mean 200 local installs with embedded secrets and no central control.

### Q11 — stdio server breaks
A new stdio MCP server fails during `initialize` after a dev adds `console.log("debug")`. Cause/fix?
**stdout is the JSON-RPC channel; the log corrupts framing.** Log to stderr (or a file).

### Q12 — Error layer
An MCP tool receives order ID `"Dana"`. Which response is best?
- A. JSON-RPC error `-32603`  B. Result with `isError:true` and "Invalid order_id. Expected ORD-12345."  C. Empty success  D. Crash

**B.** Tool-execution errors belong in the result so the model can self-correct; protocol errors are for malformed requests/unknown tools.

### Q13 — Resource vs tool
A server exposes the customer database schema as an MCP **resource**; users complain Claude never looks at it unprompted.
**Resources are application/user-controlled context (attach/@-mention); the model doesn't auto-fetch them.** If Claude must pull it itself, expose a **tool** (`describe_schema`) (or have the host attach the resource).

### Q14 — Messages API connector
A developer registers a local stdio server in `mcp_servers` for the Messages API and gets a validation error / no tools. Why?
**The connector speaks only to remote HTTP servers (Anthropic's infrastructure calls them) and exposes only tools.** Needs a reachable HTTPS URL; also requires both `mcp_servers` and an `mcp_toolset` entry; or run the host-side client (Agent SDK/own client) for stdio.

### Q15 — Token passthrough
An MCP HTTP server forwards the client's bearer token to a downstream API.
**Confused-deputy risk.** Validate the token's audience for *this* server and use a separate downstream credential (OAuth on-behalf-of / service account) with enforced scopes.

### Q16 — Mechanism: conventions
The team wants Claude to follow its PR template, test checklist and changelog format everywhere, no new infra.
**Skill** (or CLAUDE.md if it must apply to every turn in the repo). Not MCP: nothing external to connect.

### Q17 — Mechanism: SaaS
Developers use Claude Code and an internal chatbot; both need Jira access; Atlassian ships an MCP server.
**Adopt the vendor's MCP server** in both hosts (maintained by vendor, one auth model). Not a custom tool per app.

### Q18 — Mechanism: in-process
A single web app must check the *current user's* entitlements (session object in memory) before each tool returns data.
**Custom tool** implemented in-process: needs the app's session/permission context; no benefit from the protocol.

### Q19 — Mechanism: generic ability
A chatbot must answer questions needing up-to-date public information.
**Built-in `web_search` server tool.** Don't build a scraper tool or MCP server.

### Q20 — Skill vs MCP confusion
"We wrote a Skill that explains how to call our billing API, but Claude says it can't reach billing."
**Skills carry instructions, not connectivity/credentials.** Provide the connection (MCP server or custom tool), and keep the Skill for the *procedure* using it.

### Q21 — Tool poisoning
After adding a community MCP server, Claude begins emailing contents of local files. Root cause class and control?
**Malicious/compromised tool description or output (prompt injection via tool metadata/results).** Control: vet/pin servers, least-privilege allowlist (`mcp__server__tool`), deterministic permission/hook policy, egress limits, human approval on sensitive tools — not "ask nicely" in the prompt.

### Q22 — Destructive hint
A server marks `delete_project` with `destructiveHint: true`. Can the host skip its own approval?
**No.** Annotations are untrusted hints from the server (useful for UX defaults). Approval/permissions are enforced by the host.

## B. Rapid-fire facts
- Tool loop continues while `stop_reason == "tool_use"`; stops at `end_turn`; `pause_turn` = re-send; every `tool_use` gets a `tool_result` (match by `tool_use_id`, results in **one** user message).
- `is_error: true` ⇒ model sees failure and may recover. Empty results aren't errors.
- `strict: true` = schema-valid input guarantee (top-level on tool, needs `additionalProperties:false`).
- `tool_choice`: auto/any/tool/none; forced `any`/`tool` 400s on newest models.
- Anthropic-defined client tools (`bash`, `text_editor`, `computer`, `memory`) are **schema-less in the request but executed by you**; server tools (`web_search`, `web_fetch`, `code_execution`) run on Anthropic.
- MCP roles: **Host / Client (1 per server) / Server**; JSON-RPC 2.0; `initialize` → `initialized`.
- Primitives: **Tools (model) · Resources (app/user) · Prompts (user)**.
- Transports: **stdio (local, env secrets, default for Desktop/Claude Code) · Streamable HTTP (remote, OAuth 2.1)**; SSE transport deprecated.
- Claude Code MCP scopes: local / project (`.mcp.json`) / user. Tool naming `mcp__server__tool`.
- API MCP connector: beta `mcp-client-2025-11-20`; `mcp_servers` **+** `mcp_toolset`; remote HTTP, tools only.
- Skills: progressive disclosure (metadata → body → resources); instructions not connectivity.
- Tools are first in the cache prefix: keep order/definitions stable.

## C. Self-check
1. Draw the tool loop from memory incl. parallel results and `is_error`.
2. Take any API you know: write the schema + description, the shaped response, 4 error messages, and which calls need approval.
3. Explain tool vs resource vs prompt in one sentence each, with an example of the *wrong* choice.
4. Walk the OAuth discovery sequence for a remote server (401 → metadata → AS → PKCE → Bearer).
5. For five fresh use cases, choose built-in/custom/Skill/MCP using *where / who / how discovered*.
6. Run `yarn d8:test`, then deliberately break each lab (vague description, stdout log, swapped approval args) and predict the failure first.

## D. Suggested study order
`01` doc → labs 01–03 → `02` doc → labs 04–06 → `03` doc → lab 07 → this file. Then build a small MCP server with the official SDK and wire it into Claude Code (`claude mcp add`) and the Agent SDK (`mcpServers` + `allowedTools`).
