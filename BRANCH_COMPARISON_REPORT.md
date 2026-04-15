# Branch Comparison Report: `drb1` vs `drb2`

**Generated:** 2026-04-15  
**Author:** Linus (AI engineer)

---

## 1. Executive Summary

`drb1` and `drb2` are two parallel, independently-initialized branches of the AIQ deep research agent. They share no common commit ancestry — `drb1` has 7 commits, `drb2` has 2. The diff is ~3,500 lines across 25 files.

The core difference: **drb1 uses a three-tier NAT-registered architecture** (orchestrator → planner_agent → researcher_agent as separate registered tools), while **drb2 uses an inline `deepagents` library** (`SubAgentMiddleware` + `FilesystemMiddleware`) with subagents defined as config dicts inside the orchestrator.

**Key finding on logging/LLM calls:** drb1 has significantly richer middleware for capturing and controlling LLM behavior that is **missing from drb2**. Several middleware classes that enforce tool budgets, retry on empty responses, validate reports, and rewrite terminal responses exist only in drb1. These are critical for both observability (logging LLM call patterns) and correctness (preventing premature termination). See §4 for details.

---

## 2. Architecture Differences

### 2.1 Subagent Architecture

| Aspect | drb1 | drb2 |
|--------|------|------|
| **Subagent registration** | Separate `@register_function` NAT plugins (`planner_agent/register.py`, `researcher_agent/register.py`) | Inline dicts passed to `SubAgentMiddleware` |
| **Subagent invocation** | Orchestrator calls `planner_agent(query=...)` and `researcher_agent(query=...)` as regular tools | Orchestrator calls `task(description=..., subagent_type=...)` via `SubAgentMiddleware` |
| **Planner** | Two-phase: scout (quick search) → architect (detailed plan) with dedicated coordinator prompt | Single prompt (`planner.j2`) — simpler, no phased planning |
| **Researcher** | Multi-specialist: 6 role variants (evidence_gatherer, mechanism_explorer, comparator, critic, horizon_scanner, generalist) with coordinator dispatch | Single researcher prompt (`researcher.j2`) — no specialist dispatch |
| **Middleware dependency** | `langchain.agents.middleware` only | `deepagents` library (`SubAgentMiddleware`, `FilesystemMiddleware`, `StateBackend`) |

### 2.2 File Structure

**Only in drb1:**
- `src/aiq_agent/agents/deep_researcher/planner_agent/` (entire directory — agent.py, register.py, 3 prompts)
- `src/aiq_agent/agents/deep_researcher/researcher_agent/` (entire directory — agent.py, register.py, 7 prompts)
- `src/aiq_agent/agents/ensemble_researcher/` (entire directory — 365-line register.py)

**Only in drb2:**
- `src/aiq_agent/agents/deep_researcher/prompts/planner.j2`
- `src/aiq_agent/agents/deep_researcher/prompts/researcher.j2`

### 2.3 Plugin Registration

| drb1 `pyproject.toml` | drb2 `pyproject.toml` |
|---|---|
| `aiq_deep_researcher` | `aiq_deep_researcher` |
| `aiq_ensemble_researcher` | *(removed)* |
| `aiq_planner_agent` | *(removed)* |
| `aiq_researcher_agent` | *(removed)* |

drb2 also removes `ensemble-web-search` and `you-com-web-search` from dev dependencies.

---

## 3. Config / Registration Differences

### `register.py` (Config Schema)

| Field | drb1 | drb2 |
|-------|------|------|
| `orchestrator_llm` | ✅ | ✅ |
| `researcher_llm` | ❌ (separate NAT config) | ✅ (inline config) |
| `planner_llm` | ❌ (separate NAT config) | ✅ (inline config) |
| `rewriter_llm` | ✅ (optional) | ❌ |
| `timeout` | ✅ (default 600s) | ❌ |
| `tools` | planner_agent + researcher_agent refs | search tools directly |

**Impact:** In drb1, each subagent is independently configurable in YAML (separate LLM, separate tools). In drb2, everything is configured through the single `deep_research_agent` config block.

---

## 4. Middleware Differences — Logging & LLM Call Capture

This is the most critical area. **drb1 has 4 middleware classes that drb2 completely lacks:**

### 4.1 `ToolCallBudgetMiddleware` — **MISSING in drb2**

- **Purpose:** Enforces a hard cap on total tool calls per agent run (default 32 for orchestrator)
- **Logging:** Logs when synthesis turn is forced (`"Tool call budget: synthesis turn"`) and when model ignores the nudge (`"Tool call budget: model ignored nudge"`)
- **Behavior:** Counts `ToolMessage` entries in history; when exhausted, prepends a system nudge; if model still tries tool calls, retries with `tools=[]` to force text-only output
- **Impact on drb2:** Without this, subagents can make unlimited tool calls, leading to runaway costs and uncapped LLM calls that won't be captured as "budget exceeded" events

### 4.2 `EmptyResponseRetryMiddleware` — **MISSING in drb2**

- **Purpose:** Retries when the model returns an empty AIMessage with no tool calls (prevents premature agent termination)
- **Logging:** Logs `"Model returned empty response (%d chars, no tool calls, retry %d/%d)"` and reasoning-only detection
- **Special handling:** Detects reasoning-only responses (thinking tokens with no visible content) and preserves reasoning in retry
- **Impact on drb2:** Empty responses will silently terminate the agent loop. The outer retry in drb2's `agent.py` catches this partially (via `_is_report_complete`), but only at the whole-workflow level — individual subagent empty responses within a run go undetected

### 4.3 `ReportValidationMiddleware` — **MISSING in drb2**

- **Purpose:** Validates terminal responses meet minimum report quality (≥5000 chars, ≥2 sections)
- **Logging:** Logs `"Report incomplete (retry %d/%d): %s"` with specific reason
- **Impact on drb2:** drb2 has a similar but weaker check in `_is_report_complete()` in `agent.py` (2000 char threshold vs 5000, checks for "giving up" patterns). However, this runs at the outer loop level, not as middleware — it restarts the entire agent invocation rather than retrying just the model call, which is much more expensive

### 4.4 `RewriterMiddleware` — **MISSING in drb2**

- **Purpose:** Post-report refinement using a separate LLM that cross-checks the report against raw evidence (researcher briefs)
- **Logging:** Logs `"RewriterMiddleware: refined %d → %d chars (%+d%%)"` — useful for tracking how much content was improved
- **Impact on drb2:** No report refinement step exists. The orchestrator's final output is the final report, period

### 4.5 `ToolNameSanitizationMiddleware` — Present in both, but REDUCED in drb2

| Feature | drb1 | drb2 |
|---------|------|------|
| Basic tool name sanitization | ✅ | ✅ |
| Ensemble search aliases | ✅ (`ensemble_search`, `ensemble_web_search`, etc.) | ❌ |
| `subagent_type` injection for `task()` calls | ✅ (default subagent_type, fuzzy matching) | ❌ |
| `awrap_tool_call` blocking bare `task()` dispatches | ✅ | ❌ |
| Constructor params (`task_subagent_default`, `valid_subagent_types`) | ✅ | ❌ |

**Key concern:** In drb1, the middleware fuzzy-matches and validates `subagent_type` in `task()` calls, injecting defaults when missing. In drb2, the `SubAgentMiddleware` from `deepagents` handles subagent dispatch, so this is presumably handled there — but it means **any logging of subagent type corrections that drb1 would capture is lost in drb2**.

### 4.6 Other drb1-only Middleware

- `ToolCallLimitMiddleware(tool_name="researcher_agent", run_limit=8, exit_behavior="continue")` — caps researcher calls at 8 per workflow
- Timeout handling with `asyncio.wait_for` and dedicated timeout message — drb2 removed this entirely

### 4.7 Summary: What drb2 Misses for Logging/LLM Call Capture

| Logging Event | drb1 | drb2 |
|---------------|------|------|
| Tool call budget exhaustion | ✅ Logged | ❌ Not tracked |
| Empty response retries | ✅ Logged with char count | ❌ Silent termination |
| Report validation retries | ✅ Logged with reason | ⚠️ Outer loop only (coarser) |
| Report rewriting stats | ✅ Logged (char delta) | ❌ No rewriting |
| Subagent type corrections | ✅ Logged (fuzzy match) | ❌ Handled by deepagents |
| Per-tool-name call limits | ✅ researcher_agent capped at 8 | ❌ No per-tool limits |
| Timeout events | ✅ Logged + graceful fallback | ❌ No timeout |

---

## 5. Prompt Differences

### Orchestrator Prompt

- **drb1:** 184+ lines, references `planner_agent()` and `researcher_agent()` as tool calls, includes detailed analytical capabilities section, structured constraint review, report organization guidance, and an explicit "Verification & Gap-Aware Dispatch" protocol
- **drb2:** ~90 lines, references `task()` with `subagent_type`, simpler workflow (8 steps), has critical rules section about never asking user for permission, synthesis guidelines

### Planner

- **drb1:** Three-phase (coordinator → scout → architect), 3 separate prompts, 296 total lines
- **drb2:** Single `planner.j2` prompt, 122 lines

### Researcher

- **drb1:** 7 specialist prompts (coordinator + 6 roles), ~800+ total lines
- **drb2:** Single `researcher.j2` prompt, 96 lines

---

## 6. State Model

Minimal difference — only the `files` field docstring:
- drb1: `"Virtual filesystem state (kept for framework compatibility)."`
- drb2: `"Virtual filesystem managed by FilesystemMiddleware."`

This reflects drb2's actual use of `FilesystemMiddleware` from deepagents.

---

## 7. Conclusions & Recommendations

1. **drb2 is architecturally simpler** — fewer files, no separate NAT plugins for subagents, inline config. This is easier to maintain but loses the modularity of drb1's approach.

2. **drb1 has significantly better middleware for production robustness** — tool budgets, empty response handling, report validation, and rewriting are all missing in drb2. These should be considered for backport.

3. **For logging/LLM call capture:** If you need to track tool call budgets, empty response retries, and report validation events, **drb1 is the correct branch**. drb2 will not capture these events because the middleware doesn't exist.

4. **The `deepagents` dependency in drb2 is a trade-off** — it provides `SubAgentMiddleware` and `FilesystemMiddleware` out of the box, but hides subagent dispatch internals. Any logging that drb1's custom middleware captured for subagent routing is now inside the library.

5. **PR 172 (tokenomics) should integrate cleanly into either branch** — it's a self-contained module with no cross-dependencies.
