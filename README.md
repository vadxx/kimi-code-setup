# kimi-code-setup

Token-efficient setup for [Kimi Code CLI](https://github.com/MoonshotAI/kimi-code): lean global `AGENTS.md`, on-demand skills instead of heavy plugins, safe `yolo` permission config.

## Install

```sh
git clone --depth 1 https://github.com/vadxx/kimi-code-setup /tmp/kimi-code-setup
cd /tmp/kimi-code-setup

cp AGENTS.md ~/.kimi-code/AGENTS.md
mkdir -p ~/.kimi-code/skills
cp -r skills/* ~/.kimi-code/skills/
```

Then merge `config.example.toml` into `~/.kimi-code/config.toml` by hand (don't replace — provider/model entries come from `kimi` login). Run `/reload` or start a new session. To update later, repeat the same steps.

## Contents

- `AGENTS.md` — global rules (~20 lines, loaded every session): concise replies, output filtering, subagent policy, code style, test-first.
- `skills/` — loaded only when triggered: `commit`, `review`, `research`.
- `config.example.toml` — budget defaults (256k model, low thinking effort), disabled unused tool schemas (AgentSwarm, Cron*) to trim startup tokens, + deny-list that makes `yolo` safe.

English on purpose: instructions in English tokenize noticeably cheaper than non-Latin scripts, and `AGENTS.md` rides along with every prompt. No always-on hooks — that's what makes plugin packs expensive.
