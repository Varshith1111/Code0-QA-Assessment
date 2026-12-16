# BUG-001: Incorrect Source Code Line References and Code Explanation

| Field | Details |
| :--- | :--- |
| **Bug ID** | `BUG-001` |
| **Bug Title** | Incorrect Source Code Line References and Code Explanation |
| **Classification** | `Confirmed Functional Defect` |
| **Related Test Case** | `TC-23` (Response Accuracy — also observed in `TC-19` and `TC-26`) |
| **Severity** | `High` |
| **Priority** | `P2` |
| **Reproducibility** | `Observed across two separate repository queries (res.format and etag)` |
| **Status** | `Open` |

---

## Description

While CodeZero (`frigga.code0`) correctly locates many symbols and line numbers, independent source verification showed that it can fabricate control-flow statements and attribute behavior to incorrect line numbers inside `lib/response.js` and `lib/utils.js`. Presenting plausible-sounding explanations alongside wrong line numbers misleads developers relying on Code0 for accurate codebase investigation.

---

## Environment

- **Operating System:** Microsoft Windows 11 Home Single Language (`10.0.26300`, DisplayVersion `26H2`, Build `26300.10253`, `64-bit`)
- **Visual Studio Code:** `1.139.1` (`04c0d99f4fb0d8afe6ce4f0c58e31e183ac3e4b1`, `x64`)
- **Code0 Extension:** `frigga.code0` (`CodeZero AI IDE`), Version `2.3.2` (Build `50`)
- **Git:** `git version 2.56.0.windows.4`
- **AI Provider / Model:** `OpenRouter — Auto (free)`
- **Testing Repository:** `https://github.com/expressjs/express` (Commit `43fca52d28a422c8be48fd489cbd4f2d6152bab6`)

---

## Preconditions

1. User is signed in to CodeZero with OpenRouter (`Auto (free)`) connected.
2. `expressjs/express` is cloned locally, opened in VS Code, and indexed (`express: Up to date at 43fca52`).

---

## Steps to Reproduce

1. Open **CodeZero Chat** in the indexed `express` repository.
2. Submit a query investigating `res.format` and its helpers:
   `"How does res.format negotiate Content-Type in Express and which helpers from lib/utils.js does it call?"`
3. Open `lib/response.js` (lines `574–599`) in VS Code and verify every line number and control-flow claim.
4. Also submit a dependency query asking where `etag` is imported in `lib/`, then open `lib/utils.js` (lines `15–55`) in VS Code.

---

## Expected Result

Every cited line number and control-flow statement returned by CodeZero should match the exact source code at those line numbers without inventing extra calls or attributing exports as imports.

---

## Actual Result

1. **Inaccurate Line-Number & Branch Claims in `lib/response.js` (`res.format`):**
   - **What CodeZero claimed:**
     - Snippet omitted `.filter(function (v) { return v !== 'default' })` when listing `var keys = Object.keys(obj);`.
     - Claimed: *"If `Accept` exists but nothing matches → calls `req.accepts()` again (line 587) just to populate `req.accepted` for the error message, then sends 406 Not Acceptable with `res.set('Content-Type', ...)` (lines 588–597)."*
   - **What `lib/response.js` actually contains:**
     - Line `579`: `.filter(function (v) { return v !== 'default' })`
     - Line `582`: Single `req.accepts(keys)` call (never called again at line `587`).
     - Line `587`: `if (key) {` — matched branch only.
     - Line `588`: `this.set('Content-Type', normalizeType(key).value);` — executes **only** when a match exists, **not** on 406.
     - Lines `590–591`: `else if (obj.default)` fallback (omitted by CodeZero).
     - Lines `593–595`: `next(createError(406, { types: normalizeTypes(keys).map(...) }))` handles the 406 error.
2. **Inaccurate Import Line Citation in `lib/utils.js` (`etag`):**
   - **What CodeZero claimed:** *"`etag` — imported in `lib/utils.js` (line 40) and exported as `exports.etag` / `exports.wetag`."*
   - **What `lib/utils.js` actually contains:** `var etag = require('etag');` is on **line `17`**, whereas line `40` is `exports.etag = createETagGenerator({ weak: false })`.

---

## Evidence

- `res.format` inaccurate line & branch citation: [BUG-001_Inaccurate_Line_Citation_res_format.png](../Evidence/Bug-Reproduction-Screenshots/BUG-001_Inaccurate_Line_Citation_res_format.png)
- `TC-23` test evidence: [TC-23_Citation_Accuracy.png](../Evidence/Functional-Testing-Screenshots/TC-23_Citation_Accuracy.png)
- `etag` line `40` citation screenshot: [TC-20_Dependency_Impact.png](../Evidence/Repository-Exploration-Screenshots/TC-20_Dependency_Impact.png)
