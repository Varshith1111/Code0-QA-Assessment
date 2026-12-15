# Scenario Coverage Matrix — Code0 (`frigga.code0`) QA Assessment

> **Source Workbook:** [Code0-Test-Cases.xlsx](./Code0-Test-Cases.xlsx) (Worksheet: **`Scenario Coverage Matrix`**)  
> **Execution Status:** **Completed Within Session Scope — `33 / 35` Executed (`94.3%` Coverage)** (`28` Passed, `2` Failed, `3` Blocked by External OpenRouter `50/50` Daily Limit, `2` Not Executed)

---

## 1. Coverage Summary by Testing Category

In [Code0-Test-Cases.xlsx](./Code0-Test-Cases.xlsx), every metric below is dynamically calculated from the **`Test Cases`** worksheet using Excel formulas (`COUNTIF`, `COUNTIFS`, `SUM`, and `IFERROR`).

| Testing Category | Total Test Cases | Executed Test Cases | Passed Test Cases | Failed Test Cases | Blocked Test Cases | Coverage Percentage |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Installation and Configuration | 3 | 3 | 3 | 0 | 0 | 100.0% |
| Onboarding and Authentication | 3 | 3 | 3 | 0 | 0 | 100.0% |
| Repository Understanding | 2 | 2 | 2 | 0 | 0 | 100.0% |
| File Investigation | 2 | 2 | 1 | 0 | 1 | 100.0% |
| Function Investigation | 3 | 3 | 3 | 0 | 0 | 100.0% |
| Cross-file Investigation | 2 | 2 | 2 | 0 | 0 | 100.0% |
| Module Relationships | 3 | 3 | 3 | 0 | 0 | 100.0% |
| Dependency Investigation | 2 | 2 | 2 | 0 | 0 | 100.0% |
| Follow-up Questions | 2 | 2 | 1 | 0 | 1 | 100.0% |
| Response Accuracy | 2 | 1 | 0 | 1 | 0 | 50.0% |
| Response Consistency | 2 | 2 | 2 | 0 | 0 | 100.0% |
| Error Handling | 3 | 2 | 2 | 0 | 0 | 66.7% |
| Usability | 2 | 2 | 1 | 1 | 0 | 100.0% |
| Reliability | 2 | 2 | 2 | 0 | 0 | 100.0% |
| Regression Testing | 2 | 2 | 1 | 0 | 1 | 100.0% |
| **TOTAL** | **35** | **33** | **28** | **2** | **3** | **94.3%** |

---

## 2. Additional Execution KPIs

- **Not Executed Test Cases:** `2` (`TC-24`, `TC-29`)
- **Pass Rate (Passed / Executed `28 / 33`):** `84.8%`
- **Pass Rate Excluding External Quota Blocks (`28 / 30`):** `93.3%`
- **Fail Rate (Failed / Executed `2 / 33`):** `6.1%` (`TC-23`, `TC-30`)
- **Blocked Rate (Blocked / Executed `3 / 33`):** `9.1%` (`TC-10`, `TC-22`, `TC-34` — OpenRouter `50/50` daily free-tier limit)

---

## 3. Excel Formulas Used in the Workbook

- **Total Test Cases (`B4`):** `=COUNTIF('Test Cases'!$B$2:$B$36, A4)`
- **Executed Test Cases (`C4`):** `=D4+E4+F4`
- **Passed Test Cases (`D4`):** `=COUNTIFS('Test Cases'!$B$2:$B$36, A4, 'Test Cases'!$I$2:$I$36, "Pass")`
- **Failed Test Cases (`E4`):** `=COUNTIFS('Test Cases'!$B$2:$B$36, A4, 'Test Cases'!$I$2:$I$36, "Fail")`
- **Blocked Test Cases (`F4`):** `=COUNTIFS('Test Cases'!$B$2:$B$36, A4, 'Test Cases'!$I$2:$I$36, "Blocked")`
- **Coverage Percentage (`G4`):** `=IFERROR(C4/B4, 0)` (formatted as `0.0%`)
- **Total Row (`B19:F19`):** `=SUM(B4:B18)` ... `=SUM(F4:F18)`, with overall coverage `=IFERROR(C19/B19, 0)`
