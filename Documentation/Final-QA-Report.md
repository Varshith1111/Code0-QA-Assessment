# Final QA Report — Code0 (`frigga.code0`) Practical Assessment

**Role:** Software Test Engineer Intern — Frigga Cloud Labs  
**Product:** Code0 (`CodeZero AI IDE`, VS Code Extension `frigga.code0` v2.3.2)  
**Test Environment Repository:** `https://github.com/expressjs/express` (`43fca52d28a422c8be48fd489cbd4f2d6152bab6`)  
**Date:** `2026-12-15`

---

## 1. Executive Summary

This assessment evaluated **Code0 (`CodeZero AI IDE`, `frigga.code0` v2.3.2)** across installation, authentication, repository indexing, code investigation, graph visualization, visual Git workflows, error handling, usability, reliability, and regression stability using `https://github.com/expressjs/express` strictly as the test codebase.

- **Total Test Cases Designed:** `35` across `15` categories
- **Executed Test Cases:** `35` (`100.0%` execution coverage)
- **Passed:** `30` (`85.7%` of executed; `90.9%` excluding external quota blocks)
- **Failed:** `3` (`TC-22` → **`BUG-003`**, `TC-23` → **`BUG-001`**, `TC-30` → **`BUG-002`**)
- **Blocked:** `2` (`TC-10`, `TC-34` — blocked by OpenRouter free-tier `50/50` daily request cap)
- **Not Executed:** `0` (all `35` test cases executed, including `TC-29` non-Git workspace verification)

Code0 performed strongly on repository comprehension, function edge-case analysis, cross-file tracing, module dependency visualization (`Graph`), visual Git tooling (`Git Tree` + `Inline Blame`), and restart persistence. Execution and independent source-code cross-checking surfaced **3 verified failures** (**`BUG-003`** runaway 125-tool / 12.2M-token loop on model switch, **`BUG-001`** inaccurate line/branch claims, and **`BUG-002`** Chat Markdown table horizontal overflow) plus 1 additional usability improvement (`UI-002`).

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
| **Executed Test Cases (`Pass + Fail + Blocked`)** | `35` (`100.0%`) |
| **Passed** | `30` |
| **Failed** | `3` (`TC-22`, `TC-23`, `TC-30`) |
| **Blocked** | `2` (`TC-10`, `TC-34`) |
| **Not Executed** | `0` |
| **Pass Rate (of Executed `30 / 35`)** | `85.7%` |
| **Pass Rate (Excluding Quota Blocks `30 / 33`)** | `90.9%` |

---

## 7. Scenario Coverage

*(Matches formula-calculated `Scenario Coverage Matrix` in [Code0-Test-Cases.xlsx](../Test-Cases/Code0-Test-Cases.xlsx) and [Scenario-Coverage-Matrix.md](../Test-Cases/Scenario-Coverage-Matrix.md))*

| Testing Category | Total | Executed | Passed | Failed | Blocked | Not Executed | Coverage % |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Installation and Configuration | 3 | 3 | 3 | 0 | 0 | 0 | 100.0% |
| Onboarding and Authentication | 3 | 3 | 3 | 0 | 0 | 0 | 100.0% |
| Repository Understanding | 2 | 2 | 2 | 0 | 0 | 0 | 100.0% |
| File Investigation | 2 | 2 | 1 | 0 | 1 | 0 | 100.0% |
| Function Investigation | 3 | 3 | 3 | 0 | 0 | 0 | 100.0% |
| Cross-file Investigation | 2 | 2 | 2 | 0 | 0 | 0 | 100.0% |
| Module Relationships | 3 | 3 | 3 | 0 | 0 | 0 | 100.0% |
| Dependency Investigation | 2 | 2 | 2 | 0 | 0 | 0 | 100.0% |
| Follow-up Questions | 2 | 2 | 1 | 1 | 0 | 0 | 100.0% |
| Response Accuracy | 2 | 2 | 1 | 1 | 0 | 0 | 100.0% |
| Response Consistency | 2 | 2 | 2 | 0 | 0 | 0 | 100.0% |
| Error Handling | 3 | 3 | 3 | 0 | 0 | 0 | 100.0% |
| Usability | 2 | 2 | 1 | 1 | 0 | 0 | 100.0% |
| Reliability | 2 | 2 | 2 | 0 | 0 | 0 | 100.0% |
| Regression Testing | 2 | 2 | 1 | 0 | 1 | 0 | 100.0% |
| **TOTAL** | **35** | **35** | **30** | **3** | **2** | **0** | **100.0%** |

---

## 8. Confirmed Defects

1. **`BUG-001` (High / P2 — `TC-23` Fail):** [Incorrect Source Code Line References and Code Explanation](../Bug-Reports/BUG-001-Incorrect-Source-Code-Line-References.md)
   - Claimed `lib/response.js` line `587` calls `req.accepts()` again (line `587` is actually `if (key) {`) and claimed lines `588–597` send `406` with `res.set('Content-Type', ...)` (line `588` only runs on matched types; `406` is handled via `next(createError(406, ...))` on lines `593–595`, while `obj.default` on line `590` and `.filter` on line `579` were omitted).
   - Cited `lib/utils.js` line `40` as `etag` import (`require('etag')` is on line `17`; line `40` is `exports.etag`).
2. **`BUG-002` (Medium / P2 — `TC-30` Fail):** [Markdown Table Horizontal Overflow in Code0 Chat UI](../Bug-Reports/BUG-002-Markdown-Table-Horizontal-Overflow.md)
   - Long Column 1 cells in Markdown tables do not wrap, pushing Column 2 (`Details` / `What would break`) completely off-screen behind a horizontal scrollbar (reproduced in `TC-08`, `TC-09`, and `TC-20`).
3. **`BUG-003` (High / P1 — `TC-22` Fail):** [Runaway Agent Tool-Call Loop After Switching Model](../Bug-Reports/BUG-003-Model-Switch-Runaway-Tool-Loop.md)
   - Switching `Model` mid-thread from `Auto (free)` to `ScaleDown: Toolcall - free` preserved thread history (`12,509 earlier entries`), then triggered an unguarded loop of internal note/memory tool calls (`125` tools, `12.2M` tokens, `13m 7s` — exceeding default `code0.agent.helperTokenBudget` of `2,000,000`), driving OpenRouter usage to `182 of 50` and returning no response.

---

## 9. Usability Observations

1. **`UI-001` (same underlying issue as `BUG-002`):** Chat Markdown table overflow hiding the answer column ([Usability-Improvements.md](../Bug-Reports/Usability-Improvements.md)).
2. **`UI-002` (Low / P3 — `TC-12`):** `CodeZero: Functions` displays three identical `index.js` cards under `GOES THROUGH` with no relative folder paths, and labels `request.js`/`response.js` as `ENTRY`.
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
| **`TC-10`** | `Blocked` | Blocked after OpenRouter reached its `50 of 50 free model requests used today` daily quota; retry uncommitted local change prompt once quota resets or with a new key. |
| **`TC-34`** | `Blocked` | Indexing check (`express: Up to date at 43fca52`) succeeded, while post-reindex Chat Q&A verification was blocked by OpenRouter `50/50` quota. |

*(All `35 / 35` test cases have now been executed — `0` cases remain `Not Executed`, with `TC-29` passing in `plain-test` across Restricted Mode, Chat fallback, `Git Tree`, and clean `Output -> CodeZero` logs.)*

---

## 12. Conclusion

Code0 (`frigga.code0 v2.3.2`) achieved **`30 / 35` Passes (`85.7%` executed pass rate; `90.9%` excluding external OpenRouter quota blocks)** across `expressjs/express` and non-Git workspace checks, including explicit anti-hallucination verification (`TC-24` refusing to invent behavior for `nonExistentQuantumBillingSync99`) and graceful non-Git workspace handling (`TC-29`). Its core strengths—repository indexing, `Graph`, `Git Tree` with Inline Blame, multi-turn context retention, cross-session consistency, and restart persistence—make it genuinely effective for navigating unfamiliar codebases.

Resolving **`BUG-003`** (enforcing runaway tool-loop / token guards across model switches), **`BUG-001`** (tightening line/branch grounding in explanations), and **`BUG-002` / `UI-001`** (wrapping Chat Markdown table cells), along with disambiguating duplicate filenames in `Functions` (`UI-002`), would materially improve developer trust, quota safety, and daily usability.
