# Evidence Management Guide — Code0 (`frigga.code0`) QA Assessment

> **Current Evidence Count:** `47` screenshots captured (`3` Authentication, `4` Bug Reproduction, `24` Functional Testing, `4` Installation, `5` Regression Testing, `7` Repository Exploration).  
> **Policy:** **Never create fake or placeholder screenshots.** Save only genuine screenshots taken during your actual manual test runs on VS Code with Code0 (`frigga.code0 v2.3.2`).

---

## 1. Evidence Folder Structure

| Folder | Purpose | Mapped Test Cases / Reports |
| :--- | :--- | :--- |
| [Installation-Screenshots/](./Installation-Screenshots/) | VS Code Marketplace install, Activity Bar, sidebar views, repository addition & indexing | `TC-01`, `TC-02`, `TC-03` |
| [Authentication-Screenshots/](./Authentication-Screenshots/) | Frigga sign-in, OpenRouter/provider connection, signed-out behavior *(crop/hide secrets!)* | `TC-04`, `TC-05`, `TC-06` |
| [Repository-Exploration-Screenshots/](./Repository-Exploration-Screenshots/) | Repo summary, folder structure, Code Graph, module blast radius, dependencies | `TC-07`, `TC-08`, `TC-16`, `TC-17`, `TC-18`, `TC-19`, `TC-20` |
| [Functional-Testing-Screenshots/](./Functional-Testing-Screenshots/) | File/function/cross-file investigations, follow-ups, accuracy, consistency, error handling, usability | `TC-09`–`TC-15`, `TC-21`–`TC-31` |
| [Bug-Reproduction-Screenshots/](./Bug-Reproduction-Screenshots/) | Actual defects, UI issues, or Output channel errors tied to `Bug-Reports/` | `BUG-001+`, `UI-001+`, `FR-001+` |
| [Regression-Testing-Screenshots/](./Regression-Testing-Screenshots/) | Reload persistence, sequential stability, settings/reindex & multi-feature regression | `TC-32`, `TC-33`, `TC-34`, `TC-35` |

---

## 2. Screenshot Naming Convention

Save every screenshot in `.png` format using the exact name referenced in [Test-Cases/Code0-Test-Cases.xlsx](../Test-Cases/Code0-Test-Cases.xlsx):

- **Test Cases:** `TC-<ID>_<Short_Description>.png` (e.g., `TC-01_Marketplace_Install.png`)
- **Bug Reports:** `<BUG-ID>_<Short_Description>.png` (e.g., `BUG-001_Graph_Render_Error.png`)

---

## 3. Security Checklist Before Saving Any Screenshot

Before saving a screenshot inside `Evidence/`, always verify:
- [ ] **No API keys** (e.g., OpenRouter `sk-or-...` keys) are visible anywhere on screen.
- [ ] **No passwords, email OTPs, or authentication tokens** are visible in browser or terminal tabs.
- [ ] **No personal/private workspace files** unrelated to the public GitHub test repository are exposed.
