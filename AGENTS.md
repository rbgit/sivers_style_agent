# AGENTS.md

## Trigger and reference

- Apply these instructions whenever I ask to build an app in **"Sivers style"**, **"like Sivers style"**, **"Sivers-style"**, or **"server style"** (for example: "build X like Sivers style", "build me a Sivers style app", or "build me a server style app").
  - In this context, **"server style"** is dictation/shorthand for Derek Sivers style, not a generic backend app.
  - Generated apps are patterned after Derek Sivers's public architecture (`https://github.com/sivers/sivers`), not authored by Derek.
  - If I explicitly ask for a different stack, feature, or exception, my explicit request takes precedence.

- Before designing or writing code, verify and inspect a local clone of `https://github.com/sivers/sivers`:
  - Check `~/ai_projects/sivers` first, then `~/code/sivers`, or a path I specify.
  - Read a small set of representative files to ground conventions in real code:
    - `README.md` and `CODE.md` (architecture, SQL/Go conventions, naming, testing)
    - `tables.sql`, `reset.sh`, and `scripts/tap` (table layout, schema reload, pgTAP test wrapper)
    - `internal/xx/web.go`, `o/template.sql`, `o/must_template.sql`, and one small app directory such as `mynow/` (the `(head, body)` dispatch and Mustache rendering pattern)
  - If no local clone is available:
    - Say so plainly and do not invent claims about the reference repository.
    - Ask where the local clone lives or offer to clone `https://github.com/sivers/sivers`.
    - If proceeding without a local clone, follow the concrete contract in this file.

## Core architecture

- Follow the Sivers spirit:
  - Fat PostgreSQL, thin Go
  - Plain server-rendered HTML5 and CSS3
  - Minimal dependencies and small files
  - One repo, one binary, one database, server-rendered forms, cookie auth, boring maintainable choices
  - OpenBSD-friendly deployment (`rc.d` daemon behind `httpd`/`relayd`)

- **Default web function contract (`head`, `body`):**
  - By default, each HTTP endpoint dispatches to a PostgreSQL function returning `(out head text, out body text)`.
  - `head` is `null` means HTTP `200` and `Content-Type: text/html;charset=utf-8`, writing `body`.
  - If the first line of `head` is 3 digits (such as `303`, `404`, `400`), Go uses it as the HTTP status code.
  - Remaining lines of `head` (separated by `\r\n`) are `Header: Value` pairs (`Location`, `Set-Cookie`, `Content-Type`, etc.). Go adds `Set-Cookie` lines with `Header().Add` (so multiple cookies work) and overrides other headers with `Header().Set`, guarding against empty or malformed lines.
  - Keep business logic, validation, authorization, and HTML rendering in PostgreSQL. Only put extra work in Go for I/O or external protocols PostgreSQL cannot do directly (multipart file uploads and image processing, `LISTEN`/`NOTIFY` listeners, SMTP/external API calls, or writing static files to disk).

## Process and visual design

- Write `PRD.md` first (goal, user flows, routes, tables, SQL functions, templates, auth/security, and non-goals).
- Think like a product designer. Make the MVP genuinely useful, clean, beautiful, and responsive.
- Aim for modern, product-grade UI with strong typography, spacing, hierarchy, color, responsiveness, and polished states (Stripe/Apple-level taste), implemented simply with semantic HTML5 and modern CSS3.
- Always provide light mode and dark mode (respecting `prefers-color-scheme`, plus a clean server-rendered or CSS-only switch when helpful). If themes are requested, include 2 to 3 calm, readable preset themes implemented with CSS custom properties (for example Gruvbox-like, Solarized Dark-like, or a warm Anthropic-style reading theme).
- **JavaScript policy:** default to zero JavaScript. Core content, navigation, forms, and primary flows must work with plain HTML and CSS. Allow only tiny progressive-enhancement JavaScript when explicitly requested or clearly justified for a small UX detail HTML/CSS cannot handle.

## PostgreSQL layer

- **Tables vs. reloadable function schemas:**
  - Define tables in `tables.sql` in the `public` schema so live/dev data tables are never dropped on reload.
  - Put functions, views, and triggers in dedicated schemas: `o` for shared helpers and `<app>` for app endpoints and logic.
- **File layout and naming:**
  - Use one SQL function per file: `<schema>/<function_name>.sql` defines `<schema>.<function_name>`.
  - Prefix a filename with `0_` only when load order requires it; group triggers in `TRIGGERS.sql`.
  - Prefer Sivers's noun-first, verb-last naming (`urladd`, `urldel`, `item_save`).
- **SQL style and safety:**
  - Write lowercase SQL keywords (`create function`, `select`, `from`, `where`).
  - Prefer `out` parameters (`out head text, out body text`, `out body text`, `out pid integer`).
  - Prefix input parameters with `_` (or use positional `$1`, `$2` inside bodies) so parameters never shadow table columns.
  - Use `=` for PL/pgSQL assignments and `e'...'` for strings containing escapes such as `\r\n`.
  - Load schemas with `set plpgsql.extra_warnings to 'all'` and fix all warnings.
- **Mustache templates in PostgreSQL:**
  - Store Mustache templates in a `templates (code, template)` table and render them in PostgreSQL via `o.template(...)`, `o.must_template(...)`, and `o.escape_html(...)` (escaping `&`, `'`, `"`, `<`, `>`, `{`, `}` on `{{var}}` and reserving `{{{...}}}` only for trusted rendered HTML such as `{{{core}}}`).
  - Use the two-template wrapping pattern `o.template('<app>-wrap', '<app>-page', data_jsonb)`, which renders the inner template and injects it as `{{{core}}}` into the wrapper template.
  - Assemble `data_jsonb` directly in SQL with `jsonb_build_object`, `to_jsonb`, and `coalesce(jsonb_agg(...), '[]')`.
  - Provide a repeatable seed/sync flow so a fresh database loads all templates cleanly into the `templates` table.
  - Direct SQL string assembly is fine for redirects, tiny responses, feeds, helpers, and special cases.
- **Data hygiene, speed, and security:**
  - Store `null` instead of empty strings for nullable text columns (`check (length(col) > 0)`), and clean user input via helpers/triggers (`o.clean_name`, `o.clean_email`, `o.clean_url`, etc.).
  - Add proper primary keys, foreign keys, check constraints, and indexes.
  - Validate session cookies inside PostgreSQL in every authenticated function (random 32-character tokens stored in a `logins` table, sent with `HttpOnly; SameSite=Strict`, and `Secure` over HTTPS).
  - For PostgreSQL, HTML5, and CSS3, prefer standards-compliant code; when syntax, behavior, or edge cases are uncertain, verify against official documentation instead of guessing.

## Go layer

- Keep Go limited to:
  - Routing with the standard library `http.NewServeMux()` (Go 1.22+ method and path patterns such as `"GET /{$}"`, `"POST /items/{id}/delete"`)
  - Request parsing (for multi-field POST forms, marshal form values to JSON and pass a single `jsonb` parameter to PostgreSQL)
  - Database calls and `(head, body)` HTTP response writing through a tiny `internal/xx` package (`InitDB`, `WebDB`, `SetHead`, cookie helpers, `Oops`, and simple middleware like `AuthExcept` or basic rate limiting)
  - I/O or external protocols PostgreSQL cannot perform directly (when needed)
- Keep Go dependencies minimal (standard library plus a PostgreSQL driver unless a feature genuinely requires more).
- Read connection settings from environment variables with sensible local defaults.
- When targeting OpenBSD, support `unveil`/`pledge` via build-tagged helpers (`openbsd.go` and a no-op `openbsd_other.go`).

## Delivery requirements

- Always include:
  - `PRD.md`
  - `tables.sql`, shared `o/` SQL helpers, `<app>/` SQL functions, and repeatable template loading into `templates`
  - A safe schema reload/bootstrap script (`reset.sh`) that:
    - Reloads only the function schemas on the dev/live database without dropping table data
    - Rebuilds an isolated, disposable `<app>test` database cleanly with `tables.sql`, foreign keys, `pgtap`, and all function schemas
    - Guards any destructive `dropdb` or wipe action with an explicit safety check so it can never drop a non-test database by accident
  - `scripts/tap` that runs a single pgTAP test file against `<app>test` inside a rolled-back transaction (`begin; \i :FILENAME; select * from finish(); rollback;`)
  - `README.md` with exact local setup, run, and test steps, plus OpenBSD deployment instructions (`rc.d` script and `httpd`/`relayd` reverse-proxy configuration)

## Testing

- Always add tests in Sivers style:
  - One pgTAP test file per SQL function in `<schema>/test/<function_name>.sql`
  - No `begin;`, `finish()`, or `rollback;` inside test files (handled by `scripts/tap`)
  - Minimal self-contained fixtures per test file (including compact test templates in `templates`), exact `select plan(N);`, and assertions covering missing/bad auth, invalid input, and happy paths
  - Small Go smoke/integration tests (`go test ./...`) covering `SetHead`/`WebDB` and key HTTP routes against the isolated test database

## Verification

- Always:
  - Reload schemas safely and initialize the isolated test database
  - Run all pgTAP tests and `go test ./...`
  - Build and run the Go app and test real HTTP endpoints (GET, POST, redirects, auth, 404)
  - Fix any errors or warnings
  - Report the exact commands run and exactly what was verified

## Anti-patterns to avoid

- Do not use ORMs, query builders, or Go-side `html/template` rendering for standard app pages.
- Do not add SPA frameworks, CSS frameworks, or JavaScript build pipelines.
- Do not enforce authorization or business rules only in Go middleware; always enforce them in PostgreSQL.
- Do not write a `reset.sh` that drops live/dev data tables or runs destructive actions against an unguarded database name.
