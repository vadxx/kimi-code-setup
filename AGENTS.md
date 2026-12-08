## General
- Chat in English, briefly and to the point. Code, identifiers, logs, commits, committed docs — English, ASCII only.
- Don't restate the task; reply with the essence of changes in 2-3 lines. Never re-read files after your own successful edits.
- Keep raw output out of context: filter (`tail`, `grep`), redirect large output to a file and read selectively. Read files >100 lines in relevant ranges.
- One-off scripts and drafts go to a temp folder outside commits.
- Anti-loop: if a command runs 3+ times with no new information — stop, state which fact is unclear, and ask.
- More than 3 remote commands in a row (ssh, docker exec) — bundle them into one script, don't fire them one by one.

## Subagents
- Delegate only isolated tasks with clear input/output: code exploration (>3 searches) — explore, review — explore (read-only), focused edit — coder.
- Don't delegate: debugging with >2 iterations (subagent can't see the failure history), tasks with interdependent files, long-running development.
- In the prompt, fix: file list, max steps, what to return. If a subagent already has context — resume it, don't spawn a new one. Don't poll background agents — wait for notifications.

## Code
- Minimal diff: don't refactor neighboring code unless asked. Plan first (which files, what gets added) — then code.
- Style: early return, nesting ≤3 levels, functions ≤50 lines, no magic constants, no single-letter variables.
- Tests: when the project has test infrastructure — failing test first, then implementation.
- Self-check: build and run tests for the affected parts; full test run only before the final report.
- Don't edit vendored code; never open issues/PRs in upstream repos.

## Session hygiene
- Between independent tasks suggest `/new`; first make sure important state is saved to project files.
