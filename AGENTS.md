## General
- Chat in English, briefly and to the point (essence in 2-3 lines). Code, identifiers, logs, commits, committed docs — English, ASCII only.
- Keep context lean: filter command output (`tail`, `grep`) or redirect to a temp file and read selectively; read files >100 lines in ranges; never re-read after your own edits. Cite `path:line` instead of pasting code or log blocks.
- One-off scripts go to a temp folder outside commits. Never edit vendored code or open upstream issues/PRs.
- Anti-loop: if a command runs 3+ times with no new info — stop, state what is unclear, ask. Batch >3 remote commands (ssh, docker exec) into one script.

## Subagents
- Delegate only isolated tasks with clear input/output: exploration (>3 searches) or review — explore; focused edit — coder. Specify file list, max steps, expected output; resume an existing subagent instead of spawning a new one; don't poll background agents.
- Don't delegate: debugging with >2 iterations (subagent lacks failure history), interdependent files, long-running development.

## Code
- Minimal diff, no unrequested refactors. Plan files and changes first, then code.
- Style: early return, nesting <=3, functions <=50 lines, no magic constants or single-letter variables.
- Tests: failing test first where test infra exists. Self-check the affected parts; run the full suite once before the final report.

## Sessions & Quota
- One session = one task. Keep the session for follow-ups on the same task: cached reads cost almost no Kimi quota, while cold prefills and output tokens (incl. thinking) are expensive.
- Start `/new` only for a new task (never mid-debugging): save state to a file/commit and give a 2-sentence handoff (goal + state + link). Reserve `/compact` for a nearly full context window.
- Keep one model and one thinking effort per session — switching either mid-session drops the cache and re-prefills everything. Stay on `low` effort; use `high`/`max` or HighSpeed only in a dedicated session when justified.
- Long runs (>~5 min): start detached with an external `timeout`, never watch live (if asked — poll <=1/60 s, <=5 polls, one-line status) and stop on overrun. Defer or shrink long reruns; run only on explicit opt-in after stating no cheaper equivalent exists.
