# Sivers Style Agent

A small reusable `AGENTS.md` for building apps in the style of `https://github.com/sivers/sivers`:
- PostgreSQL-first
- thin Go layer
- server-rendered HTML/CSS
- OpenBSD-friendly
- beautiful, simple, product-quality UI
- tests and verification always required

## Use it

### Pi
- Copy `AGENTS.md` into your repo root, or to `~/.pi/agent/AGENTS.md` for global use.
- Then ask: **“Build me X like Sivers style.”**

### OpenCode, Codex, Claude, or any other model
- Use this file as your repo instructions, agent instructions, or paste it into the system prompt.
- If possible, keep a local clone of `https://github.com/sivers/sivers` available in a simple path such as `~/code/sivers` so the model can inspect it directly.

## Best results
- Give the model a clear product goal.
- Keep the stack constrained.
- Ask for PRD first, then implementation, then tests, then verification.

That is enough to get a strong, practical MVP surprisingly often.
