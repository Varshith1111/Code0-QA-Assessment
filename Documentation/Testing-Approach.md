# Testing Approach — Code0 (`frigga.code0`) QA Assessment

**Assessment Role:** Software Test Engineer Intern — Frigga Cloud Labs  
**Product Under Test:** Code0 (`CodeZero AI IDE`, `frigga.code0` v2.3.2)  
**Test Environment Repository:** `https://github.com/expressjs/express` (Commit `43fca52d28a422c8be48fd489cbd4f2d6152bab6`)

---

## 1. Core Testing Principle

This QA effort strictly evaluates **the Code0 VS Code extension itself**, not the Express framework. Express serves solely as a clean, real-world multi-file JavaScript repository with clear module boundaries, runtime dependencies, Git commit history, and unit tests so Code0's claims can be verified objectively.

---

## 2. Testing Types Applied

1. **Installation & Configuration Testing:** Verified Marketplace metadata (`frigga.code0@2.3.2`, publisher `Frigga Labs`), Activity Bar integration (`Files`, `Settings`, `Session Usage`), and local repository indexing (`Code Zero: Add a Repository to Your Team's Graph`).
2. **Onboarding & Authentication Testing:** Verified Frigga account sign-in/sign-out (`https://ai.frigga.cloud` / `https://auth.frigga.cloud/api/v1/identity`), `Output -> CodeZero` auth diagnostics, and free OpenRouter provider integration (`OpenRouter • free` / `Auto (free)`).
3. **Black-Box Functional Testing:** Designed `35` manual test cases across `15` categories covering Repository Understanding, File Investigation, Function Investigation (`Chat` and `Functions` trace), Cross-file Investigation, Module Relationships (`Graph`), and Dependency Investigation.
4. **Independent Source-Code Verification:** Treated every AI-generated response as untrusted until verified directly against local Express source files (`package.json`, `Readme.md`, `index.js`, `lib/*.js`, `test/utils.js`) and `git grep`.
5. **Follow-up & Consistency Testing:** Tested implicit pronoun/reference resolution across consecutive turns (`TC-21`) and compared identical prompts across fresh sessions (`TC-25`) as well as rephrased queries (`TC-26`).
6. **Negative & Error-Handling Testing:** Verified empty prompt UI guards, ambiguous/typo input clarification (`TC-28`), disconnected provider errors (`TC-27`), and OpenRouter free-tier quota limit handling (`50/50`).
7. **Usability & Visual Inspection:** Evaluated Chat Markdown rendering, table layout/overflow, `Functions` label clarity, `Git Tree` search/diff rendering, and editor `Inline Blame` readability.
8. **Reliability & Regression Testing:** Verified session/auth/repo/history persistence across VS Code restart (`TC-32`), sequential multi-query stability (`Session Usage`, `TC-33`), and `Graph`/`Git Tree` responsiveness after switching Chat modes (`Auto` ↔ `Normal`, `TC-35`).

---

## 3. Defect Classification & Evidence Policy

- **Confirmed Functional Defects (`BUG-001`, `BUG-003`):** Broken runtime behavior (such as runaway tool-call loops) or factually incorrect source/line citations reproduced and proven against actual code.
- **Usability Issues & Improvements (`BUG-002 / UI-001`, `UI-002`):** UI rendering or layout friction observed directly in screenshots (such as Markdown table horizontal overflow in `TC-30` or unqualified duplicate `index.js` labels in `TC-12`), classified strictly as usability issues rather than functional defects.
- **Execution Completeness & Integrity:** All `35 / 35` planned test cases achieved verified Pass/Fail outcomes (`100.00%` execution coverage: `32` Pass, `3` Fail, `0` Blocked, `0` Not Executed). After OpenRouter's daily free-tier limit reset at `00:00 UTC`, both Day 1 blocked cases (`TC-10` working-tree diff detection and `TC-34` post-reindex regression) and non-Git folder handling (`TC-29` in `plain-test`) passed cleanly. Zero results were fabricated.
