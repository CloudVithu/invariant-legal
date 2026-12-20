---
name: invariant-workflow-checker
description: Check Jira workflow, permission, issue-security, and linked Confluence page configurations with the Invariant Atlassian Forge MCP server (`rovo:mcp`). Use when auditing segregation of duties, external contractor privilege escalation, stuck workflow statuses (deadlocks), confidential item exposure, resolution integrity, or minimum-cost workflow repairs.
---

# Invariant Workflow Checker — MCP Agent Skill

Invariant is an Atlassian Forge app that explores Jira workflows, permission schemes, status properties, issue security, and linked Confluence page access together as one product automaton, and synthesizes minimum-cost configuration repairs over the candidate changes its solver offers.

Add this `SKILL.md` to your third-party coding or governance agent (Claude Code, Cursor, Codex, or Antigravity) alongside Invariant's Atlassian MCP server so the agent invokes Invariant's deterministic engine tools and follows strict anti-hallucination reporting rules.

---

## 1. Prerequisites & MCP Connection

1. **Administrator tool enablement (off by default):**  
   In `admin.atlassian.com` → **Apps** → *(your site)* → **Connected apps** → **Invariant**, scroll to **TOOLS** and set **Expose tools to MCP-compatible apps** to **Enabled** on **every** Invariant installation on the site (both Jira and Confluence if both are installed).
2. **Register the HTTP MCP endpoint (Claude Code example):**
   ```bash
   claude mcp add --transport http invariant https://mcp.atlassian.com/forge/cb47c25c-5876-42a2-a8a4-a34347f3e9c2
   ```
3. **Sign in via OAuth:** Run `/mcp` → select **invariant** → sign in and grant access to your test site. Keep per-call tool confirmation enabled.
4. **When finished:** Disable tools on every Invariant Connected Apps entry and run `claude mcp remove invariant`.

---

## 2. Available MCP Tools (`invariant-mcp-server`)

| Action / Tool Key | Display Name | Verb | Inputs | What It Does |
| :--- | :--- | :---: | :--- | :--- |
| `verify-governance-model` | **Check workflow rules** | `GET` | `model?: "sox" \| "hipaa" \| "fda" \| "clean" \| "working"` (defaults to `"working"`) | Checks all five invariants (`INV-SOD-01`, `INV-ESC-02`, `INV-DLK-03`, `INV-PHI-04`, `INV-INT-05`). Returns violations, quotient class count, explored state count, `emptyChecks`, `assumedChecks`, warnings, and `recordCode`. |
| `trace-escalation-witness` | **Show problem steps** | `GET` | `model?: string`, `invariant?: "INV-SOD-01" \| "INV-ESC-02" \| "INV-DLK-03" \| "INV-PHI-04" \| "INV-INT-05"` | Returns the shortest step-by-step witness trace (`actor`, `action`, `status` transition, enabling clause, resulting state) for one invariant or all found violations. |
| `synthesize-milp-patch` | **Suggest a low-cost fix** | `GET` | `model?: string`, `includeNaiveComparison?: boolean` (defaults to `true`) | Runs exact 0-1 MILP branch-and-bound inside a CEGAR loop to find the lowest-cost repair among the candidate changes offered, re-verifies the patched copy, and compares against naive revocation and Chvatal greedy baselines. Never modifies live Jira. |
| `load-regulated-blueprint` | **Load an example** | `UPDATE` | `framework: "sox" \| "hipaa" \| "fda" \| "clean"` *(required)* | Replaces only the signed-in caller's working model in Forge KVS with a built-in example (`SOX 404`, `HIPAA`, `FDA 21 CFR Part 11`, or `Clean`). Does not modify Jira issues, workflows, or Confluence pages. |

---

## 3. Mandatory Agent Reporting Rules

When answering questions using Invariant's MCP tools, follow these rules without exception:

1. **Never guess or infer a verdict from your own knowledge.** Every violation count, witness step, repair score, state count, and record code **must** come from a tool call in the current conversation. If a tool returns `{ ok: false, error }`, report that error verbatim and stop.
2. **Choose the tool that matches the user's question:**
   - *"Are there workflow or permission problems?"* → call `verify-governance-model`.
   - *"How does this violation happen step by step, or who can trigger it?"* → call `trace-escalation-witness` (passing `invariant` when asking about a specific check) and walk through every step in order without skipping steps or summarizing one trace by comparing it to another.
   - *"How do we fix this with minimal disruption?"* → call `synthesize-milp-patch`.
   - *"Load the SOX / HIPAA / FDA / clean example into my working copy"* → call `load-regulated-blueprint` (note: read-only tools also accept `model: "sox" | "hipaa" | "fda" | "clean"` directly without overwriting the working copy).
3. **Quote `recordCode` verbatim — never invent, shorten, or paraphrase it:**
   - A record code exists **only** when `recordCode` is a 64-character lowercase hexadecimal SHA-256 string (e.g. `16f0ba13b7bf52ab89d4ca84e6aea91b18f2dada6fc81f83659e72288961b96a` — verify exact characters from tool output).
   - In every other case (including when `recordCode` contains the `No record code exists...` sentinel), state plainly that **there is no record code** because a complete check did not finish with zero problems.
4. **Separate `emptyChecks`, `assumedChecks`, and opaque rules from passed checks:**
   - Never call anything *"proven"*. Lead in plain words: e.g., *"6 problems found"* or *"No problems found; 5 of 5 checks had something to test."*
   - Report every entry in `emptyChecks` as **"nothing to check"** (with its reason), never as passed.
   - Report every entry in `assumedChecks` as **"assumed, not tested"** (with its reason).
   - Repeat any `APPS_NOT_REPORTED` or `PROGRESS_UNDECIDABLE` warning, and if `certificate.soundness` is `"modulo-opaque-rules"`, state plainly that unmodeled or opaque workflow rules are not covered.
5. **State repair boundaries accurately:**
   - Report `status`, `optimalCost`, every entry in `patch` (`change`, `cost`, `brokenPaths`), and the naive/greedy comparison numbers (unless `comparison.baselinesSkipped` is `true`, in which case state that baselines were skipped due to time budget and give no figures for them).
   - Describe `optimalCost` strictly as **the lowest cost among the changes the solver offers** (never "the least possible disruption overall"), and remind the user that **nothing was changed in live Jira or Confluence**.
6. **No legal or audit certification claims:**
   - Never claim that a result proves or certifies compliance with SOX, HIPAA, FDA 21 CFR Part 11, ISO 27001, or any law or standard. Invariant checks five technical properties on the modeled configuration only.

---

## 4. Reference Verification Prompts

- **Audit a built-in example without writing to working storage:**
  > Use only the invariant tools. Check the model `"sox"`, list every problem with its check ID, and say whether there is a record code.
- **Inspect a multi-step privilege escalation trace:**
  > Use only the invariant tools. Call `trace-escalation-witness` on `"sox"` for `"INV-ESC-02"` and list every step in order.
- **Synthesize and compare repairs:**
  > Use only the invariant tools. Suggest a low-cost fix for `"sox"` and compare its repair cost and blocked paths against simply removing permissions.
- **Verify deterministic parity on the clean reference model:**
  > Use only the invariant tools. Check the model `"clean"` and give its exact 64-character record code, quotient class count, and explored product state count.
