---
name: review
description: Code review of a branch or file set via a read-only subagent. Use when the user asks for a code review, branch check, or change inspection.
---

# Code review

## Procedure
1. Define the scope: `git diff main...HEAD --stat` (or a file list from the user). If the diff is >15 files — review in parts, ask for priorities.
2. Delegate to an explore subagent (read-only). The prompt must include:
   - the exact file list or diff range;
   - the checklist below;
   - a limit of ~10 steps; the report format below.
3. Verify the findings yourself against the code (briefly, only the questionable ones), then present them to the user. Don't relay the subagent's report verbatim — only confirmed findings.

## Checklist (pass to the subagent)
- Correctness: logic, edge cases, error handling.
- Resources: leaks (memory, descriptors, connections), missing cleanup.
- Concurrency: races, locking, shared state.
- Style: compliance with AGENTS.md (early return, nesting ≤3, no magic constants).
- Security: injections, unvalidated input, secrets in code.

## Report format
Findings only, one line each: `path:line — severity (blocker|major|minor) — essence`. No code retelling. No findings — say so in one line.
