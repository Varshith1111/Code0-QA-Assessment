# Bug Report Template — Code0 (`frigga.code0`) QA Assessment

Use this standardized template whenever you reproduce and verify an issue while testing **Code0 (`CodeZero AI IDE` v2.3.2)**.

> **Golden QA Rule:** Never log guessed or unverified bugs. Only record an issue after you have reproduced it step-by-step, independently confirmed the root behavior, and captured supporting evidence (screenshot and/or **Output → CodeZero** log excerpt with no tokens/keys).

---

## 1. Classification Guide

Record each verified finding in the appropriate file inside `Bug-Reports/`:
- **[Confirmed-Defects.md](./Confirmed-Defects.md):** Broken functionality, incorrect/hallucinated answers, crashes, auth failures, missing features promised by the UI/docs, or failed test cases (`BUG-001`, `BUG-002`, ...).
- **[Usability-Improvements.md](./Usability-Improvements.md):** The feature works technically, but the UI, wording, layout, readability, or workflow causes confusion or extra effort (`UI-001`, `UI-002`, ...).
- **[Feature-Requests.md](./Feature-Requests.md):** Useful missing capabilities or enhancements outside current documented scope (`FR-001`, `FR-002`, ...).

---

## 2. Severity & Priority Definitions

| Severity | Meaning |
| :--- | :--- |
| **Critical** | Extension crash, VS Code freeze, data loss, security/credential exposure, or complete inability to start/sign in. |
| **High** | Major feature broken (e.g., repository fails to index, Chat/Graph/Functions fails with no workaround, major factual hallucination). |
| **Medium** | Feature partially fails or behaves inconsistently, with a manual workaround available. |
| **Low** | Minor visual glitch, typo, cosmetic alignment issue, or edge-case annoyance. |

| Priority | Meaning |
| :--- | :--- |
| **P1** | Fix immediately (blocks core usage or testing). |
| **P2** | Fix before next release (major functional or UX impact). |
| **P3** | Fix in normal backlog (moderate impact / workaround exists). |
| **P4** | Fix when convenient (minor polish or enhancement). |

---

## 3. Copy-Paste Bug Report Template

```markdown
### [BUG-XXX] <Short, Specific Bug Title>

| Field | Details |
| :--- | :--- |
| **Bug ID** | `BUG-XXX` (or `UI-XXX` / `FR-XXX`) |
| **Bug Title** | `<Clear summary of what fails and where>` |
| **Classification** | `Confirmed Defect` / `Usability Improvement` / `Feature Request` |
| **Severity** | `Critical` / `High` / `Medium` / `Low` |
| **Priority** | `P1` / `P2` / `P3` / `P4` |
| **Reproducibility** | `Always (100%)` / `Intermittent` / `Once` |
| **Status** | `Open` / `Verified` / `Closed` / `Deferred` |
| **Related Test Case** | `TC-XX` (or `Exploratory`) |

**Description:**  
<1–3 sentences explaining the defect clearly and why it matters.>

**Environment:**  
- OS: `Windows 11 Home Single Language (10.0.26300, 64-bit)`
- VS Code: `1.139.1`
- Code0 Extension: `frigga.code0 v2.3.2`
- Git: `2.56.0.windows.4`
- AI Provider / Model: `<e.g., OpenRouter Auto (free)>`
- Test Repository URL & Commit: `<URL @ short-sha>`

**Preconditions:**  
1. `<e.g., Signed in to CodeZero and test repository indexed>`

**Steps to Reproduce:**  
1. `<Exact action 1>`
2. `<Exact action 2>`
3. `<Exact action 3>`

**Expected Result:**  
<What should happen according to Code0 documentation / QA expectations.>

**Actual Result:**  
<What actually happened, including exact error text if any.>

**Evidence:**  
- Screenshot: `../Evidence/Bug-Reproduction-Screenshots/<BUG-XXX_filename.png>`
- Logs (sanitized): `<Relevant lines from Output -> CodeZero, with no secrets>`
```
