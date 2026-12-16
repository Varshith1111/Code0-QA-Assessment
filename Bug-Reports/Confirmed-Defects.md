# Confirmed Defects — Code0 (`frigga.code0`) QA Assessment

> **Current Count:** `2` Confirmed Functional Defects (`BUG-001`, `BUG-003`)  
> *(Note: `BUG-002 / UI-001` from `TC-30` is classified as a UI layout / **Usability Issue** rather than a confirmed functional defect — see [BUG-002-Markdown-Table-Horizontal-Overflow.md](./BUG-002-Markdown-Table-Horizontal-Overflow.md) and [Usability-Improvements.md](./Usability-Improvements.md).)*  
> **Individual Defect & Issue Reports:**
> - [BUG-001-Incorrect-Source-Code-Line-References.md](./BUG-001-Incorrect-Source-Code-Line-References.md) (`TC-23` — Confirmed Functional Defect, High / P2)
> - [BUG-002-Markdown-Table-Horizontal-Overflow.md](./BUG-002-Markdown-Table-Horizontal-Overflow.md) (`TC-30` — Usability Issue `UI-001`, Medium / P2)
> - [BUG-003-Model-Switch-Runaway-Tool-Loop.md](./BUG-003-Model-Switch-Runaway-Tool-Loop.md) (`TC-22` — Confirmed Functional Defect, High / P1)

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

---

### [BUG-003] Runaway Agent Tool-Call Loop After Switching Model

| Field | Details |
| :--- | :--- |
| **Bug ID** | `BUG-003` |
| **Bug Title** | Runaway Agent Tool-Call Loop After Switching Model (`125` Tools / `12.2M` Tokens / `13m 7s`) |
| **Classification** | `Confirmed Functional Defect` |
| **Severity** | `High` |
| **Priority** | `P1` |
| **Reproducibility** | `Observed when switching Model from Auto (free) to ScaleDown: Toolcall - free on active thread` |
| **Status** | `Open` |
| **Related Test Case** | `TC-22` (Mid-Conversation Provider / Model Switching) |

**Description:**  
When switching the model picker mid-conversation from `Auto (free)` to `ScaleDown: Toolcall - free` on an active CodeZero Chat thread, the extension retained existing history (`12,509 earlier entries`), but the agent entered an unguarded runaway loop of internal note/memory tool calls without returning an answer.

**Environment:**  
- OS: `Windows 11 Home Single Language (10.0.26300, 64-bit)`
- VS Code: `1.139.1`
- Code0 Extension: `frigga.code0 v2.3.2` (Build `50`)
- Git: `2.56.0.windows.4`
- AI Provider / Model: `OpenRouter` → switched from `Auto (free)` to `ScaleDown: Toolcall - free`
- Test Repository URL & Commit: `https://github.com/expressjs/express` @ `43fca52`

**Preconditions:**  
1. Active CodeZero Chat thread (`Explain Express framework purpose`) with completed turns.
2. OpenRouter connected in CodeZero Chat (`Normal` mode, Agent `Code-Zero`).

**Steps to Reproduce:**  
1. Open an active CodeZero Chat thread containing completed turns.
2. Switch the bottom **`Model`** dropdown from `Auto (free)` to `ScaleDown: Toolcall - free`.
3. Submit a follow-up prompt in the same thread and observe execution telemetry.

**Expected Result:**  
CodeZero should switch models cleanly, respect agent loop/token limits (`code0.agent.helperTokenBudget` default `2,000,000`), and return a grounded answer.

**Actual Result:**  
CodeZero executed **`125` repetitive diary/note tool calls** (`Made a note for later`, `Reviewed past notes`, `Recalled notes on user prefers concise single-sentence summaries`), running **`13m 7s`**, consuming **`12.2M tokens`**, pushing daily OpenRouter requests to **`182 of 50`** (`Session Usage: 768k`), and ending with zero response.

**Evidence:**  
- Screenshot (`13m 7s · 12.2M tokens · 125 tools`): [BUG-003_Model_Switch_Tool_Call_Loop.png](../Evidence/Bug-Reproduction-Screenshots/BUG-003_Model_Switch_Tool_Call_Loop.png)
- Related TC Screenshot: [TC-22_Model_Switch_Tool_Loop.png](../Evidence/Functional-Testing-Screenshots/TC-22_Model_Switch_Tool_Loop.png)
