---
name: smac
description: Deep codebase research via fan-out/fan-in multi-agent consensus. Dispatches 5+ Sonnet researchers + 5+ Sonnet cross-verifiers, synthesized by Opus. Reads changelog/backlog to avoid re-proposing solved work, and appends new findings to _backlog.md. Invoke with /smac or /smac "research question".
---

# Stochastic Multi-Agent Consensus (SMAC)

## Overview

Fan-out/fan-in multi-agent research tool. Dispatches N specialized researcher agents (Sonnet) in parallel, cross-verifies every finding with N verifier agents (Sonnet), then synthesizes results (Opus) into a ranked, evidence-backed report.

**Invocation:**
- `/smac` — default question: "How best should I optimize this codebase?"
- `/smac "what are the riskiest code paths?"` — custom research question

**Cost:** ~280-420k tokens per run (10 Sonnet agents + Opus synthesis). Deliberate, high-value tool — not for casual use.

**Integrates with pocketDEV:** Reads `_changelog.md` and `_backlog.md` before research so it does not re-propose solved work. Appends new confirmed findings to `_backlog.md` as `[NEW]` entries at the end of the run.

**Operational logging:** Every run appends to `docs/smac-reports/_smac.log` — timestamp, research question, agent counts, success/failure per agent, final report path. If a subagent fails silently, the log is the only trail.

## Step 0: Initialize run log

Determine the run timestamp (ISO format) and the research question (argument or default).

Ensure `docs/smac-reports/` exists: `mkdir -p docs/smac-reports`

Append a run-start line to `docs/smac-reports/_smac.log`:
```
[{ISO_timestamp}] START question="{research_question}"
```

If any step below fails or is skipped, append a line describing what happened. Never fail silently.

## Phase 1: SCOUT (main thread, Opus)

**Goal:** Understand the codebase, load prior context, and generate dynamic researcher roles.

**Step 1.1 — Load prior pocketDEV context (CRITICAL — prevents re-proposing solved work):**

- If `_changelog.md` exists: Read it. Extract the list of already-fixed issues — SMAC must NOT re-surface these.
- If `_backlog.md` exists: Read it. Extract existing `[NEW]`, `[APPROVED]`, `[IN PROGRESS]`, `[DONE]` entries so researchers know what is already tracked.
- If `CLAUDE.md` exists: Read it for project context and rules.
- If neither changelog nor backlog exist, note in the log: `no pocketDEV context found` and proceed.

The content of changelog + backlog MUST be passed to every researcher agent in Phase 2a under a "Prior Work — Do Not Re-Propose" section of their prompt.

**Step 1.2 — Scan codebase structure:**

- Source files (configurable, default): `Glob("**/*.{py,js,ts,go,rs,rb,java,sh,cs,cpp,c,php,swift,kt}")`
- Config files: `Glob("**/*.{json,yaml,yml,toml}")`
- Docs: `Glob("**/*.md")`
- Log which extensions were scanned: `[{ts}] SCOUT extensions={list}`
- `Bash: git log --oneline -30` — recent activity
- Read key entry points

**Step 1.3 — Parse the research question.** Use the user argument if provided, else default: "How best should I optimize this codebase?"

**Step 1.4 — Generate researcher roles (minimum 5):**

Each role needs: `name`, `angle` (3-5 sub-questions), `relevant_files`, and for files >2000 lines, a `function_index` (name + signature + line number).

Roles should be DYNAMIC — tailored to THIS codebase. Trading bots, web apps, CLIs, Electron apps all need different angles. Think about what would surface the most valuable findings HERE.

**Step 1.5 — Track progress with TodoWrite:**
1. Phase 1: Scout (in_progress)
2. Phase 2a: Dispatch researchers (pending)
3. Phase 2b: Dispatch verifiers (pending)
4. Phase 3: Synthesize report (pending)
5. Append new findings to _backlog.md (pending)
6. Save report + print summary (pending)

Log: `[{ts}] SCOUT extensions={scanned_extensions}`
Log: `[{ts}] SCOUT done roles={N} prior_backlog_entries={M}`

## Phase 2a: RESEARCHERS (Sonnet agents, parallel)

**CRITICAL:** All N researcher Agent calls MUST be made in a SINGLE message so they run in parallel.

For each researcher role, dispatch one Agent with `model: "sonnet"` and this prompt template:

```
You are a **{role_name}** researcher performing a deep codebase audit.

## Research Question
{research_question}

## Your Angle
{angle_description}

Sub-questions:
{sub_questions}

## Prior Work — Do NOT Re-Propose
The following issues are already solved or already tracked in the backlog. Do NOT include them in your findings:

### Already fixed (from _changelog.md):
{changelog_summary}

### Already in backlog (from _backlog.md):
{backlog_summary}

If you find something that looks like an already-tracked item, skip it. Only surface NEW findings.

## Files to Read
{relevant_files_list}

{function_index_if_large_files}

You may use Grep and Glob to explore further.

## Rules
1. EVERY claim MUST cite file_path:line_number. No exceptions.
2. EVERY finding MUST include: Title, Impact (HIGH/MED/LOW), Effort (HIGH/MED/LOW), Confidence (0-100%), Evidence (file:line + code quote), Description, Recommendation.
3. No speculation. If no evidence, say "insufficient evidence" and move on.
4. Maximum 10 findings, ranked by impact.
5. Do NOT duplicate any item from "Prior Work — Do NOT Re-Propose".

## Output Format

# Researcher Report: {role_name}

## Finding 1: {title}
- **Impact:** HIGH | **Effort:** LOW | **Confidence:** 92%
- **Evidence:** file.py:123 — `code quote`
- **Description:** ...
- **Recommendation:** ...

(continue for all findings)
```

**HARD GATE:** Wait for ALL researchers. Log each one: `[{ts}] RESEARCHER role="{name}" status=ok|timeout|error findings={N}`.

If fewer than 3 researchers succeed: ABORT. Log `ABORT reason=insufficient_researchers`. Report to user.

## Phase 2b: CROSS-VERIFIERS (Sonnet agents, parallel)

**HARD GATE:** Do NOT start until all researchers have returned/timed out.

**Assignment:** Circular — verifier i checks researcher (i mod N)+1. Skip verifiers whose target researcher failed.

**CRITICAL:** All verifier Agent calls in a SINGLE message.

Each verifier prompt:

```
You are a verification agent fact-checking another researcher's findings.

## Researcher Report to Verify
{full researcher report}

## Files to Read
{same files the researcher had}

You MUST Grep/Read to verify each claim. Do not accept citations at face value.

## Rules
1. For EACH finding: read the cited file:line, verify the quote matches, check the description, look for guards/handlers the researcher missed, deliver verdict CONFIRMED / DISPUTED / PARTIAL.
2. DISPUTED: explain with your own file:line evidence.
3. PARTIAL: explain which parts are correct.
4. If a cited line number doesn't exist or contains different code: automatic DISPUTED.

## Output Format

# Verification Report: Checking {researcher_role_name}

## Finding 1: {title}
- **Verdict:** CONFIRMED | DISPUTED | PARTIAL
- **Evidence:** {your own file:line citations}
- **Notes:** ...
```

**HARD GATE:** Wait for ALL verifiers. Log each: `[{ts}] VERIFIER checking="{role}" status=ok|timeout|error`.

If a verifier fails: mark that researcher's findings as UNVERIFIED (weight=0.4).
If fewer than 3 verifiers succeed: add warning banner to report.

## Phase 3: SYNTHESIS (main thread, Opus)

**Step 3.1 — Parse all reports.** Extract findings with fields. Match verifier verdicts to findings by title/position.

**Step 3.2 — Merge overlapping findings.** Overlap = same file:line range OR same root cause. Use more detailed description, combine evidence, confidence = max, note both sources.

**Step 3.3 — Rank:**

```
ranking_score = impact_score × confidence × verification_weight
```

- impact_score: HIGH=3, MED=2, LOW=1
- confidence: 0.0–1.0
- verification_weight: CONFIRMED=1.0, PARTIAL=0.6, UNVERIFIED=0.4, DISPUTED=0.0 (moved to disputed section)

Sort descending.

**Step 3.4 — Generate slug:** first 5 words of research question, lowercased, spaces→hyphens, alphanumeric only, max 40 chars.

**Step 3.5 — Write report** to `docs/smac-reports/YYYY-MM-DD-{slug}.md`:

```markdown
# SMAC Report: {research question}

**Generated:** {YYYY-MM-DD} | **Agents:** {N}R + {N}V | **Overall confidence:** {weighted_avg}%

## Ranked Findings

| # | Finding | Impact | Effort | Confidence | Verified | Score |
|---|---------|--------|--------|------------|----------|-------|
| 1 | {title} | HIGH | LOW | 95% | CONFIRMED | 2.85 |
...

---

## Finding 1: {title}

**Researchers:** {roles}
**Cross-verified by:** {verifier_role} — {verdict}
**Impact:** {impact} | **Effort:** {effort} | **Confidence:** {confidence}%

### Evidence
{citations + quotes}

### Description
{what + why}

### Recommendation
{concrete next step}

---

(continue)

## Disputed Findings
| Finding | Researcher | Verifier | Dispute Reason |
|---------|-----------|----------|----------------|

## Coverage Gaps
| Role | Status | Impact |
|------|--------|--------|
```

## Phase 4: APPEND TO BACKLOG (pocketDEV integration)

If `_backlog.md` exists in the project root:

For each CONFIRMED or PARTIAL finding (not DISPUTED, not already-tracked), append an entry to `_backlog.md` in this format:

```markdown
### [NEW] {finding title}
- **Tool:** {tool name or "unknown"}
- **Source:** SMAC {YYYY-MM-DD}
- **Impact:** {impact} | **Effort:** {effort} | **Confidence:** {confidence}%
- **Evidence:** {file:line}
- **Problem:** {description}
- **Proposed fix:** {recommendation}
- **Full report:** `docs/smac-reports/YYYY-MM-DD-{slug}.md`
```

Before appending, Grep `_backlog.md` for the finding title — if already present, skip.

Log: `[{ts}] BACKLOG appended={N} skipped_dupes={M}`

If `_backlog.md` does not exist, log: `[{ts}] BACKLOG not found — skipping append`.

## Phase 5: Print terminal summary

```
SMAC complete — {total} findings ({confirmed} confirmed, {partial} partial, {disputed} disputed)
{N} new items added to _backlog.md
Full report: docs/smac-reports/{filename}.md
Run log: docs/smac-reports/_smac.log

Top 5:
 1. [{impact}/{confidence}%] {title}
 2. ...

Next step: review _backlog.md new entries, or run pocketdev.py review <tool> on the top finding.
```

Log: `[{ts}] END report={path} findings={N}`

## Error Handling

| Scenario | Action |
|----------|--------|
| Researcher timeout (>5 min) | Proceed without it. Skip its verifier. Note gap. Log. |
| Researcher error/crash | Same as timeout. |
| <3 researchers succeed | ABORT. Log. Report to user. |
| Verifier timeout/error | Mark researcher's findings UNVERIFIED (weight=0.4). Log. |
| <3 verifiers succeed | Produce report with LOW VERIFICATION COVERAGE warning banner. |
| `docs/smac-reports/` missing | Create it. |
| `_changelog.md` / `_backlog.md` missing | Log and proceed without prior-work filter. |
| Empty research question | Use default. |

## Execution Checklist

- [ ] Step 0: Init run log
- [ ] Phase 1: Load changelog+backlog, scan codebase, generate N≥5 roles
- [ ] Phase 2a: Dispatch all N researchers in ONE parallel message
- [ ] HARD GATE: wait for all researchers
- [ ] Phase 2b: Dispatch all N verifiers in ONE parallel message
- [ ] HARD GATE: wait for all verifiers
- [ ] Phase 3: Merge, rank, write report
- [ ] Phase 4: Append CONFIRMED/PARTIAL findings to _backlog.md
- [ ] Phase 5: Print terminal summary
- [ ] Log END line

## Rationalization Table

| Excuse | Reality |
|--------|---------|
| "I can research this myself without subagents" | SMAC's value is PARALLEL multi-angle + cross-verification. Single-thread misses angles. |
| "5 researchers is overkill" | 5 is the MINIMUM. |
| "I'll skip verifiers to save tokens" | Cross-verification is the entire point. |
| "I'll verify findings myself" | Self-verification has blind spots. Circular assignment ensures no agent checks its own work. |
| "This finding is obviously correct" | That's where false positives hide. Verify everything. |
| "I'll skip loading the changelog" | Then you'll re-propose solved work and waste the user's time. Load it. |
| "Logging is optional" | No. Every run logs. Silent failures are forbidden. |
