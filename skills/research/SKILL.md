---
name: research
description: Investigate a codebase or technical question with search delegated to subagents. Use when you need to figure out how something works or gather facts before making a decision.
---

# Research

## Procedure
1. Formulate the question in one line. If it splits into 2+ independent questions — that's 2+ parallel subagents, not one big one.
2. Delegate code search to an explore subagent: the specific question, known leads (files, symbols), ~10-step limit, "return only conclusions with path:line".
3. External sources (docs, issues, changelogs) — use WebSearch/FetchURL yourself in the main session; only conclusions go into context.
4. Result: a short structured answer (conclusions + links to code/sources). No raw code or long quotes in the reply.

## Stop criteria
- Question answered — stop, don't dig deeper "just in case".
- 2 search rounds with nothing new — report what's known and what's missing, ask the user.
- Don't re-verify a fact already confirmed in this session.

## For large investigations
Write intermediate findings to a file in the project's temp folder (outside commits); keep only the summary in the session. This survives `/new` and compaction.
