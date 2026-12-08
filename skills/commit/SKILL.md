---
name: commit
description: Commit rules and workflow for this user. Use when asked to commit, create a commit, amend, or prepare changes for commit.
---

# Commit

## Rules
- Message style: match the repo's `git log` — imperative mood, no prefixes (no `feat:`, `fix:` etc. unless the repo already uses them).
- Granularity: 1 feature = 1 commit. Iterating on the current task — `git commit --amend`, don't chain small commits.
- Commit only what the task touched; don't sweep in unrelated working-tree changes.
- Before committing, review the diff: `git diff --staged` — no debug leftovers, no temp files, no secrets.

## Workflow
1. `git status` + `git diff` — confirm the change set.
2. Stage explicitly by path, not `git add -A`.
3. Commit with a message in the repo's style.
4. Report: one line — commit hash + subject.
