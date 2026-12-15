# Scenario Coverage Matrix — Code0 (`frigga.code0`) QA Assessment

> **Source Workbook:** [Code0-Test-Cases.xlsx](./Code0-Test-Cases.xlsx) (Worksheet: **`Scenario Coverage Matrix`**)  
> **Execution Status:** **`35 / 35` Executed (`100.0%` Coverage)** (`30` Passed, `3` Failed, `2` Blocked, `0` Not Executed)

---

## 1. Coverage Summary by Testing Category

In [Code0-Test-Cases.xlsx](./Code0-Test-Cases.xlsx), every metric below is dynamically calculated from the **`Test Cases`** worksheet using Excel formulas (`COUNTIF`, `COUNTIFS`, `SUM`, and `IFERROR`).

| Testing Category | Total Test Cases | Executed Test Cases | Passed Test Cases | Failed Test Cases | Blocked Test Cases | Not Executed Test Cases | Coverage Percentage |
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

## 2. Additional Execution KPIs

- **Not Executed Test Cases:** `0` (`All 35 planned test cases executed`)
- **Pass Rate (Passed / Executed `30 / 35`):** `85.7%`
- **Pass Rate Excluding External Quota Blocks (`30 / 33`):** `90.9%`
- **Fail Rate (Failed / Executed `3 / 35`):** `8.6%` (`TC-22`, `TC-23`, `TC-30`)
- **Blocked Rate (Blocked / Executed `2 / 35`):** `5.7%` (`TC-10`, `TC-34` — OpenRouter `50/50` daily free-tier limit)

---

## 3. Excel Formulas Used in the Workbook

- **Total Test Cases (`B4`):** `=COUNTIF('Test Cases'!$B$2:$B$36, A4)`
- **Executed Test Cases (`C4`):** `=D4+E4+F4`
- **Passed Test Cases (`D4`):** `=COUNTIFS('Test Cases'!$B$2:$B$36, A4, 'Test Cases'!$I$2:$I$36, "Pass")`
- **Failed Test Cases (`E4`):** `=COUNTIFS('Test Cases'!$B$2:$B$36, A4, 'Test Cases'!$I$2:$I$36, "Fail")`
- **Blocked Test Cases (`F4`):** `=COUNTIFS('Test Cases'!$B$2:$B$36, A4, 'Test Cases'!$I$2:$I$36, "Blocked")`
- **Not Executed Test Cases (`G4`):** `=COUNTIFS('Test Cases'!$B$2:$B$36, A4, 'Test Cases'!$I$2:$I$36, "Not Executed")`
- **Coverage Percentage (`H4`):** `=IFERROR(C4/B4, 0)` (formatted as `0.0%`)
- **Total Row (`B19:G19`):** `=SUM(B4:B18)` ... `=SUM(G4:G18)`, with overall coverage `=IFERROR(C19/B19, 0)` (`H19`)
