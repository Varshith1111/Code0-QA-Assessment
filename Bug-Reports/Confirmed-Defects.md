# Confirmed Defects — Code0 (`frigga.code0`) QA Assessment

> **Current Count:** `2` Confirmed Defects (`BUG-001`, `BUG-003` — plus UI layout failure `BUG-002` / `UI-001` tracked in individual report)  
> **Individual Bug Reports:**
> - [BUG-001-Incorrect-Source-Code-Line-References.md](./BUG-001-Incorrect-Source-Code-Line-References.md) (`TC-23` — High / P2)
> - [BUG-002-Markdown-Table-Horizontal-Overflow.md](./BUG-002-Markdown-Table-Horizontal-Overflow.md) (`TC-30` — Medium / P2)
> - [BUG-003-Model-Switch-Runaway-Tool-Loop.md](./BUG-003-Model-Switch-Runaway-Tool-Loop.md) (`TC-22` — High / P1)

> **Policy:** Only defects directly reproduced in Code0 (`frigga.code0 v2.3.2`), independently verified against source code, and backed by screenshot evidence in `Evidence/Bug-Reproduction-Screenshots/` are logged below.

---

## Summary Table

| Bug ID | Bug Title | Severity | Priority | Reproducibility | Related TC | Status | Evidence |
| :--- | :--- | :---: | :---: | :--- | :---: | :---: | :--- |
| `BUG-001` | Inaccurate Line-Number & Control-Flow Citations in CodeZero Chat Responses | High | P2 | Observed across 2 queries (`res.format`, `etag`) | `TC-23`, `TC-19`, `TC-26` | Open | [BUG-001_Inaccurate_Line_Citation_res_format.png](../Evidence/Bug-Reproduction-Screenshots/BUG-001_Inaccurate_Line_Citation_res_format.png) |
| `BUG-003` | Runaway Agent Tool-Call Loop After Switching Model (`125` Tools / `12.2M` Tokens) | High | P1 | Observed on `ScaleDown: Toolcall - free` switch | `TC-22` | Open | [BUG-003_Model_Switch_Tool_Call_Loop.png](../Evidence/Bug-Reproduction-Screenshots/BUG-003_Model_Switch_Tool_Call_Loop.png) |

---

## Defect Entries

### [BUG-001] Inaccurate Line-Number & Control-Flow Citations in CodeZero Chat Responses

| Field | Details |
| :--- | :--- |
| **Bug ID** | `BUG-001` |
| **Bug Title** | Inaccurate Line-Number & Control-Flow Citations in CodeZero Chat Responses |
| **Classification** | `Confirmed Defect` |
| **Severity** | `High` |
| **Priority** | `P2` |
| **Reproducibility** | `Observed in 2 separate Chat investigations (TC-26 / TC-19)` |
| **Status** | `Open` |
| **Related Test Case** | `TC-23` (discovered while verifying `TC-26` and `TC-19`) |

**Description:**  
Although CodeZero frequently cites accurate line numbers (`TC-15`, `TC-20`, `TC-21`), it confidently misstated exact line numbers and branch behavior when explaining `res.format` (`lib/response.js`) and `etag` import location (`lib/utils.js`). Presenting fabricated branch actions alongside real line numbers creates false confidence when engineers rely on CodeZero during code investigation.

**Environment:**  
- OS: `Windows 11 Home Single Language (10.0.26300, 64-bit)`
- VS Code: `1.139.1`
- Code0 Extension: `frigga.code0 v2.3.2` (Build `50`)
- Git: `2.56.0.windows.4`
- AI Provider / Model: `OpenRouter — Auto (free)`
- Test Repository URL & Commit: `https://github.com/expressjs/express` @ `43fca52`

**Preconditions:**  
1. Signed in to CodeZero with OpenRouter (`Auto (free)`) connected and `express` open/indexed.

**Steps to Reproduce:**  
1. Open CodeZero **Chat** in `express`.
2. Ask: `"How does res.format negotiate Content-Type in Express and which helpers from lib/utils.js does it call?"` (Prompt 3, part 3).
3. Independently open `lib/response.js` lines `574–599` in VS Code and compare line-by-line.
4. Also ask where `etag` is imported in `lib/` (`TC-19`) and check `lib/utils.js` line `17` vs line `40`.

**Expected Result:**  
Every cited line number and control-flow description should match the exact code on those lines without inventing extra calls or attributing behavior to the wrong line.

**Actual Result:**  
1. **`lib/response.js` (`res.format`):**
   - CodeZero claimed: *"If `Accept` exists but nothing matches → calls `req.accepts()` again (line 587) just to populate `req.accepted` for the error message, then sends 406 Not Acceptable with `res.set('Content-Type', ...)` (lines 588–597)."*
   - Actual code: Line `587` is `if (key) {` (`req.accepts()` is never called a second time); `this.set('Content-Type', ...)` at line `588` only runs on a **match**, while unmatched requests check `else if (obj.default)` (line `590`, omitted by CodeZero) and pass `createError(406, { types: ... })` to `next(...)` (lines `593–595`). CodeZero also omitted `.filter(function (v) { return v !== 'default' })` (line `579`).
2. **`lib/utils.js` (`etag`):**
   - CodeZero claimed: *"`etag` — imported in `lib/utils.js` (line 40)"*.
   - Actual code: `var etag = require('etag');` is on **line `17`**, whereas line `40` is `exports.etag = createETagGenerator({ weak: false })`.

**Evidence:**  
- Screenshot (`res.format` mis-citation): [BUG-001_Inaccurate_Line_Citation_res_format.png](../Evidence/Bug-Reproduction-Screenshots/BUG-001_Inaccurate_Line_Citation_res_format.png)
- Screenshot (`etag` line 40 vs 17): [TC-20_Dependency_Impact.png](../Evidence/Repository-Exploration-Screenshots/TC-20_Dependency_Impact.png)
