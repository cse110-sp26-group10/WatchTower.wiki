## Technical Stack

WatchTower intentionally avoids heavy third-party frameworks to maintain low performance overhead and high transparency.

| Layer | Technology | Notes |
| :--- | :--- | :--- |
| **Markup** | HTML5 | Semantically structured markup. |
| **Styling** | CSS3 | Native styling patterns (no UI frameworks or preprocessors). |
| **Logic** | Vanilla JavaScript | Clean ES6+ implementation without bundler dependencies. |
| **Database**| Supabase / PostgreSQL | Managed backend layer with strict schema definitions. |
| **Testing** | Vitest, Playwright | Unit validation alongside end-to-end user flow automation. |
| **CI/CD** | GitHub Actions | Automated linting and regression testing pipelines. |
| **Docs** | JSDocs, MADR | Code-level documentation paired with Architecture Decision Records. |

---

## Repository Structure

```
WatchTower/
├── .github/
│   └── workflows/                # GitHub Actions CI workflow
├── admin/
│   ├── feedback/                 # Team feedback and retrospectives
│   ├── sprints/                  # Sprint planning and status documents
│   └── pr-template.md            # Pull request template
├── archive/                      # Archived prototypes and legacy code
├── docs/
│   ├── adr/                      # Architecture Decision Records
│   ├── design/                   # Design plans and artifacts
│   ├── questions/                # Questions and notes for stakeholders
│   ├── research/                 # Research and competitive analysis
│   ├── specs/                    # MVP, technical specifications, changelog
│   ├── testing/                  # Testing plans and strategy
│   └── user/                     # User documentation
├── node_modules/
├── src/
│   ├── app/                      # Main WatchTower application
│   ├── test-app/                 # Sample application used for testing
│   ├── .gitkeep
│   └── filters.js
├── supabase/
│   ├── .branches/
│   ├── .temp/
│   └── migrations/               # Database schema migrations
├── tests/
│   ├── e2e/                      # Playwright end-to-end tests
│   └── unit/                     # Vitest unit tests
├── .gitignore
├── .htmlvalidate.json            # HTML validation configuration
├── .stylelintrc.json             # Stylelint configuration
├── eslint.config.js              # ESLint configuration
├── package.json                  # Project dependencies and scripts
├── package-lock.json
├── playwright.config.js          # Playwright configuration
├── vitest.config.js              # Vitest configuration
└── README.md                     # Project overview and setup guide
```