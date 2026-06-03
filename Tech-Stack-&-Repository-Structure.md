# Tech Stack & Repository Structure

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
│   └── workflows/                # CI/CD GitHub Actions pipelines
├── admin/
│   └── sprints/                  # Sprint logs and planning docs
├── docs/
│   ├── adr/                      # Architecture Decision Records (MADR format)
│   ├── design/                   # Design artifacts and wireframes
│   ├── specs/
│   │   ├── MVP_DEFINITION.md
│   │   ├── TECHNICAL_SPECS.md
│   │   ├── CHANGELOG.md
│   │   └── GENAI.md              # AI assistance disclosure log
│   ├── user/                     # User personas and stories
│   └── pr-template.md
├── src/
│   └── assets/                   # JS, CSS, images
├── tests/                        # Unit and E2E tests
├── eslint.config.js
├── playwright.config.js
├── vitest.config.js
└── README.md