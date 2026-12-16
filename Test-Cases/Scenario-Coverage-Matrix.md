# Scenario Coverage Matrix — Code0 (`frigga.code0`) QA Assessment

> **Source Workbook:** [Code0-Test-Cases.xlsx](./Code0-Test-Cases.xlsx) (Worksheet: **`Scenario Coverage Matrix`**)  
> **Execution Status:** **`35 / 35` Executed with Result (`100.00%` Coverage)** (`32` Passed, `3` Failed, `0` Blocked, `0` Not Executed)

---

## 1. Coverage Summary by Testing Category

In [Code0-Test-Cases.xlsx](./Code0-Test-Cases.xlsx), every metric below is dynamically calculated from the **`Test Cases`** worksheet using Excel formulas (`COUNTIF`, `COUNTIFS`, `SUM`, and `IFERROR`). **Blocked** cases are tracked in their own column and excluded from `Executed (Pass + Fail)`. All `35` cases now have verified `Pass`/`Fail` results (`0` blocked, `0` not executed).

| Testing Category | Total Test Cases | Executed (Pass + Fail) | Passed Test Cases | Failed Test Cases | Blocked Test Cases | Not Executed Test Cases | Coverage Percentage |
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

## 2. Additional Execution KPIs

- **Not Executed Test Cases:** `0` (`All 35 planned test cases executed with verified Pass/Fail outcomes`)
- **Pass Rate (Passed / Executed `32 / 35`):** `91.43%`
- **Fail Rate (Failed / Executed `3 / 35`):** `8.57%` (`TC-22`, `TC-23`, `TC-30`)
- **Blocked Rate (Blocked / Total `0 / 35`):** `0.00%` (`Day 1 OpenRouter quota blocks TC-10 and TC-34 passed after reset`)

---

## 3. Excel Formulas Used in the Workbook

- **Total Test Cases (`B4`):** `=COUNTIF('Test Cases'!$B$2:$B$36, A4)`
- **Executed (Pass + Fail) (`C4`):** `=D4+E4`
- **Passed Test Cases (`D4`):** `=COUNTIFS('Test Cases'!$B$2:$B$36, A4, 'Test Cases'!$I$2:$I$36, "Pass")`
- **Failed Test Cases (`E4`):** `=COUNTIFS('Test Cases'!$B$2:$B$36, A4, 'Test Cases'!$I$2:$I$36, "Fail")`
- **Blocked Test Cases (`F4`):** `=COUNTIFS('Test Cases'!$B$2:$B$36, A4, 'Test Cases'!$I$2:$I$36, "Blocked")`
- **Not Executed Test Cases (`G4`):** `=COUNTIFS('Test Cases'!$B$2:$B$36, A4, 'Test Cases'!$I$2:$I$36, "Not Executed")`
- **Coverage Percentage (`H4`):** `=IFERROR(C4/B4, 0)` (formatted as `0.00%`)
- **Total Row (`B19:G19`):** `=SUM(B4:B18)` ... `=SUM(G4:G18)`, with overall coverage `=IFERROR(C19/B19, 0)` (`H19` = `100.00%`)
