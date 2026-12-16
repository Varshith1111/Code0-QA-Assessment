# Code0 QA Assessment (`frigga.code0`)

A structured manual Quality Assurance (QA) assessment of **Code0 (CodeZero AI IDE)** — a Visual Studio Code extension developed by **Frigga Cloud Labs** — evaluated using a publicly available GitHub repository as the testing environment.

> **Scope Reminder:** This assessment tests the **Code0 VS Code extension (`frigga.code0`)** itself — its installation, authentication, repository indexing, AI investigation accuracy, Graph/Functions/Git features, error handling, usability, and reliability. It is **not** testing the selected open-source GitHub repository.

---

## 1. Product Under Test

| Field | Details |
| :--- | :--- |
| **Product Name** | Code0 (Marketplace Display Name: **CodeZero AI IDE**) |
| **Publisher** | Frigga Labs (`frigga`) / Frigga Cloud Labs |
| **Extension ID** | `frigga.code0` |
| **Installed Version** | `2.3.2` (Build `50`) |
| **Marketplace URL** | https://marketplace.visualstudio.com/items?itemName=frigga.code0 |
| **Test Environment Repo** | https://github.com/expressjs/express (`43fca52d28a422c8be48fd489cbd4f2d6152bab6`) |
| **Current QA Status** | **Completed — `35 / 35` Executed (`100.00%`): `32` Passed, `3` Failed (`2` Functional: `BUG-001`, `BUG-003`; `1` Usability: `BUG-002 / UI-001`), `0` Blocked, `0` Not Executed** |

---

## 2. Testing Objectives

1. **Verify Setup & Onboarding:** Validate marketplace installation, VS Code integration, Frigga sign-in, AI provider connection (OpenRouter or supported agent CLI), and local repository indexing.
2. **Evaluate Core Investigation Capabilities:** Assess Code0's accuracy in explaining repository structure, individual files, functions, cross-file call flows, module relationships (Code Graph), and package dependencies.
3. **Test Multi-Turn & Regression Behavior:** Measure follow-up context retention, response consistency across fresh sessions, provider switching, and stability after configuration changes.
4. **Assess Error Handling, Usability & Reliability:** Verify graceful failure behavior on disconnected providers, invalid prompts, or non-Git workspaces, along with UI/UX ergonomics.
5. **Maintain Traceable QA Artifacts:** Record reproducible evidence, categorize confirmed defects vs. usability improvements vs. feature requests, and produce an objective final QA summary.

---

## 3. Project Structure

```text
Code0-QA-Assessment/
├── README.md                                  # Assessment overview, objectives, and navigation
├── .gitignore                                 # Excludes temp files, Office locks, secrets, and OS clutter
├── Documentation/
│   ├── Environment-Setup.md                   # Verified OS, VS Code, Git, Code0, and auth setup guide
│   ├── Testing-Approach.md                    # QA methodology, verification standard, and defect policy
│   ├── Code0-Usage-Reflection.md              # 5 real investigation examples with verification & notes
│   └── Final-QA-Report.md                     # Complete 12-section Final QA Report
├── Test-Cases/
│   ├── Code0-Test-Cases.xlsx                  # 35 manual test cases + formula-driven Coverage Matrix
│   └── Scenario-Coverage-Matrix.md            # Markdown mirror of coverage formulas & category counts
├── Bug-Reports/
│   ├── Bug-Report-Template.md                 # Standardized bug template + severity/priority guide
│   ├── BUG-001-Incorrect-Source-Code-Line-References.md  # Individual bug report for TC-23
│   ├── BUG-002-Markdown-Table-Horizontal-Overflow.md     # Individual usability issue report (TC-30 / UI-001)
│   ├── BUG-003-Model-Switch-Runaway-Tool-Loop.md         # Individual bug report for TC-22
│   ├── Confirmed-Defects.md                   # Confirmed defects log
│   ├── Usability-Improvements.md              # Usability improvement log (UI-001, UI-002)
│   └── Feature-Requests.md                    # Feature request log (0 recorded)
├── Evidence/
│   ├── README.md                              # Screenshot naming rules and evidence checklist
│   ├── Installation-Screenshots/              # Evidence for Installation & Configuration tests
│   ├── Authentication-Screenshots/            # Evidence for Onboarding & Authentication tests
│   ├── Repository-Exploration-Screenshots/    # Evidence for Repo, Module & Dependency tests
│   ├── Functional-Testing-Screenshots/        # Evidence for File, Function, Cross-file & Chat tests
│   ├── Bug-Reproduction-Screenshots/          # Evidence supporting logged bugs
│   └── Regression-Testing-Screenshots/        # Evidence for Regression & Reliability checks
└── Test-Summary/
    └── Code0-QA-Test-Summary-Report.md        # Final QA report (updated with verified results only)
```

---

## 4. Key Assessment Deliverables

1. **Setup & Methodology:** [Environment-Setup.md](./Documentation/Environment-Setup.md) and [Testing-Approach.md](./Documentation/Testing-Approach.md)
2. **Test Cases & Coverage Matrix:** [Code0-Test-Cases.xlsx](./Test-Cases/Code0-Test-Cases.xlsx) ([Direct Download](https://github.com/Varshith1111/Code0-QA-Assessment/raw/main/Test-Cases/Code0-Test-Cases.xlsx)) (`35 / 35` executed [`100.00%`]: `32` Pass, `3` Fail, `0` Blocked, `0` Not Executed) and [Scenario-Coverage-Matrix.md](./Test-Cases/Scenario-Coverage-Matrix.md)
3. **Individual Defect & Issue Reports:** Functional defects [BUG-001](./Bug-Reports/BUG-001-Incorrect-Source-Code-Line-References.md) (`TC-23`) and [BUG-003](./Bug-Reports/BUG-003-Model-Switch-Runaway-Tool-Loop.md) (`TC-22`), plus Usability Issue [BUG-002 / UI-001](./Bug-Reports/BUG-002-Markdown-Table-Horizontal-Overflow.md) (`TC-30`), [Confirmed-Defects.md](./Bug-Reports/Confirmed-Defects.md), and [Usability-Improvements.md](./Bug-Reports/Usability-Improvements.md)
4. **Evidence & Reflection:** `47` screenshots organized under [Evidence/](./Evidence/README.md) and 5 verified reflections in [Code0-Usage-Reflection.md](./Documentation/Code0-Usage-Reflection.md)
5. **Final QA Report:** [Final-QA-Report.md](./Documentation/Final-QA-Report.md) and [Code0-QA-Test-Summary-Report.md](./Test-Summary/Code0-QA-Test-Summary-Report.md)
