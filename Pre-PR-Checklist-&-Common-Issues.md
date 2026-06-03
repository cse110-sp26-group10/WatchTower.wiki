This document serves as the final operational gate for all code reaching the main repository trunk. Follow the pre-flight checks and consult the troubleshooting register if your local environment exhibits unexpected behavior.

---

## 1. Pre-PR Submission Checklist

Before clearing a feature branch Pull Request for peer review, you must explicitly confirm and check off every operational line below.

- [ ] **Zero Dashboard Drift:** No structural schema adjustments, table modifications, or database constraints were changed directly using the remote cloud Supabase web dashboard UI.
- [ ] **Trunk Integration Verification:** Your local environment is fully synchronized with the upstream main line (`git fetch origin main` + `git merge origin/main`) before creating your migration.
- [ ] **Deterministic Migration Logging:** All database alterations are cleanly captured in an immutable, timestamped SQL delta script using `npx supabase db diff -f <name>`.
- [ ] **Cold Start Validation:** Running `npx supabase db reset` successfully tears down, builds, maps schemas, and seeds your local instance from scratch with zero relational errors.
- [ ] **Manual Migration Auditing:** The generated script files within `supabase/migrations/` have been opened and manually verified to ensure they do not introduce unintended database changes or noise.
- [ ] **Zero-Trust Credential Pass:** Local application environment assets (`.env`) are securely ignored by local tracking. No raw encryption tokens, backend secrets, or API credentials are hard-coded into your code changes.

---

## 2. Common Issues & System Troubleshooting

### 2.1 Supabase & Database Layer

#### 🛑 Symptom: Ingestion server crashes reporting `Invalid supabaseUrl`
* **Root Cause:** Malformed or broken environment parameters parsed during the application's boot routine.
* **Resolution:** Inspect your `src/prototype/server/.env` definitions. Confirm there are no accidental trailing whitespaces, unintended quote inclusions, or missing protocol blocks (`http://` or `https://`).

#### 🛑 Symptom: Read/Write queries return empty arrays or persistent permission errors
* **Root Cause:** The ingestion layer is presenting the public `anon` publishable key signature to Supabase.
* **Resolution:** Since Row Level Security (RLS) is explicitly active across all data contexts, the public token is blocked. Swap your `.env` configuration flags to utilize the elevated internal `service_role` secret token string.

#### 🛑 Symptom: Changes to database keys or paths inside `.env` are completely ignored
* **Root Cause:** Environment structures are immutable and parsed exactly once when the engine initializes.
* **Resolution:** Drop your running terminal thread using `Ctrl + C` and launch the engine again using `npm start` to re-cache the variable context.

---

## 2.2 Server & Ingestion Layer

#### 🛑 Symptom: Server engine crashes with a `Node.js 20 detected without native WebSocket` error
* **Root Cause:** The local environment is missing native fallback web-socket driver layers.
* **Resolution:** Change your workspace target into the server tracking space (`cd src/prototype/server`) and execute an explicit `npm install` to load the `ws` structural abstraction module.

#### 🛑 Symptom: Cross-Origin Resource Sharing (CORS) exceptions thrown on application lifecycle calls
* **Root Cause:** The data server is incorrectly dropping global wildcard blocks (`*`) back to incoming clients that pass session credentials.
* **Resolution:** Verify your local runtime node script matches the dynamic validation pattern. Ensure the server is echoing back the exact requesting client identity after filtering it through the verified `isAllowedOrigin()` helper logic.

---

## 2.3 Network, Tooling, & Local Client

#### 🛑 Symptom: Client tracking engine `tracker.js` hangs or takes ~20 seconds to load on a fresh launch
* **Root Cause:** Known environment initialization latency artifact during cold-boot handshakes with the tracking proxy.
* **Resolution:** No action required. Allow the initialization loop to settle for roughly 20 seconds upon opening the workspace testbeds before attempting to execute data tracking changes.

#### 🛑 Symptom: Shell throws `which initdb points to wrong path` error on macOS architectures
* **Root Cause:** Missing explicit PostgreSQL binary configuration maps within your current terminal context path arrays.
* **Resolution:** Execute the following block within your terminal shell to bind your paths to the correct homebrew tracking endpoints:
```bash
  echo 'export PATH="/opt/homebrew/opt/postgresql@15/bin:$PATH"' >> ~/.zshrc
  source ~/.zshrc
  brew services restart postgresql@15