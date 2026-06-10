## Technical Stack

WatchTower intentionally avoids heavy third-party frameworks to maintain low performance overhead and high transparency.

| Layer | Technology | Notes |
| :--- | :--- | :--- |
| **Markup** | HTML5 | Semantically structured markup. |
| **Styling** | CSS3 | Native styling patterns (no UI frameworks or preprocessors). |
| **Logic** | Vanilla JavaScript | Clean ES6+ implementation without bundler dependencies. |
| **Backend** | Node.js | HTTP server handling all API routes, event ingestion, and uptime monitoring. |
| **Database** | Supabase / PostgreSQL | Managed backend layer with strict schema definitions. |
| **Auth** | Supabase Auth | Email/password login with session management. |
| **Notifications** | NodeMailer, ntfy | Email alerts via Gmail SMTP and push notifications via ntfy. |
| **Testing** | Vitest, Playwright | Unit validation alongside end-to-end user flow automation. |
| **Linting** | ESLint, html-validate, Stylelint | JS, HTML, and CSS validation enforced in CI. |
| **CI/CD** | GitHub Actions | Automated linting, testing, and security audit pipelines. |
| **Docs** | JSDoc, MADR | Code-level documentation paired with Architecture Decision Records. |

---

## Repository Structure

```text
WatchTower/
├── .github/
│   └── workflows/               # GitHub Actions CI workflow
├── admin/
│   ├── feedback/                # Team feedback and retrospectives
│   └── sprints/                 # Sprint planning and status documents
├── archive/                     # Archived prototypes and legacy code
├── docs/
│   ├── adr/                     # Architecture Decision Records
│   ├── design/                  # Design plans and artifacts
│       └──  lo-fi wireframes    # Lo-Fi Wireframes from Figma
│       └──  high-fi wireframes  # High-Fi Wireframes from Figma
│       └──  study guide         # Study Guide From Figma
│   ├── process/                 # Development process documentation
│   ├── questions/               # Questions and notes for stakeholders
│   ├── research/                # Research and competitive analysis
│       └──  research infographics # Research infographics from Figma 
│   ├── specs/                   # MVP, technical specifications, changelog
│   ├── superpowers/             # Team superpower planning documents
│   ├── testing/                 # Testing plans and strategy
│   ├── ucd/                     # User-centered design artifacts
│       └──  user persona infographics # User persona infographics from Figma 
│   ├── user/                    # User documentation
│   └── pr-template.md           # Pull request template
├── src/
│   ├── js/                      # Shared application scripts
│   ├── prototype/               # Main WatchTower prototype
│   │   ├── dashboard/           # Dashboard frontend
│   │   ├── server/              # Backend API and notification services
│   │   └── tracker/             # Client-side monitoring script
│   └── test-app/               # Sample application used for testing
├── supabase/
│   ├── migrations/             # Database schema migrations
│   └── seed.sql                # Seed data
├── tests/
│   ├── e2e/                    # Playwright end-to-end tests
│   └── unit/                   # Vitest unit tests
├── .gitignore
├── .htmlvalidate.json          # HTML validation configuration
├── .stylelintrc.json           # Stylelint configuration
├── eslint.config.js            # ESLint configuration
├── package.json                # Project dependencies and scripts
├── package-lock.json
├── playwright.config.js        # Playwright configuration
├── vitest.config.js            # Vitest configuration
└── README.md                   # Project overview and setup guide