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

## 3. Security & Privacy Verification (`2026-12-16`)

Every screenshot inside `Evidence/` was audited against the following privacy rules:
- [x] **No API keys** (e.g., OpenRouter `sk-or-...` keys) are visible anywhere on screen.
- [x] **No passwords, email OTPs, or authentication tokens** are visible in browser or terminal tabs.
- [x] **No personal/private emails or local Windows usernames/paths** remain exposed (`TC-03_Add_Repo_Dialog.png`, `TC-04_Frigga_SignIn.png`, `TC-06_SignedOut_State.png`, `TC-27_Invalid_Provider_Error.png`, and `TC-32_Reload_Persistence.png` were surgically masked to hide local Windows user strings while preserving every UI control and test outcome).

---

## 4. Shared-Screen / Duplicate Capture Transparency Note

Across `47` screenshot files, `33` represent distinct visual captures and `10` image groups share identical pixels without duplicating fabricated evidence:
- **4 Bug Cross-Reference Mirrors:** `BUG-001` (`TC-23`/`TC-26`), `BUG-003` (`TC-22`), `UI-001` (`TC-09`/`TC-30`), and `UI-002` (`TC-12`) mirror the exact failing test-case captures inside `Bug-Reproduction-Screenshots/`.
- **6 Shared Multi-Assertion / Combined-Prompt Captures:**
  - `TC-02` & `TC-03` (`TC-02_ActivityBar_Views.png` / `TC-03_Repo_Indexing.png`): Same VS Code screen shows Activity Bar views (`Files`, `Settings`, `Session Usage`) and active `express: Up to date at 43fca52` indexing status.
  - `TC-11` & `TC-13`: Combined function query displays `normalizeType` examples (`TC-11`) and all 6 edge cases (`TC-13`) together.
  - `TC-14` & `TC-15`: Combined cross-file query displays the `index.js -> createApplication -> app.init()` call chain (`TC-14`) and `normalizeType` caller table (`TC-15`) together.
  - `TC-16` & `TC-17`: `CodeZero: Graph` view displays `32 nodes · 33 edges` (`TC-16`) alongside the `(root) 27 in / 1 out` blast-radius inspector (`TC-17`).
  - `TC-18`, `TC-19` & `TC-21` *(Limitation noted)*: `TC-18_Module_Coupling.png` and `TC-19_Dependency_Manifest.png` share the follow-up `TC-21` summary turn (which summarizes both `express.js <-> application.js` coupling and `router ^2.2.0` / `etag ^1.8.1` breakage, while `TC-20_Dependency_Impact.png` shows the detailed dependency impact table); separate scrolled-up screenshots of those prior sub-answers were not saved at capture time.
  - `TC-20` & `TC-33` *(Limitation noted)*: `TC-33_Sequential_Stability.png` shares the `TC-20` session view showing expanded `Session Usage` (`653k` across `7d/30d/90d`), corroborated by sequential usage growth across `TC-24` (`710k`), `TC-22` (`768k`), and `TC-10` (`325k` / `13.3M` total).
