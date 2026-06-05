## Technical Stack

WatchTower intentionally avoids heavy third-party frameworks to maintain low performance overhead and high transparency.

| Layer | Technology | Notes |
| :--- | :--- | :--- |
| **Markup** | HTML5 | Semantically structured markup. |
| **Styling** | CSS3 | Native styling patterns (no UI frameworks or preprocessors). |
| **Logic** | Vanilla JavaScript | Clean ES6+ implementation without bundler dependencies. |
| **Database**| Supabase / PostgreSQL | Managed backend layer with strict schema definitions. |
| **Testing** | Jest / Vitest, Playwright | Unit validation alongside end-to-end user flow automation. |
| **CI/CD** | GitHub Actions | Automated linting and regression testing pipelines. |
| **Docs** | JSDocs, MADR | Code-level documentation paired with Architecture Decision Records. |

---

## Repository Structure

```text
WatchTower/
├── .github/
│   └── workflows/                # CI GitHub Actions pipelines
├── admin/
│   ├── feedback/                 # Code review #1 feedback
│   └── sprints/                  # Sprint logs and planning docs 
├── archive/                      # Retired early prototype
│   ├── prototype/                # Static multi-page dashboard + server + tracker
│   │   ├── dashboard/       
│   │   ├── server/            
│   │   ├── tracker/
│   │   └── README.md
│   └── filters.js                # Reusable event filter helpers (by type, deployment, severity, etc.) (duplicate of src/filters.js)
├── docs/
│   ├── adr/                      # Architecture Decision Records (MADR format)
│   ├── design/                   # Design artifacts and wireframes
│   ├── process/                  # CI documentation
│   ├── questions/                # Questions for professor
│   ├── research/                 # Documentation for research into related products, design, and features
│   ├── specs/                    # MVP, technical spec, changelog, GenAI log
│   ├── testing/                  # Testing plan
│   ├── ucd/                      # Personas, user stories, and design brief
│   ├── user/                     # Tracker integration and user docs
│   └── pr-template.md
├── src/
│   ├── app/                      # Current app
│   │   ├── dashboard/            # Dashboard SPA
│   │   │   └── assets/scripts/   # pages/, components/, core/
│   │   ├── server/               # Node API + Supabase client
│   │   └── tracker/              # Client-side tracker
│   ├── prototype/                # Legacy parallel of app/
│   ├── test-app/                 # Fake storefront for tracker/integration tests
│   └── filters.js                # Reusable event filter helpers (by type, deployment, severity, etc.)
├── supabase/                     # DB schema, migrations, configs
├── tests/                        # Unit and E2E tests
│   ├── e2e/                      # Playwright e2e workflows testing 
│   └── unit/                     # Vitest unit tests
├── .htmlvalidate.json
├── .stylelintrc.json
├── eslint.config.js
├── playwright.config.js
├── vitest.config.js
├── package.json
└── README.md