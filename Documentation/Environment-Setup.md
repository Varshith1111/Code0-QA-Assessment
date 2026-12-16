# Test Environment Documentation — Code0 (`frigga.code0`) QA Assessment

**Assessment Role:** Software Test Engineer Intern — Frigga Cloud Labs  
**Product Under Test:** Code0 (Marketplace Display Name: **CodeZero AI IDE**, ID: `frigga.code0`)  
**Document Date:** `2026-12-15`

---

## 1. Verified System & Tooling Specifications

All environment details below were directly observed from the test machine (`2026-12-15`):

| Component | Verified Value | Status |
| :--- | :--- | :--- |
| **Operating System** | Microsoft Windows 11 Home Single Language, Version `10.0.26300` (DisplayVersion `26H2`, Build `26300.10253`, `64-bit`) | Verified |
| **Visual Studio Code Version** | `1.139.1` (Commit: `04c0d99f4fb0d8afe6ce4f0c58e31e183ac3e4b1`, Architecture: `x64`) | Installed & Verified |
| **Code0 Extension Version** | `2.3.2` (Display Name: `CodeZero AI IDE`, ID: `frigga.code0`, Publisher: `Frigga Labs` / `frigga`, Build `50`, Commit `2ffa19d`, Built `2026-12-11T15:48:06.827Z`) | Installed & Enabled |
| **Git Version** | `git version 2.56.0.windows.4` | Installed & Verified |
| **Testing Repository URL** | `https://github.com/expressjs/express` | Cloned & Ready |
| **Local Clone Path** | `%USERPROFILE%\repos\express` | Verified |
| **Test Repo Commit SHA** | `43fca52d28a422c8be48fd489cbd4f2d6152bab6` | Verified |
| **Frigga Authentication Status** | `Authenticated` (`auth: authenticated`, `identity: signed in; organisation tier free` verified in `2-CodeZero.log`) | Verified |
| **AI Chat Provider Status** | **Connected** (`OpenRouter • free` / `Model: Auto (free)` verified working in Chat; no external CLI agents installed on `PATH`) | Verified |

> **Important:** Clone your chosen public GitHub repository into a **separate folder** (such as `%USERPROFILE%\repos\...`), **not** inside `Code0-QA-Assessment/`, so your QA deliverables stay clean and separate from the test target codebase.

---

## 2. Installation Procedure

### 2.1 Prerequisite Tools (Already Installed on System)
1. **Visual Studio Code (`1.139.1`):** Verified via `code --version` (satisfies Code0 requirement `vscode ^1.90.0`). If installing fresh on another machine, download the official Windows installer from https://code.visualstudio.com/.
2. **Git (`2.56.0.windows.4`):** Verified via `git --version`. Required for repository cloning, local checkout discovery, and Code0's **Git Tree** / inline blame features.

### 2.2 Installing the Code0 Extension (`frigga.code0`)
1. Open **Visual Studio Code**.
2. Open the **Extensions** view (`Ctrl + Shift + X`).
3. Search for `Code0` or `frigga.code0`.
4. Verify the extension is **CodeZero AI IDE** published by **Frigga Labs** (`frigga`) — Marketplace URL: https://marketplace.visualstudio.com/items?itemName=frigga.code0.
5. Click **Install** (or run `code --install-extension frigga.code0` from a terminal).
6. Verify installation:
   - Run `code --list-extensions --show-versions` and confirm `frigga.code0@2.3.2` appears.
   - Verify the extension folder exists at `%USERPROFILE%\.vscode\extensions\frigga.code0-2.3.2`.
   - Confirm `frigga.code0` is not listed in disabled extensions and activates in **View → Output → CodeZero**.

---

## 3. Authentication Procedure

Code0 uses a Frigga account to manage your organization's code graph, plans, and tasks, plus an AI provider for chat responses.

### 3.1 Frigga Account Sign-In
1. Click the **CodeZero** icon in the VS Code **Activity Bar** (leftmost icon bar), or press `Ctrl + Shift + P` and run `CodeZero: Sign In`.
2. When VS Code prompts to open an external URL (`https://ai.frigga.cloud`), click **Open**.
3. Sign in with your Frigga account (or register a new account and verify your email with the one-time verification code).
4. Select or create an organization when prompted, then approve the browser redirect back to VS Code.
5. Verify sign-in in VS Code: open **View → Output**, choose **CodeZero**, and confirm `auth` no longer reports `signedOut`.

> **Security Rule:** Never store passwords, API keys, OTPs, or session tokens in screenshots, markdown files, or Excel spreadsheets. CodeZero saves your Frigga session and OpenRouter key in the Windows Credential Manager / system keychain.

### 3.2 AI Chat Provider Authentication
Code0 supports two ways to chat:
- **Option A — Free OpenRouter (Recommended on this machine, since no agent CLIs are installed):**
  1. Press `Ctrl + Shift + P` and run `CodeZero: Connect OpenRouter` (or open **Settings** in the CodeZero sidebar).
  2. Alternatively, generate a free key at `https://openrouter.ai/keys` and run `CodeZero: Paste an OpenRouter Key`.
  3. Keep `code0.openrouter.showPaidModels` set to `false` (default) so only free models are listed.
  4. Verify connection with `CodeZero: OpenRouter Status`.
- **Option B — External Coding Agent CLI (Optional):**
  - Requires installing and authenticating `claude`, `codex`, `copilot`, or `cursor-agent` independently in a terminal and confirming CodeZero detects it in the chat provider menu (or configuring `code0.providerPaths`).
  - *System check result (`2026-12-15`):* None of these CLIs are currently present on `PATH`.

---

## 4. Configuration Procedure

### 4.1 Selecting and Preparing the Testing Repository
1. Choose a medium-sized, multi-file public GitHub repository with clear modules, cross-file function calls, and a dependency manifest (for example, `https://github.com/expressjs/express` or `https://github.com/pallets/flask`).
2. Clone it locally outside `Code0-QA-Assessment/`:
   ```powershell
   mkdir "$env:USERPROFILE\repos"
   cd "$env:USERPROFILE\repos"
   git clone <CHOSEN_PUBLIC_GITHUB_REPO_URL>
   ```
3. Open that cloned folder in VS Code (**File → Open Folder...**).

### 4.2 Adding & Indexing the Repository in Code0
1. Open the **CodeZero** sidebar from the Activity Bar.
2. Expand the **Files** view and click **+** (`Code Zero: Add a Repository to Your Team's Graph`), or run `Code Zero: Share This Window's Repositories with Your Team` from the Command Palette (`Ctrl + Shift + P`).
3. If CodeZero does not auto-detect the folder, add the parent directory (e.g., `%USERPROFILE%\repos`) to the `code0.repoScanRoots` VS Code setting.
4. Run `Code Zero: Show Indexing Status` to confirm indexing finishes cleanly before beginning investigation tests.

### 4.3 Relevant Extension Settings Reference
- `code0.autoUpdate`: Default `"on"` (`"on"`, `"notify"`, `"off"`).
- `code0.repoScanRoots`: Additional directories to scan for local Git checkouts.
- `code0.repoScanDepth`: Default `4` (range `1` to `8`).
- `code0.openrouter.showPaidModels`: Default `false` (ensures only free models appear by default).
- `code0.agents.diarySweep`: Default `true`.
- `code0.providerPaths`: Optional explicit executable paths for `claude`, `codex`, `copilot`, `cursor`.

---

## 5. Setup & Configuration Verification (Updated `2026-12-15`)

1. Extension `frigga.code0@2.3.2` installed cleanly and enabled in VS Code `1.139.1`.
2. `%USERPROFILE%\.code0` directory initialized (`agents/`, `plans/`, `scratch/`, `agents.json`).
3. **Frigga Authentication Verified:** Latest log (`%APPDATA%\Code\logs\20261215T134507\window1\exthost\output_logging_20261215T134509\2-CodeZero.log`) confirmed `auth: authenticated` and `identity: signed in; organisation tier free`.
4. **Public Test Repository Cloned & Indexed:** `https://github.com/expressjs/express` (`43fca52d28a422c8be48fd489cbd4f2d6152bab6`) was cloned to `%USERPROFILE%\repos\express`, opened in VS Code, and indexed cleanly (`express: Up to date at 43fca52`).
5. **AI Chat Provider Verified:** Connected **OpenRouter (`Auto (free)`)**, while no local CLI coding agents (`claude`, `codex`, `copilot`, `cursor-agent`) were present on `PATH` (`probe FAILED: Native CLI binary for win32-x64 not found`). Sustained Day 1 testing exhausted OpenRouter's `50 of 50` daily free-model quota, and remaining cases (`TC-10`, `TC-34`) completed cleanly after the `00:00 UTC` quota reset.
