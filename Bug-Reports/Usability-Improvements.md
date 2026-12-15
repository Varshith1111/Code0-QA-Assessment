# Usability Improvements — Code0 (`frigga.code0`) QA Assessment

> **Current Count:** `2` Usability Improvements Recorded (`UI-001`, `UI-002`)  
> **Scope:** Genuine UX friction points directly observed and reproduced during manual testing on `CodeZero AI IDE v2.3.2` with `expressjs/express`.

---

## Summary Table

| ID | Title | Severity | Priority | Reproducibility | Related TC | Status | Evidence |
| :--- | :--- | :---: | :---: | :--- | :---: | :---: | :--- |
| `UI-001` | [BUG-002: Chat Markdown Table Column Overflow Pushes Details Off-Screen](./BUG-002-Markdown-Table-Horizontal-Overflow.md) | Medium | P2 | Always (100%) | `TC-30`, `TC-08`, `TC-09` | Open | [UI-001_Table_Column_Overflow.png](../Evidence/Bug-Reproduction-Screenshots/UI-001_Table_Column_Overflow.png) |
| `UI-002` | Duplicate Unqualified `index.js` Labels in Functions Trace View | Low | P3 | Always (100%) | `TC-12` | Open | [UI-002_Duplicate_IndexJS_Labels.png](../Evidence/Bug-Reproduction-Screenshots/UI-002_Duplicate_IndexJS_Labels.png) |

---

## Usability Improvement Entries

### [UI-001] Chat Markdown Table Column Overflow Pushes Details Off-Screen

| Field | Details |
| :--- | :--- |
| **Bug ID** | `UI-001` |
| **Bug Title** | Chat Markdown Table Column Overflow Pushes Details Off-Screen |
| **Classification** | `Usability Improvement` |
| **Severity** | `Medium` |
| **Priority** | `P2` |
| **Reproducibility** | `Always (100%)` |
| **Status** | `Open` |
| **Related Test Case** | `TC-30` (also impacted `TC-08`, `TC-09`) |

**Description:**  
When CodeZero Chat formats an answer using a two-column Markdown table and Column 1 contains long descriptive or code text, the table renders without wrapping Column 1 text or constraining column width. As a result, the entire second column (`Details` / explanation) is pushed off the right edge of the chat panel behind a horizontal scrollbar, making answers unreadable without sideways scrolling.

**Environment:**  
- OS: `Windows 11 Home Single Language (10.0.26300, 64-bit)`
- VS Code: `1.139.1`
- Code0 Extension: `frigga.code0 v2.3.2` (Build `50`)
- Git: `2.56.0.windows.4`
- AI Provider / Model: `OpenRouter — Auto (free)`
- Test Repository URL & Commit: `https://github.com/expressjs/express` @ `43fca52`

**Preconditions:**  
1. Signed in to CodeZero with OpenRouter connected and `express` open/indexed.
2. CodeZero Chat open alongside standard VS Code sidebars (`Files`, `Tasks`, right sidebar).

**Steps to Reproduce:**  
1. Open CodeZero **Chat**.
2. Ask: `"Explain the purpose of lib/express.js, its key exports, and its main responsibilities."`
3. Inspect the rendered Markdown table (`lib/express.js — purpose, exports & responsibilities`).

**Expected Result:**  
Markdown table cells should wrap cleanly within the visible chat panel width so both columns (`Aspect` and `Details`) remain readable without pushing the answer column off-screen.

**Actual Result:**  
Column 1 (`Key exports (what you can access after const express = require('express') or import express from '...`) stretched across the full viewport width, pushing the entire second column completely off-screen behind a horizontal scrollbar. Similar right-edge clipping also occurred in the `TC-08` directory structure table (`"Core library so..."`).

**Evidence:**  
- Screenshot: [UI-001_Table_Column_Overflow.png](../Evidence/Bug-Reproduction-Screenshots/UI-001_Table_Column_Overflow.png)
- Related TC Screenshot: [TC-08_Folder_Structure.png](../Evidence/Repository-Exploration-Screenshots/TC-08_Folder_Structure.png)

---

### [UI-002] Duplicate Unqualified `index.js` Labels in Functions Trace View

| Field | Details |
| :--- | :--- |
| **Bug ID** | `UI-002` |
| **Bug Title** | Duplicate Unqualified `index.js` Labels in Functions Trace View |
| **Classification** | `Usability Improvement` |
| **Severity** | `Low` |
| **Priority** | `P3` |
| **Reproducibility** | `Always (100%)` |
| **Status** | `Open` |
| **Related Test Case** | `TC-12` |

**Description:**  
In the `CodeZero: Functions` trace view, files are displayed using only their basename (e.g., `index.js`) without relative directory paths. When multiple `index.js` files participate in a repository, the trace shows three identical `index.js` boxes under `GOES THROUGH`, making it impossible to distinguish which folder each `index.js` belongs to at a glance.

**Environment:**  
- OS: `Windows 11 Home Single Language (10.0.26300, 64-bit)`
- VS Code: `1.139.1`
- Code0 Extension: `frigga.code0 v2.3.2` (Build `50`)
- Git: `2.56.0.windows.4`
- Test Repository URL & Commit: `https://github.com/expressjs/express` @ `43fca52`

**Preconditions:**  
1. Signed in to CodeZero and `express` indexed.

**Steps to Reproduce:**  
1. Open the **`Functions`** tab in the CodeZero panel.
2. Click the **`lib`** (`15 routes · 6 files`) feature entry in the left list.
3. Inspect the boxes displayed under the **`GOES THROUGH`** column.

**Expected Result:**  
Each node card in the trace should display a disambiguating relative path (or subtle folder subtitle, e.g., `index.js` vs `examples/mvc/index.js`) whenever multiple files share the same filename.

**Actual Result:**  
Three separate cards under `GOES THROUGH` all display only `index.js` with no folder path subtitle. Additionally, `request.js` and `response.js` are listed under `ENTRY` ("where requests arrive") while `express.js` and `index.js` appear under `GOES THROUGH`.

**Evidence:**  
- Screenshot: [UI-002_Duplicate_IndexJS_Labels.png](../Evidence/Bug-Reproduction-Screenshots/UI-002_Duplicate_IndexJS_Labels.png)
