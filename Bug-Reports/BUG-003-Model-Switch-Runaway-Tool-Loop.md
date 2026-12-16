# BUG-003: Runaway Agent Tool-Call Loop After Switching Model to `ScaleDown: Toolcall - free`

| Field | Details |
| :--- | :--- |
| **Bug ID** | `BUG-003` |
| **Bug Title** | Runaway Agent Tool-Call Loop After Switching Model (`125` Tool Calls / `12.2M` Tokens / `13m 7s`) |
| **Classification** | `Confirmed Functional Defect` |
| **Related Test Case** | `TC-22` (Mid-Conversation Provider / Model Switching) |
| **Severity** | `High` |
| **Priority** | `P1` |
| **Reproducibility** | `Observed when switching Model from Auto (free) to ScaleDown: Toolcall - free on active thread` |
| **Status** | `Open` |

---

## Description

When switching the model picker mid-conversation from `Auto (free)` to `ScaleDown: Toolcall - free` on an active CodeZero Chat thread, the extension retained the thread history (`12,509 earlier entries`), but the agent entered an unguarded runaway loop of internal diary/memory tool calls (`Made a note for later`, `Reviewed past notes`, `Recalled notes on user prefers concise single-sentence summaries`). The turn ran for **13 minutes 7 seconds**, executed **125 tool calls**, consumed **12.2M tokens** (exceeding the default `code0.agent.helperTokenBudget` of `2,000,000`), drove daily OpenRouter requests to **`182 of 50`**, and terminated without returning any answer to the user.

---

## Environment

- **Operating System:** Microsoft Windows 11 Home Single Language (`10.0.26300`, DisplayVersion `26H2`, Build `26300.10253`, `64-bit`)
- **Visual Studio Code:** `1.139.1` (`04c0d99f4fb0d8afe6ce4f0c58e31e183ac3e4b1`, `x64`)
- **Code0 Extension:** `frigga.code0` (`CodeZero AI IDE`), Version `2.3.2` (Build `50`)
- **Git:** `git version 2.56.0.windows.4`
- **AI Provider / Model:** `OpenRouter` → switched from `Auto (free)` to `ScaleDown: Toolcall - free`
- **Testing Repository:** `https://github.com/expressjs/express` (Commit `43fca52d28a422c8be48fd489cbd4f2d6152bab6`)

---

## Preconditions

1. Active CodeZero Chat thread (`Explain Express framework purpose`) with prior conversation history and diary notes.
2. OpenRouter connected in CodeZero Chat (`Normal` mode, Agent `Code-Zero`).

---

## Steps to Reproduce

1. Open an existing CodeZero Chat thread containing multiple completed turns.
2. In the bottom Chat bar, click the **`Model`** dropdown (`Auto (free)`) and select **`ScaleDown: Toolcall - free`**.
3. Submit a follow-up prompt in the same thread.
4. Observe the tool execution list, elapsed timer, token counter, and `Session Usage`.

---

## Expected Result

CodeZero should switch to the selected model cleanly, respect loop/token safeguards (`code0.agent.helperTokenBudget` / max tool iterations), and return a concise answer using existing thread context.

---

## Actual Result

The agent repeatedly invoked internal note/memory tools without making forward progress (`Made a note for later`, `Recalled notes on user prefers concise single-sentence summaries`, `Reviewed past notes · 6 calls`, `Made a note for later · 7 calls`, `Made a note for later · 5 calls`, etc.), running for **`13m 7s`**, consuming **`12.2M tokens`** across **`125 tools`**, escalating OpenRouter usage to **`182 of 50 free-model requests used today`**, increasing `Session Usage` to **`768k`**+ recorded bar usage, and ending without delivering a response.

---

## Evidence

- Runaway tool-call loop (`13m 7s · 12.2M tokens · 125 tools`): [BUG-003_Model_Switch_Tool_Call_Loop.png](../Evidence/Bug-Reproduction-Screenshots/BUG-003_Model_Switch_Tool_Call_Loop.png)
- Related TC screenshot: [TC-22_Model_Switch_Tool_Loop.png](../Evidence/Functional-Testing-Screenshots/TC-22_Model_Switch_Tool_Loop.png)
