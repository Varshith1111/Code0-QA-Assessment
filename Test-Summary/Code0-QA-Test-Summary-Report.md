# Code0 VS Code Extension — Final QA Test Summary Report

**Assessment Role:** Software Test Engineer Intern — Frigga Cloud Labs  
**Report Status:** **Completed (`35 / 35` Executed with Result — `100.00%` Coverage; `0` Blocked)**  
**Last Updated:** `2026-12-15`  
**Important Note:** Every metric, finding, defect, and observation below is strictly grounded in verified VS Code execution screenshots, source code cross-checks, and extension logs captured on `2026-12-15`.

---

## 1. Executive Summary

This practical QA assessment evaluated **Code0 (`CodeZero AI IDE`, `frigga.code0` v2.3.2)**, a Visual Studio Code extension developed by **Frigga Labs / Frigga Cloud Labs**, using the public GitHub repository `https://github.com/expressjs/express` (`43fca52d28a422c8be48fd489cbd4f2d6152bab6`) strictly as the testing environment.

Out of **`35`** designed manual test cases spanning **`15`** QA categories:
- **`35` Test Cases Executed with Result (`100.00%` Coverage = `Pass + Fail` / `35`):**
  - **`32` Passed** (`91.43%` of executed cases)
  - **`3` Failed** (`8.57%` of executed cases: `TC-22` → `BUG-003`; `TC-23` → `BUG-001`; plus Usability Issue `TC-30` → `BUG-002 / UI-001`)
  - **`0` Blocked (Counted Separately)** (`0.00%` — both Day 1 OpenRouter `50/50` quota-blocked cases `TC-10` and `TC-34` passed after daily quota reset)
  - **`0` Not Executed** (`TC-29` non-Git workspace handling passed cleanly in `plain-test`)
- **Key Takeaways:** Installation, Frigga sign-in/sign-out, OpenRouter integration, local repository indexing, Graph (`32 nodes · 33 edges`), Git Tree (`25 branches`, search, commit diffs, inline blame), multi-turn follow-up resolution, cross-session consistency, anti-hallucination verification (`TC-24`), and VS Code restart persistence all worked reliably. QA verification uncovered **`2` Confirmed Functional Defects (`BUG-001`, `BUG-003`)** and **`2` Usability Issues / Improvements (`BUG-002 / UI-001`, `UI-002`)**.

---

## 2. Product Overview

- **Product:** Code0 (Marketplace Display Name: **CodeZero AI IDE**)
- **Extension Identifier:** `frigga.code0`
- **Publisher:** Frigga Labs (`frigga`) — Frigga Cloud Labs
- **Marketplace URL:** https://marketplace.visualstudio.com/items?itemName=frigga.code0
- **Installed Build:** Version `2.3.2`, Build `50`, Commit `2ffa19d` (`2026-12-11`)
- **Core Capabilities Tested:**
  - Extension Marketplace installation, Frigga account auth, and OpenRouter free-tier provider connection
  - Local Git repository discovery and organization graph indexing (`Files`, `Code Zero: Add a Repository to Your Team's Graph`)
  - Context-aware repository chat (`CodeZero: Chat`) with modes (`Auto`, `Normal`) and `Session Usage` tracking
  - Feature/function request flow trace (`CodeZero: Functions`)
  - Interactive module dependency graph (`CodeZero: Graph`)
  - Built-in visual Git client (`CodeZero: Git Tree` with branch view, commit search, file diff, and editor Inline Blame)

---

## 3. Testing Objectives

1. Validate installation, enablement, Frigga authentication, AI provider setup, and local repository indexing.
2. Evaluate accuracy across repository structure, single-file, function, cross-file, module relationship, and dependency investigations.
3. Verify multi-turn follow-up retention and cross-session response consistency.
4. Test error handling, UI/UX usability, reload persistence, and regression stability after mode/navigation changes.
5. Classify and document only directly reproduced defects, usability improvements, and environment limitations with verified evidence.

---

## 4. Test Environment

| Component | Verified Value / Status |
| :--- | :--- |
| **Operating System** | Microsoft Windows 11 Home Single Language, Version `10.0.26300` (DisplayVersion `26H2`, Build `26300.10253`, `64-bit`) |
| **Visual Studio Code** | `1.139.1` (Commit `04c0d99f4fb0d8afe6ce4f0c58e31e183ac3e4b1`, `x64`) |
| **Code0 Extension** | `frigga.code0` (`CodeZero AI IDE`), Version `2.3.2` (Build `50`), Enabled |
| **Git** | `git version 2.56.0.windows.4` |
| **Testing Repository URL** | `https://github.com/expressjs/express` (Commit `43fca52d28a422c8be48fd489cbd4f2d6152bab6`) |
| **Authentication Status** | `Authenticated` (`identity: signed in; organisation tier free` verified in `Output -> CodeZero` & logs) |
| **AI Chat Provider** | `OpenRouter • free` (`Model: Auto (free)`) — Connected; reached `50/50` daily free-request cap during late testing |

Full details: [Environment-Setup.md](../Documentation/Environment-Setup.md).

---

## 5. Testing Methodology

- **Test Design:** Manual functional testing, exploratory testing, negative/error-handling testing, usability inspection, reliability checking, and regression verification across `15` categories (`35` test cases).
- **Independent Verification Standard:** Every Code0 response was checked directly against actual Express source files (`package.json`, `Readme.md`, `index.js`, `lib/express.js`, `lib/utils.js`, `lib/application.js`, `lib/response.js`, `test/utils.js`) and `git grep`.
- **Evidence & Defect Policy:** Every executed row (`Pass`, `Fail`, `Blocked`) in [Code0-Test-Cases.xlsx](../Test-Cases/Code0-Test-Cases.xlsx) links to genuine `.png` screenshots stored in `Evidence/` (personal email screenshots intentionally excluded for privacy).

---

## 6. Test Execution Summary

*(Mirrors [Scenario-Coverage-Matrix.md](../Test-Cases/Scenario-Coverage-Matrix.md) and [Code0-Test-Cases.xlsx](../Test-Cases/Code0-Test-Cases.xlsx))*

| Metric | Verified Value |
| :--- | :---: |
| **Total Test Cases Prepared** | `35` |
| **Executed with Result (`Pass + Fail`)** | `35` |
| **Passed** | `32` |
| **Failed** | `3` (`TC-22`, `TC-23`, `TC-30`) |
| **Blocked (Counted Separately)** | `0` (`0.00%` of total) |
| **Not Executed** | `0` |
| **Overall Execution Coverage (`35 / 35`)** | `100.00%` |
| **Pass Rate (`32 / 35` Executed)** | `91.43%` |
| **Fail Rate (`3 / 35` Executed)** | `8.57%` |

---

## 7. Test Results

| Testing Category | Total | Executed (Pass + Fail) | Passed | Failed | Blocked | Not Executed | Coverage % |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Installation and Configuration | 3 | 3 | 3 | 0 | 0 | 0 | 100.00% |
| Onboarding and Authentication | 3 | 3 | 3 | 0 | 0 | 0 | 100.00% |
| Repository Understanding | 2 | 2 | 2 | 0 | 0 | 0 | 100.00% |
| File Investigation | 2 | 2 | 2 | 0 | 0 | 0 | 100.00% |
| Function Investigation | 3 | 3 | 3 | 0 | 0 | 0 | 100.00% |
| Cross-file Investigation | 2 | 2 | 2 | 0 | 0 | 0 | 100.00% |
| Module Relationships | 3 | 3 | 3 | 0 | 0 | 0 | 100.00% |
| Dependency Investigation | 2 | 2 | 2 | 0 | 0 | 0 | 100.00% |
| Follow-up Questions | 2 | 2 | 1 | 1 | 0 | 0 | 100.00% |
| Response Accuracy | 2 | 2 | 1 | 1 | 0 | 0 | 100.00% |
| Response Consistency | 2 | 2 | 2 | 0 | 0 | 0 | 100.00% |
| Error Handling | 3 | 3 | 3 | 0 | 0 | 0 | 100.00% |
| Usability | 2 | 2 | 1 | 1 | 0 | 0 | 100.00% |
| Reliability | 2 | 2 | 2 | 0 | 0 | 0 | 100.00% |
| Regression Testing | 2 | 2 | 2 | 0 | 0 | 0 | 100.00% |
| **TOTAL** | **35** | **35** | **32** | **3** | **0** | **0** | **100.00%** |

---

## 8. Confirmed Defects

- **`BUG-001` (High / P2 — Failed `TC-23`):** Inaccurate line-number and control-flow citations in CodeZero Chat responses (see [Confirmed-Defects.md](../Bug-Reports/Confirmed-Defects.md) and [BUG-001-Incorrect-Source-Code-Line-References.md](../Bug-Reports/BUG-001-Incorrect-Source-Code-Line-References.md)).
  - In `lib/response.js` (`res.format`), CodeZero claimed line `587` calls `req.accepts()` again (line `587` is `if (key) {`) and claimed lines `588–597` send `406` via `res.set('Content-Type', ...)` (actually `next(createError(406, ...))` on lines `593–595`, omitting `obj.default` on line `590` and `.filter` on line `579`).
  - In `lib/utils.js`, CodeZero cited `line 40` as where `etag` is imported (`require('etag')` is on `line 17`; `line 40` is `exports.etag`).
- **`BUG-003` (High / P1 — Failed `TC-22`):** Runaway agent tool-call loop after switching `Model` mid-thread from `Auto (free)` to `ScaleDown: Toolcall - free` (see [BUG-003-Model-Switch-Runaway-Tool-Loop.md](../Bug-Reports/BUG-003-Model-Switch-Runaway-Tool-Loop.md)).
  - Retained thread context (`12,509 earlier entries`), then executed **`125` note/memory tool calls** (`13m 7s`, **`12.2M tokens`** — exceeding `code0.agent.helperTokenBudget` `2,000,000`), drove OpenRouter requests to `182 of 50`, and ended without returning an answer.

---

## 9. Usability Observations

Logged with screenshots in [Usability-Improvements.md](../Bug-Reports/Usability-Improvements.md):
1. **`BUG-002 / UI-001` (Medium / P2 — Failed `TC-30` — Usability Issue):** Markdown tables inside CodeZero Chat do not wrap long Column 1 cells, causing horizontal overflow that hides Column 2 (`Details` / `What would break`) off-screen (reproduced across `TC-08`, `TC-09`, and `TC-20`). Classified as a UI layout usability issue rather than a functional defect ([BUG-002-Markdown-Table-Horizontal-Overflow.md](../Bug-Reports/BUG-002-Markdown-Table-Horizontal-Overflow.md)).
2. **`UI-002` (Low / P3 — `TC-12` Observation):** `CodeZero: Functions` trace view renders three identical `index.js` boxes under `GOES THROUGH` without folder path labels to distinguish them, and classifies `request.js`/`response.js` under `ENTRY`.
3. **Additional Operational Observations:**
   - Folder picker in `Add repositories to your team's graph` remembered deep subfolders (`.github/workflows`, `lib`) rather than defaulting cleanly to the active workspace root.
   - `Output -> CodeZero` repeatedly logged `discovery: search stopped early — read 4000 directories` and `probe FAILED ... Native CLI binary for win32-x64 not found` for `@anthropic-ai/claude-agent-sdk` even when OpenRouter was the active provider.

---

## 10. Code0 Usage Reflection

All five reflection sections in [Code0-Usage-Reflection.md](../Documentation/Code0-Usage-Reflection.md) (`Repository Structure`, `Function Investigation`, `Cross-file Investigation`, `Dependency Investigation`, and `Follow-up Questions & Consistency`) were executed and independently verified against `express` source files (`package.json`, `Readme.md`, `index.js`, `lib/express.js`, `lib/utils.js`, `lib/application.js`, `lib/response.js`, `test/utils.js`).

---

## 11. Limitations

1. **OpenRouter Free-Tier Daily Quota (`50/50`):** CodeZero agent turns execute multiple tool calls per prompt, exhausting the 50-request free daily allowance during Day 1 testing. After the UTC midnight quota reset, both **`TC-34`** and **`TC-10`** were executed and passed cleanly (`0` tests remain blocked).
2. **Not Executed Cases (`0 / 35`):** Every planned test case has now been executed; `TC-29` passed after verifying `Restricted Mode` safety and non-Git workspace fallback (`express` context + clean `Output -> CodeZero` logs) inside `plain-test`.
3. **External CLI Agents Absent:** None of `claude`, `codex`, `copilot`, or `cursor-agent` are installed on this Windows 11 machine (`10.0.26300`), so CLI-backed agent workflows were not tested.

---

## 12. Conclusion

Across `35` executed test cases with verified Pass/Fail results (`100.00%` execution coverage; `0` blocked, `0` not executed) on **Code0 (`frigga.code0 v2.3.2`)** against `expressjs/express` and a non-Git workspace, **`32` test cases passed (`91.43%` pass rate)**—demonstrating strong codebase comprehension (`normalizeType` edge cases, `index.js` → `createApplication` → `app.init` traces, `router` removal blast radius, live working-tree diff detection in `TC-10`, and explicit anti-hallucination refusal on `nonExistentQuantumBillingSync99`), graceful non-Git fallback (`TC-29`), clean regression stability (`TC-34`), visual tooling (`Graph`, `Git Tree`, Inline Blame, `Session Usage`), solid multi-turn/cross-session consistency, and reliable state persistence across VS Code restarts.

At the same time, QA verification identified **2 Confirmed Functional Defects (`BUG-001` — inaccurate line/branch claims; `BUG-003` — runaway `125`-tool / `12.2M`-token loop after model switch)** and **2 Usability Issues / Improvements (`BUG-002 / UI-001` — Markdown table overflow hiding answers; `UI-002` — duplicate unqualified `index.js` labels)**, showing clear, high-value areas for product improvement before broader release.
