# Sivers Style Agent

A reusable `AGENTS.md` for building web apps patterned after Derek Sivers's public codebase (`https://github.com/sivers/sivers`):

- PostgreSQL-centered web functions returning `(head, body)`
- Mustache HTML templates stored and rendered in PostgreSQL
- Thin Go HTTP layer using the standard library
- Plain, modern, product-grade HTML5 and CSS3 (zero JS by default)
- pgTAP SQL tests, Go integration tests, and live HTTP verification
- OpenBSD-friendly deployment via `rc.d` and `httpd`/`relayd`

## Supported triggers

`AGENTS.md` recognizes both **"Sivers style"** and **"server style"** (a common voice-dictation phrasing for Sivers style):

- "Build me a bookmark manager in Sivers style."
- "Build me a server style habit tracker."
- "Build X like Sivers style."

## Installing it so it works in every project

Keeping `AGENTS.md` only inside this repository does not apply when you open a different repository. To get this behavior every time across projects, install it globally or copy it into each target repo.

### Pi (global, works across all projects)
- **Option A (global instructions):** Append or merge the Sivers-style sections of `AGENTS.md` into `~/.pi/agent/AGENTS.md`. Do not overwrite `~/.pi/agent/AGENTS.md` if it already has your global preferences.
- **Option B (Pi skill):** Place the Sivers-style instructions in a dedicated skill file such as `~/.pi/agent/skills/sivers-style/SKILL.md` (with YAML frontmatter `name` and `description`) so Pi can load it on demand without bloating your global `AGENTS.md`.

### Pi (single repository)
- Copy `AGENTS.md` into the root of the repository where you want to build the app.

### Other coding agents (Claude Code, Codex, OpenCode, etc.)
- Add `AGENTS.md` to your target repository's agent instruction file, or merge it into your tool's global user instructions or system prompt (exact global filenames vary by client).

## Local reference repository

For best fidelity, keep a local clone of `https://github.com/sivers/sivers` on your machine:

```sh
git clone https://github.com/sivers/sivers ~/ai_projects/sivers
```

The instructions check `~/ai_projects/sivers` first, then `~/code/sivers` (or any path you specify), and inspect representative SQL, Go, template, and pgTAP test files. If no local clone is present, the agent states that clearly and falls back to the self-contained contract in `AGENTS.md`.

## Best results
- Give the agent a clear product goal and target user.
- Let it follow the full flow: `PRD.md` first, then PostgreSQL schema and functions, thin Go HTTP layer, pgTAP and Go tests, and live HTTP verification.
- Keep the stack constrained unless you explicitly want an exception.
