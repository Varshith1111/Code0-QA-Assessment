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
| **Current QA Status** | **Executed — `33 / 35` Covered (`94.3%`): `28` Passed, `2` Failed (`BUG-001`, `UI-001`), `3` Blocked (`50/50` OpenRouter Quota), `2` Not Executed** |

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
│   └── Code0-Usage-Reflection.md              # 5-part reflection log (planned prompts + verification steps)
├── Test-Cases/
│   ├── Code0-Test-Cases.xlsx                  # 35 manual test cases + formula-driven Coverage Matrix
│   └── Scenario-Coverage-Matrix.md            # Markdown mirror of coverage formulas & category counts
├── Bug-Reports/
│   ├── Bug-Report-Template.md                 # Standardized bug template + severity/priority guide
│   ├── Confirmed-Defects.md                   # Confirmed defects log (0 recorded until verified)
│   ├── Usability-Improvements.md              # Usability enhancement log (0 recorded until verified)
│   └── Feature-Requests.md                    # Feature request log (0 recorded until verified)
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

## 4. Quick Start for Execution

1. **Complete Environment Setup:** Follow [Documentation/Environment-Setup.md](./Documentation/Environment-Setup.md) to sign in to CodeZero, connect an AI provider (such as free OpenRouter), and clone/open a public GitHub repository.
2. **Execute Test Cases:** Open [Test-Cases/Code0-Test-Cases.xlsx](./Test-Cases/Code0-Test-Cases.xlsx), run `TC-01` through `TC-35`, fill in **Actual Result**, update **Status** (`Pass`, `Fail`, `Blocked`, `Not Executed`), and check the auto-updating **Scenario Coverage Matrix** sheet.
3. **Capture Evidence:** Save real screenshots in the matching subfolder under [Evidence/](./Evidence/README.md) using the filenames listed in the **Evidence Reference** column.
4. **Log Findings:** Record only verified bugs in [Bug-Reports/Confirmed-Defects.md](./Bug-Reports/Confirmed-Defects.md) (or [Usability-Improvements.md](./Bug-Reports/Usability-Improvements.md) / [Feature-Requests.md](./Bug-Reports/Feature-Requests.md)).
5. **Complete Reflection & Final Report:** Fill in actual responses and observations in [Documentation/Code0-Usage-Reflection.md](./Documentation/Code0-Usage-Reflection.md), then update [Test-Summary/Code0-QA-Test-Summary-Report.md](./Test-Summary/Code0-QA-Test-Summary-Report.md).
