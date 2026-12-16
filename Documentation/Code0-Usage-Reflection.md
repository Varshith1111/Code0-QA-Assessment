# Code0 Usage Reflection & Verification Log

> **Execution Status:** **Completed for All 5 Planned Investigation Areas** (`TC-07`, `TC-08`, `TC-11`, `TC-13`, `TC-14`, `TC-15`, `TC-19`, `TC-20`, `TC-21`, `TC-22`, `TC-25`, `TC-26`)  
> **Policy:** Every response, line citation, and verification check documented below reflects actual Code0 (`CodeZero AI IDE` v2.3.2) outputs captured during live testing on `expressjs/express`.

---

## Target Repository Details

- **Repository URL:** `https://github.com/expressjs/express`
- **Commit SHA Tested:** `43fca52d28a422c8be48fd489cbd4f2d6152bab6`
- **AI Provider & Model Used:** `OpenRouter — Auto (free)`
- **Execution Date:** `2026-12-15`

---

## Section 1: Repository Structure Understanding

- **Execution Status:** `Executed (Verified)` (`TC-07`, `TC-08`)

### 1.1 What Question I Asked Code0
> `"List the top-level directory structure, explain what each folder holds, and identify the main entry point file(s)."` *(preceded by repository overview query)*

### 1.2 What Code0 Was Expected to Return
- Accurate top-level directory breakdown (`lib/`, `test/`, `examples/`, `.github/`) and root files (`index.js`, `package.json`, `Readme.md`, `History.md`, `LICENSE`).
- Identification of `index.js` re-exporting `lib/express.js` (`createApplication()`).

### 1.3 What Code0 Actually Returned
- In `TC-07` (`58s · 70k tokens · 8 tools`), CodeZero identified Express as a JavaScript (ES6+) web framework, listed exact runtime dependencies from `package.json` (`router`, `body-parser`, `serve-static`, `accepts`, `content-type`, `mime-types`, `type-is`, `cookie`, `cookie-signature`, `debug`, `finalhandler`, `on-finished`, `http-errors`, `qs`, `proxy-addr`, `send`, `etag`, `fresh`, `range-parser`), dev tooling (Mocha + Supertest, ESLint, NYC), and the ESM Quick Start snippet from `Readme.md`.
- In `TC-08` (`36s · 23k tokens · 1 tool`), CodeZero returned a Markdown table covering `lib/`, `test/`, `examples/`, `.github/`, `index.js`, `package.json`, `Readme.md`, `History.md`, `LICENSE`, and `.eslintrc.yml` / `.eslintignore` / `.editorconfig` / `.npmrc` / `.gitignore`, and stated that `index.js` is the single public export re-exporting `createApplication()` from `lib/express.js`.

### 1.4 How I Independently Verified the Response
- [x] Checked `%USERPROFILE%\repos\express` directory listing against every directory/file listed.
- [x] Read `express/index.js` (line `11`: `module.exports = require('./lib/express');`), `express/package.json` (lines `34–98`), and `express/Readme.md` (lines `36–48`).

### 1.5 My Observations
- Factual accuracy was 100% aligned with the actual repository files (`package.json`, `Readme.md`, `index.js`).
- **UX Note (`UI-001`):** In `TC-08`, the Markdown table's right-hand `Purpose` column clipped slightly behind a horizontal scrollbar when sidebars were open.

---

## Section 2: Function Investigation

- **Execution Status:** `Executed (Verified)` (`TC-11`, `TC-13`)

### 2.1 What Question I Asked Code0
> `"Explain how normalizeType in lib/utils.js works step by step, including its parameters, return value, and any edge cases."`

### 2.2 What Code0 Was Expected to Return
- Exact return shape differences between MIME strings containing `/` (`acceptParams`) and shorthand extensions (`mime.lookup`).
- Accurate edge cases (fallback to `application/octet-stream`, whitespace trimming, `q` parameter handling, malformed parameter skipping, empty string).

### 2.3 What Code0 Actually Returned
- In `TC-11`/`TC-13` (`28s · 52k tokens · 1 tool`), CodeZero showed examples (`"text/html"`, `"text/html; charset=utf-8"`, `"text/html; q=0.5"`, `"foo"`) and listed 6 edge cases & quirks:
  1. No `quality` property on the shorthand path.
  2. Unknown extension falls back to `application/octet-stream`.
  3. Whitespace is `.trim()`med on MIME value and parameter keys/values.
  4. `q` goes into `quality`; other parameters go into `params`.
  5. Malformed parameters without `=` before `;` are skipped (`splitIndex > endIndex`).
  6. Empty string `""` falls back to `{ value: "application/octet-stream", params: {} }`.

### 2.4 How I Independently Verified the Response
- [x] Read `express/lib/utils.js` lines `61–120` (`normalizeType` and `acceptParams`) line by line.
- [x] Confirmed line `64` omits `quality`, `|| 'application/octet-stream'` fallback, lines `93/107/108` `.trim()`, lines `102–105` `splitIndex > endIndex`, and lines `110–114` `key === 'q'`.

### 2.5 My Observations
- CodeZero captured subtle implementation quirks (including asymmetric `quality` key omission and the `splitIndex > endIndex` parser loop behavior) accurately in a single tool call (`28s`).

---

## Section 3: Cross-file Investigation

- **Execution Status:** `Executed (Verified)` (`TC-14`, `TC-15`)

### 3.1 What Question I Asked Code0
> `"Trace how index.js connects to createApplication in lib/express.js and app.init in lib/application.js, and tell me which files use normalizeType."`

### 3.2 What Code0 Was Expected to Return
- Ordered call chain `index.js` → `lib/express.js` (`createApplication()`) → `lib/application.js` (`app.init()`).
- Exact definition location of `normalizeType` and all files importing/calling it.

### 3.3 What Code0 Actually Returned
- In `TC-14`/`TC-15` (`32s · 95k tokens · 4 tools`), CodeZero traced `createApplication()` mixing in `proto` from `lib/application.js`, calling `app.init()` (initializing `this.cache`, `.engines`, `.settings`, `this.defaultConfiguration()`, and lazy `this.router` getter returning `new Router`), and returning `app`.
- For `normalizeType`, CodeZero cited `lib/utils.js` (line `61`) and listed every caller:
  - `lib/response.js` lines `27–28`: `var normalizeType = require('./utils').normalizeType;`
  - `lib/response.js` line `588`: `this.set('Content-Type', normalizeType(key).value);`
  - `lib/response.js` line `594`: `types: normalizeTypes(keys).map(function (o) { return o.value ...`
  - `test/utils.js` lines `29, 31, 40`: Unit tests for `utils.normalizeType`
  - Stated no other source file in the repo calls `normalizeType` directly.

### 3.4 How I Independently Verified the Response
- [x] Read `express/lib/application.js` lines `59–83`, `express/lib/response.js` lines `580–599`, and `express/test/utils.js` lines `29–46`.
- [x] Ran `git grep -n normalizeType` across `%USERPROFILE%\repos\express` and confirmed 100% line-number accuracy and zero missed callers.

### 3.5 My Observations
- Cross-file reference lookup and exact line citation were completely accurate down to exact line numbers (`27–28`, `588`, `594`, `29`, `31`, `40`, `61`).

---

## Section 4: Dependency Investigation

- **Execution Status:** `Executed (Verified)` (`TC-19`, `TC-20`)

### 4.1 What Question I Asked Code0
> `"1) Explain how lib/express.js and lib/application.js interact and which interfaces connect them. 2) List the main runtime dependencies in package.json with their exact versions, and explain where router and etag are used in lib/. 3) If the router package were removed, which files and Express features would break?"`

### 4.2 What Code0 Was Expected to Return
- Exact versions from `package.json` (`router: ^2.2.0`, `etag: ^1.8.1`), usage in `lib/express.js`, `lib/application.js`, and `lib/utils.js`, and concrete breakage points if `router` were removed.

### 4.3 What Code0 Actually Returned
- In `TC-19`/`TC-20` (`3m 40s · 37k tokens · 4 tools`), CodeZero listed runtime dependencies (`router ^2.2.0`, `etag ^1.8.1`, etc.) and produced a structured impact table for removing `router`:
  - `lib/express.js` (`line 19`): fails loading, breaks `express.Router` / `express.Route` exports.
  - `lib/application.js` (`line 26`, `lines 74–81`): `new Router(...)` fails.
  - `app.handle` (`line 177`): `this.router.handle(req, res, done)` breaks.
  - Middleware mounting `app.use` (`line 222` `router.use`) and sub-app mounting (`lines 230–237`), `app.route`, `app.param`, and `app.[method]` delegation break.
- For `etag`, CodeZero linked `lib/application.js` (`line 95`: `this.set('etag', 'weak')`) → `compileETag` → `exports.etag` / `exports.wetag` in `lib/utils.js`.

### 4.4 How I Independently Verified the Response
- [x] Opened `express/package.json` (`"router": "^2.2.0"`, `"etag": "^1.8.1"`).
- [x] Checked `lib/express.js` (`line 19`), `lib/application.js` (`lines 26, 74–81, 95, 177, 222, 230–237`), and `lib/utils.js` (`lines 17, 40, 51`).

### 4.5 My Observations
- The dependency blast-radius analysis for `router` was impressively thorough and line-exact across `lib/application.js`.
- **Minor Line Citation Slip (`BUG-001`):** CodeZero stated `etag` is imported at `lib/utils.js` `line 40`; `line 40` is actually `exports.etag = createETagGenerator(...)`, while `require('etag')` is on `line 17`. Also, the `router` removal table reproduced `UI-001` horizontal overflow clipping on Column 2.

---

## Section 5: Follow-up Questions and Response Consistency

- **Execution Status:** `Executed (Verified)` (`TC-21`, `TC-22`, `TC-25`, `TC-26`)

### 5.1 What Questions I Asked Code0
- **Follow-up (`TC-21`):** `"Which files call the second module you just mentioned, what breaks if invalid input is passed, and summarize your previous answer in 2 bullet points."`
- **Mid-Thread Model Switch (`TC-22`):** Switched `Model` from `Auto (free)` to `ScaleDown: Toolcall - free` inside the existing `Explain Express framework purpose` thread (`12,509 earlier entries`) and submitted a follow-up prompt.
- **Fresh Session Consistency (`TC-25`):** Ran `"List the core modules in lib/ and explain how index.js starts an Express application."` in two separate `+` New Chat sessions (`List core modules and Express init` and `Core lib modules and Express startup`).
- **Rephrased Consistency (`TC-26`):** `"How does res.format negotiate Content-Type in Express and which helpers from lib/utils.js does it call?"` (compared against `TC-15`).

### 5.2 What Code0 Was Expected to Return
- Follow-up resolves the implicit target (`etag`) without repeating filenames; mid-thread model switching preserves history and returns a grounded answer within agent loop/token limits; fresh sessions and rephrased queries agree on core files, symbols, and call flow.

### 5.3 What Code0 Actually Returned
- **`TC-21` (`16s · 54k tokens`):** Resolved `"the second module you just mentioned"` as `etag`, cited `lib/utils.js` (`lines 40 & 51`, `compileETag` `lines 130–152`) and `lib/application.js` (`line 95`), explained that invalid `app.set('etag', ...)` input throws `TypeError`, and summarized the prior turn in 2 accurate bullets.
- **`TC-22` (`13m 7s · 12.2M tokens · 125 tools`):** Preserved the `12,509 earlier entries` thread history after switching to `ScaleDown: Toolcall - free`, then entered an unguarded loop invoking internal note/memory tools (`Made a note for later`, `Reviewed past notes`, `Recalled notes on user prefers concise single-sentence summaries`), driving OpenRouter usage to `182 of 50` and returning no answer (`BUG-003`).
- **`TC-25` (`24s / 72k / 10 tools` vs `41s / 50k / 8 tools`):** Both separate fresh sessions consistently described `index.js` → `createApplication()` → `EventEmitter.prototype` + `lib/application.js` mixin → `app.request`/`app.response` → `app.init()` → lazy `Router` getter → `app.handle()` → `this.router.handle` + `finalhandler`.
- **`TC-26` (`5m 51s · 120k tokens · 4 tools`):** Consistently cited `normalizeType` (`line 27` → `line 588`) and `normalizeTypes` (`line 28` → `line 594`) matching `TC-15`.

### 5.4 How I Independently Verified the Response
- [x] Checked `lib/utils.js` (`lines 130–152`), `lib/application.js` (`line 95`), and `lib/response.js` (`lines 574–599`).
- [x] Compared both `TC-25` chat sessions and `TC-15` vs `TC-26` side by side.
- [x] Verified `TC-22` VS Code screenshot telemetry (`13m 7s · 12.2M tokens · 125 tools`, `182 of 50`, `Session Usage: 768k`) and checked default `code0.agent.helperTokenBudget` (`2,000,000`) in extension `package.json`.

### 5.5 My Observations
- Multi-turn context retention (`TC-21`) and architectural consistency (`TC-25`) were strong.
- **Confirmed Accuracy Defect (`BUG-001`):** In `TC-26`, independent reading of `lib/response.js` caught fabricated branch details: CodeZero claimed `line 587` calls `req.accepts()` again (actually `if (key) {`) and that `lines 588–597` send 406 with `res.set('Content-Type', ...)` (actually `next(createError(406, ...))` on lines `593–595`, omitting `obj.default` on line `590` and `.filter` on line `579`). This underscores why QA engineers must always verify AI citations directly against source files.
- **Confirmed Agent Control Defect (`BUG-003`):** Switching to `ScaleDown: Toolcall - free` mid-thread preserved prior thread entries cleanly, but missing tool-loop/token safeguards allowed `125` repetitive diary tool calls (`12.2M` tokens over `13m 7s`) to exceed default token budgets and burn OpenRouter daily quota (`182 of 50`) without returning an answer.
