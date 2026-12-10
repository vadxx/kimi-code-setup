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
- Suggest `/new` proactively when a task lands or the session drags on (not mid-debugging). Save state to project files first; attach a 2-sentence kickoff hint: goal + state, pointing to a doc or commit. On an explicit handoff request, just give the hint.
- Before running a command, estimate its duration; anything expected over ~5 min is a "long run" — follow the Quota rules (detached + `timeout`, no live watching).
- One session = one task: no pending work — write the handoff state and tell the user to `/new`; never idle "just in case".

## Quota
- Anything expected to run >~5 min: start detached with an external `timeout`, never watch live (if asked — poll <=1/60 s, <=5 polls, one-line status) and stop it yourself once it overruns; once a session passes ~50% of the model window or ~1 h of work, offer to compact or `/new` with a handoff hint instead of burning quota on a bloated context.
- Long reruns (expected >5 min): default to deferring or shrinking the goal, not to running; run in-session only as an explicit opt-in after a one-line "no cheaper equivalent exists" statement — a repro/ETA/checkpoint alone never justifies the run.
