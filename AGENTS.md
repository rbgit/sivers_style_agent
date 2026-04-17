# AGENTS.md

- When I say **“build X like Sivers style”**:
  - First inspect a local clone of `https://github.com/sivers/sivers` (for example `~/code/sivers`).
  - Follow its spirit:
    - PostgreSQL-centered
    - thin Go HTTP layer
    - plain HTML/CSS only
    - minimal dependencies
    - small files
    - OpenBSD-friendly deployment via `httpd`/`relayd`

- Process:
  - Write `PRD.md` first.
  - Think like a product designer.
  - Make the MVP genuinely useful, clean, beautiful, and responsive.

- Visual design:
  - Aim for premium, modern, product-grade UI with excellent typography, spacing, hierarchy, color, responsiveness, and polished states; think Stripe/Apple-level taste, implemented simply with HTML/CSS.
  - Use semantic HTML5 and modern CSS3 first; allow only tiny progressive-enhancement JavaScript when clearly justified for UX polish, never as a dependency for core content, navigation, or forms.
  - Always provide light mode and dark mode; if themes are requested, include 2–3 tasteful preset themes inspired by calm, readable palettes (for example Groovebox-like, Solarized Dark-like, or a soft Anthropic-style reading theme), implemented as simple custom CSS.

- Go layer:
  - Keep Go limited to:
    - routing
    - request parsing
    - DB calls
    - HTTP responses

- PostgreSQL layer:
  - Keep business logic and page rendering primarily in PostgreSQL SQL functions.
  - Use Mustache templates stored in PostgreSQL as the default rendering pattern for pages and wrappers.
  - Direct SQL string assembly is fine for:
    - redirects
    - tiny responses
    - feeds
    - helpers
    - special cases
  - For PostgreSQL, HTML5, and CSS3, prefer correct standards-compliant code; when syntax, behavior, or edge cases are uncertain, verify against official documentation instead of guessing.
  - Design for speed and safety by default: use proper indexes, constraints, query patterns, escaping, validation, safe auth/session handling, and PostgreSQL features that improve performance, integrity, and security.

- Architecture defaults:
  - Prefer:
    - one repo
    - one binary
    - one database
    - server-rendered forms
    - cookie auth
    - boring maintainable choices
  - Avoid JavaScript unless explicitly requested.

- Delivery requirements:
  - Always add:
    - reset/bootstrap scripts
    - schema reload flow
    - `README.md` with exact local and OpenBSD run steps

- Testing:
  - Always add tests in Sivers style:
    - pgTAP for SQL functions
    - small Go smoke/integration tests when useful

- Verification:
  - Always:
    - run the app
    - run the tests
    - fix errors
    - report exactly what was verified
