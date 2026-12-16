# BUG-002 / UI-001: Markdown Table Horizontal Overflow in Code0 Chat UI

| Field | Details |
| :--- | :--- |
| **Bug ID** | `BUG-002 / UI-001` |
| **Bug Title** | Markdown Table Horizontal Overflow in Code0 Chat UI |
| **Classification** | `Usability Issue (UI Layout — not a core functional logic defect)` |
| **Related Test Case** | `TC-30` (Usability — also impacted `TC-08`, `TC-09`, and `TC-20`) |
| **Severity** | `Medium` |
| **Priority** | `P2` |
| **Reproducibility** | `Always (100%) across 3 independent Chat responses` |
| **Status** | `Open` |

---

## Description

When CodeZero Chat formats an explanation as a Markdown table and cells in the first column contain long descriptive text or inline code snippets, the table does not wrap cell contents or constrain column widths. Instead, Column 1 stretches beyond the full viewport width of the chat panel, pushing the entire second column (which holds the actual answers/details) off-screen behind a horizontal scrollbar. Because CodeZero still retrieves accurate semantic content (accessible by scrolling horizontally), this `TC-30` failure is classified strictly as a **Usability Issue (`UI-001`)** rather than a confirmed functional logic defect.

---

## Environment

- **Operating System:** Microsoft Windows 11 Home Single Language (`10.0.26300`, DisplayVersion `26H2`, Build `26300.10253`, `64-bit`)
- **Visual Studio Code:** `1.139.1` (`04c0d99f4fb0d8afe6ce4f0c58e31e183ac3e4b1`, `x64`)
- **Code0 Extension:** `frigga.code0` (`CodeZero AI IDE`), Version `2.3.2` (Build `50`)
- **Git:** `git version 2.56.0.windows.4`
- **AI Provider / Model:** `OpenRouter — Auto (free)`
- **Testing Repository:** `https://github.com/expressjs/express` (Commit `43fca52d28a422c8be48fd489cbd4f2d6152bab6`)

---

## Preconditions

1. Signed in to CodeZero with OpenRouter (`Auto (free)`) connected and `express` open/indexed.
2. CodeZero Chat open in standard VS Code multi-pane layout.

---

## Steps to Reproduce

1. Open **CodeZero Chat** in VS Code.
2. Ask a structured file investigation question:
   `"Explain the purpose of lib/express.js, its key exports, and its main responsibilities."`
3. Observe the rendered Markdown table (`lib/express.js — purpose, exports & responsibilities`).
4. Repeat with directory-structure (`TC-08`) or dependency-impact (`TC-20`) table outputs.

---

## Expected Result

Markdown table cells should wrap cleanly (`word-break` / `overflow-wrap`) within the visible width of the CodeZero Chat panel so all table columns remain readable without pushing answer columns off-screen.

---

## Actual Result

Long text in Column 1 (such as `Key exports (what you can access after const express = require('express') or import express from '...`) stretched Column 1 across 100% of the visible Chat width, completely hiding Column 2 (`Details`) off-screen behind a horizontal scrollbar. The same overflow/clipping occurred in `TC-08` (`"Core library so..."`) and `TC-20` (`"so the whole Expre..."`, `"this.router is und..."`).

---

## Evidence

- Primary reproduction (`TC-09` / `TC-30` table hiding Column 2): [UI-001_Table_Column_Overflow.png](../Evidence/Bug-Reproduction-Screenshots/UI-001_Table_Column_Overflow.png)
- Related test evidence: [TC-30_UI_Readability_Usability.png](../Evidence/Functional-Testing-Screenshots/TC-30_UI_Readability_Usability.png)
- Additional reproductions: [TC-08_Folder_Structure.png](../Evidence/Repository-Exploration-Screenshots/TC-08_Folder_Structure.png), [TC-20_Dependency_Impact.png](../Evidence/Repository-Exploration-Screenshots/TC-20_Dependency_Impact.png)
