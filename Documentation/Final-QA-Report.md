# Final QA Report — Code0 (`frigga.code0`) Practical Assessment

**Role:** Software Test Engineer Intern — Frigga Cloud Labs  
**Product:** Code0 (`CodeZero AI IDE`, VS Code Extension `frigga.code0` v2.3.2)  
**Test Environment Repository:** `https://github.com/expressjs/express` (`43fca52d28a422c8be48fd489cbd4f2d6152bab6`)  
**Date:** `2026-12-15`

---

## 1. Executive Summary

This assessment evaluated **Code0 (`CodeZero AI IDE`, `frigga.code0` v2.3.2)** across installation, authentication, repository indexing, code investigation, graph visualization, visual Git workflows, error handling, usability, reliability, and regression stability using `https://github.com/expressjs/express` strictly as the test codebase.

- **Total Test Cases Designed:** `35` across `15` categories
- **Executed with a Result (`Pass + Fail`):** `35` (**`100.00%`** execution coverage)
- **Passed:** `32` (`91.43%` of executed cases)
- **Failed:** `3` (`8.57%` of executed cases: `TC-22` → **`BUG-003`**, `TC-23` → **`BUG-001`**, plus Usability Issue `TC-30` → **`BUG-002 / UI-001`**)
- **Blocked (Counted Separately):** `0` (`0.00%` — both earlier OpenRouter `50/50` quota-blocked cases `TC-10` and `TC-34` passed after daily reset)
- **Not Executed:** `0` (all `35` test cases attempted, including `TC-29` non-Git workspace verification)

Code0 performed strongly on repository comprehension, function edge-case analysis, cross-file tracing, module dependency visualization (`Graph`), visual Git tooling (`Git Tree` + `Inline Blame`), and restart persistence. Execution and independent source-code cross-checking surfaced **2 Confirmed Functional Defects** (**`BUG-001`** inaccurate line/branch claims and **`BUG-003`** runaway 125-tool / 12.2M-token loop on model switch) and **2 Usability Issues / Improvements** (**`BUG-002 / UI-001`** Chat Markdown table horizontal overflow failing `TC-30`, and **`UI-002`** duplicate unqualified `index.js` labels).

---

## 2. Product Overview

- **Product Name:** Code0 (Marketplace Display Name: **CodeZero AI IDE**)
- **Extension ID:** `frigga.code0` (Publisher: **Frigga Labs** / Frigga Cloud Labs)
- **Marketplace URL:** https://marketplace.visualstudio.com/items?itemName=frigga.code0
- **Installed Version:** `2.3.2` (Build `50`, Commit `2ffa19d`, Built `2026-12-11`)
- **Key Features Evaluated:**
  - Repository indexing and organization workspace (`Files`, `Settings`, `Session Usage`)
  - Codebase investigation Chat (`OpenRouter • free`, modes `Auto` and `Normal`)
  - Request/feature flow visualizer (`CodeZero: Functions`)
  - Interactive module dependency graph (`CodeZero: Graph`)
  - Visual Git branch/commit explorer and editor inline blame (`CodeZero: Git Tree`, `Blame`)

---

## 3. Testing Objectives

1. Verify Marketplace installation, Frigga sign-in/sign-out, OpenRouter configuration, and local Git indexing.
2. Validate accuracy of Code0's explanations across repository structure, files, functions, cross-file calls, module relationships, and npm dependencies.
3. Evaluate follow-up context retention and cross-session answer consistency.
4. Assess error handling, UI/UX ergonomics, VS Code restart persistence, and feature regression stability.
5. Document reproducible bug reports and honest coverage metrics backed by genuine screenshot evidence.

---

## 4. Test Environment

| Component | Verified Value |
| :--- | :--- |
| **Operating System** | Microsoft Windows 11 Home Single Language, Version `10.0.26300` (DisplayVersion `26H2`, Build `26300.10253`, `64-bit`) |
| **Visual Studio Code** | `1.139.1` (Commit `04c0d99f4fb0d8afe6ce4f0c58e31e183ac3e4b1`, `x64`) |
| **Code0 Extension** | `frigga.code0` (`CodeZero AI IDE`), Version `2.3.2` (Build `50`), Enabled |
| **Git** | `git version 2.56.0.windows.4` |
| **Testing Repository** | `https://github.com/expressjs/express` (Commit `43fca52d28a422c8be48fd489cbd4f2d6152bab6`) |
| **Frigga Authentication** | `Authenticated` (`identity: signed in; organisation tier free`) |
| **AI Chat Provider** | `OpenRouter • free` (`Model: Auto (free)`); no local agent CLIs installed on `PATH` |

See [Environment-Setup.md](./Environment-Setup.md) for full setup and log details.

---

## 5. Testing Methodology

All testing followed manual black-box, exploratory, and regression QA practices detailed in [Testing-Approach.md](./Testing-Approach.md). Every Code0 answer was verified directly against `express` source files (`package.json`, `Readme.md`, `index.js`, `lib/*.js`, `test/utils.js`) and `git grep`, and every executed row in [Code0-Test-Cases.xlsx](../Test-Cases/Code0-Test-Cases.xlsx) maps to real `.png` screenshots under [Evidence/](../Evidence/README.md).

---

## 6. Test Execution Summary

| Metric | Verified Value |
| :--- | :---: |
| **Total Test Cases** | `35` |
| **Executed with Result (`Pass + Fail`)** | `35` (`100.00%`) |
| **Passed** | `32` |
| **Failed** | `3` (`TC-22`, `TC-23`, `TC-30`) |
| **Blocked (Counted Separately)** | `0` (`0.00%` of total) |
| **Not Executed** | `0` |
| **Pass Rate (`32 / 35` Executed)** | `91.43%` |
| **Fail Rate (`3 / 35` Executed)** | `8.57%` |

---

## 7. Scenario Coverage

*(Matches formula-calculated `Scenario Coverage Matrix` in [Code0-Test-Cases.xlsx](../Test-Cases/Code0-Test-Cases.xlsx) and [Scenario-Coverage-Matrix.md](../Test-Cases/Scenario-Coverage-Matrix.md))*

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

1. **`BUG-001` (High / P2 — `TC-23` Fail — Confirmed Functional Defect):** [Incorrect Source Code Line References and Code Explanation](../Bug-Reports/BUG-001-Incorrect-Source-Code-Line-References.md)
   - Claimed `lib/response.js` line `587` calls `req.accepts()` again (line `587` is actually `if (key) {`) and claimed lines `588–597` send `406` with `res.set('Content-Type', ...)` (line `588` only runs on matched types; `406` is handled via `next(createError(406, ...))` on lines `593–595`, while `obj.default` on line `590` and `.filter` on line `579` were omitted).
   - Cited `lib/utils.js` line `40` as `etag` import (`require('etag')` is on line `17`; line `40` is `exports.etag`).
2. **`BUG-003` (High / P1 — `TC-22` Fail — Confirmed Functional Defect):** [Runaway Agent Tool-Call Loop After Switching Model](../Bug-Reports/BUG-003-Model-Switch-Runaway-Tool-Loop.md)
   - Switching `Model` mid-thread from `Auto (free)` to `ScaleDown: Toolcall - free` preserved thread history (`12,509 earlier entries`), then triggered an unguarded loop of internal note/memory tool calls (`125` tools, `12.2M` tokens, `13m 7s` — exceeding default `code0.agent.helperTokenBudget` of `2,000,000`), driving OpenRouter usage to `182 of 50` and returning no response.

*(Note: `BUG-002 / UI-001` from `TC-30` is classified below under **Usability Observations** rather than as a functional logic defect.)*

---

## 9. Usability Observations

1. **`BUG-002 / UI-001` (Medium / P2 — `TC-30` Fail — Usability Issue):** [Markdown Table Horizontal Overflow in Code0 Chat UI](../Bug-Reports/BUG-002-Markdown-Table-Horizontal-Overflow.md) & [Usability-Improvements.md](../Bug-Reports/Usability-Improvements.md)
   - Long Column 1 cells in Markdown tables do not wrap, pushing Column 2 (`Details` / `What would break`) off-screen behind a horizontal scrollbar (reproduced in `TC-08`, `TC-09`, and `TC-20`). Classified as a UI layout usability issue because semantic content remains accurate when scrolled horizontally.
2. **`UI-002` (Low / P3 — `TC-12` — Usability Observation):** `CodeZero: Functions` displays three identical `index.js` cards under `GOES THROUGH` with no relative folder paths, and labels `request.js`/`response.js` as `ENTRY`.
3. **Additional Operational Observations:**
   - The `Add repositories to your team's graph` dialog opened inside previously visited subfolders (`.github/workflows`, `lib`) rather than defaulting to the workspace root.
   - `Output -> CodeZero` logged repeated `probe FAILED ... Native CLI binary for win32-x64 not found` (`@anthropic-ai/claude-agent-sdk`) and `discovery: search stopped early — read 4000 directories` warnings while operating on OpenRouter.

---

## 10. Code0 Usage Reflection

All five reflection investigations are documented with exact prompts, expected vs. actual outputs, independent source checks, and QA observations in [Code0-Usage-Reflection.md](./Code0-Usage-Reflection.md):
1. **Repository Structure (`TC-07`, `TC-08`):** Accurate overview, directory map, and `index.js` entry point.
2. **Function Investigation (`TC-11`, `TC-13`):** Accurate breakdown of `normalizeType` / `acceptParams` and all 6 edge cases (`lib/utils.js` lines `61–120`).
3. **Cross-file Investigation (`TC-14`, `TC-15`):** Exact `index.js` → `createApplication()` → `app.init()` flow and exact line references for `normalizeType` in `lib/response.js` and `test/utils.js`.
4. **Dependency Investigation (`TC-19`, `TC-20`):** Thorough `router` removal impact across `lib/express.js` and `lib/application.js` (with `etag` line `17` vs `40` minor slip noted).
5. **Follow-up Questions & Consistency (`TC-21`, `TC-22`, `TC-25`, `TC-26`):** Accurate follow-up pronoun resolution (`etag`, `compileETag` TypeError), consistent dual fresh-session architecture answers (`TC-25`), consistent helper citations in `res.format` (`TC-26` alongside `BUG-001`), and preserved thread history on mid-conversation model switch (`TC-22`) marred by `BUG-003` (`125` runaway note-tool calls).

---

## 11. Blocked and Pending Tests

| Test Case ID | Status | Reason / Next Action |
| :--- | :---: | :--- |
| *None* | `—` | All `35 / 35` test cases have been executed (`0` Blocked, `0` Not Executed). Day 1 OpenRouter `50/50` quota blocks (`TC-10` working-tree diff check and `TC-34` regression Q&A) were both re-executed and passed cleanly after the UTC midnight quota reset. |

*(Coverage stands at `35 / 35 = 100.00%` across all `15` test categories.)*

---

## 12. Conclusion

Code0 (`frigga.code0 v2.3.2`) achieved **`100.00%` execution coverage (`35 / 35` executed with verified Pass/Fail results; `0` blocked, `0` not executed)** and a **`91.43%` pass rate (`32 / 35` executed)** across `expressjs/express` and non-Git workspace checks, including live uncommitted diff detection (`TC-10`), explicit anti-hallucination verification (`TC-24` refusing to invent behavior for `nonExistentQuantumBillingSync99`), graceful non-Git workspace handling (`TC-29`), and clean post-reindex regression (`TC-34`). Its core strengths—repository indexing, `Graph`, `Git Tree` with Inline Blame, multi-turn context retention, cross-session consistency, and restart persistence—make it genuinely effective for navigating unfamiliar codebases.

Resolving the functional defects (**`BUG-003`** runaway tool-loop/token guard on model switches and **`BUG-001`** line/branch grounding in explanations) alongside the usability issues (**`BUG-002 / UI-001`** Chat Markdown table wrapping and **`UI-002`** `Functions` path disambiguation) would materially improve developer trust, quota safety, and daily usability.
