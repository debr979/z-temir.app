# z-temir

**English** · [繁體中文](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

z-temir is a terminal for developers: tabs, projects, macros (run your usual commands with one click), environment variables, command history, and a floating macro panel that stays on top. It runs on macOS, Windows and Linux.

![z-temir](docs/screenshots/en/main.png)

Latest version: **0.1.22c**

| Platform | Download |
|---|---|
| macOS (Apple silicon M1/M2/M3…) | [z-temir-0.1.22c-macos-arm64.zip](releases/0.1.22c/z-temir-0.1.22c-macos-arm64.zip) |
| macOS (Intel) | [z-temir-0.1.22c-macos-amd64.zip](releases/0.1.22c/z-temir-0.1.22c-macos-amd64.zip) |
| Windows (x64) | [z-temir-0.1.22c-windows-amd64.zip](releases/0.1.22c/z-temir-0.1.22c-windows-amd64.zip) |
| Windows (ARM) | [z-temir-0.1.22c-windows-arm64.zip](releases/0.1.22c/z-temir-0.1.22c-windows-arm64.zip) |
| Linux (x64) | [z-temir-0.1.22c-linux-amd64.tar.gz](releases/0.1.22c/z-temir-0.1.22c-linux-amd64.tar.gz) |

Each version's folder has the files' SHA-256 checksums in `SHA256SUMS.txt`.

## Install

- **macOS**: unzip and drag `z-temir.app` to Applications. If the first launch says Apple cannot verify the developer, go to System Settings → Privacy & Security and click "Open Anyway".
- **Windows**: unzip and run `z-temir.exe`. Needs Windows 10 1809 or later and the WebView2 Runtime (built into Windows 11).
- **Linux**: unpack and run `./install.sh` (installs to `~/.local/bin`). Needs GTK 3 and WebKitGTK 4.1, e.g. `sudo apt install libgtk-3-0 libwebkit2gtk-4.1-0`.

## Updates

### Automatic updates (0.1.18 and later)

z-temir checks for a new version at startup and every 6 hours after that. When there is one, a blue "**New version x.y.z**" button appears at the top right of the title bar:

![New version](docs/screenshots/en/update.png)

Click it, and z-temir:

1. downloads the package for your computer (the button shows the progress; keep working, nothing closes);
2. checks it against `SHA256SUMS.txt` and stops if it doesn't match;
3. asks whether to **restart now**. "Restart Now" swaps in the new version and reopens; "Cancel" turns the button green, "**Restart to Update to x.y.z**", which restarts when you click it. You don't have to restart at all: quit z-temir whenever you like and it opens as the new version next time. (0.1.21 and later; older versions restart right away)

Notes:

- When it restarts, **all tabs close** and running commands stop, so save your work first.
- To check right away, open Settings (⚙ at the top right) and click "**Check for Updates**" at the bottom.
- A new version shows up a few minutes after its release (GitHub's cache).
- z-temir needs write access to the folder it is in. On macOS, in Applications, that means an administrator account.
- On macOS, an automatically updated z-temir doesn't show the "cannot verify the developer" warning.

![Settings](docs/screenshots/en/settings.png)

Leave "Developer update token" in Settings empty. Without it, z-temir gets public updates from this repository.

### Manual update

Versions up to 0.1.17c can't update from this repository on their own, so update them by hand once:

1. download the latest version as described in "Install";
2. replace the old one (macOS: drag it to Applications and choose "Replace"; Windows: overwrite `z-temir.exe`; Linux: run `./install.sh` again).

Your settings, projects, macros and environment variables are kept.

## Usage

### Tabs

- The tabs are below the title bar; each one is a shell. Click **+** for a new tab.
- A tab is named after its current folder. A green ✓ in front means environment variables are applied to it.
- A pulsing green light means a command has been running in the tab for more than 2 seconds (e.g. `yarn dev`, `go run .`). Hover over it to see the command.
- **Drag** a tab to move it; press Esc while dragging to cancel.
- **Right-click** a tab to "Rename" it, "Use Folder Name" again, or "Close Tab".
- Turn on "Open new tabs in current folder" in Settings to start new tabs in the current tab's folder.

### Projects

The label next to "z-temir" in the title bar is the current project. Each project has its own tabs, macros and environment variables; nothing is shared.

At the top of Settings you can switch, add (＋), rename (✎) or delete projects. Other projects' tabs keep running in the background when you switch.

### Macros

The top half of the sidebar (the first button at the top right shows or hides it) holds your macros, saved commands:

- **Click** a macro to run it in the current tab. Hover to see its commands; click the pencil to edit it.
- The folder button in the header adds a folder, ＋ adds a macro. A macro can have several lines.
- Drag macros to reorder them or move them into a folder.
- **Right-click** a folder for:
  - **Run All**: runs its macros in order and stops at the first failure;
  - **Confirm before running**: asks before running;
  - **Ask if there are uncommitted changes**: warns first when the current folder's git repository has uncommitted files;
  - Rename, Duplicate, Delete.

![Folder menu](docs/screenshots/en/folder-menu.png)

A macro that asks before running shows the commands it will run. With the git check on and uncommitted changes in the current folder, it also lists the changed files:

![Uncommitted changes](docs/screenshots/en/git-check.png)

### Environment variables

The bottom half of the sidebar holds the project's environment variables (`KEY = value`). Click a row to edit it; ＋ adds one.

The ☰ menu can:

- **Apply to Current Tab**: new tabs of the project get them too from then on;
- **Revoke from Current Tab**;
- import or export a `.env` file;
- Clear All.

Applying and revoking leave no command or history entry in the terminal.

### History (0.1.19 and later)

The clock button left of the sidebar button opens the commands run in the **current project** over the last 30 days, newest first, grouped by Today, Yesterday and date, each with its time and folder.

- **Click a command** to put it in the current tab **without running it**, so you can edit it before pressing Enter. In editor mode it goes into the input box at the cursor.
- Search at the top; ↑↓ to pick, Enter to use, Esc to close.
- Each row has **Copy** and **Remove from History**; **Clear All** is at the top right.

Only the command is kept, never its output. Commands that start with a space aren't recorded, which is handy for commands with passwords or tokens. History is kept per project, only on your computer, and entries older than 30 days are deleted automatically.

For now only **zsh** (the macOS default shell) is recorded; bash, fish and PowerShell aren't yet. After updating, recording starts in new tabs.

![History](docs/screenshots/en/history.png)

### Editor mode

Set "Input mode" in Settings to "**Editor**" for an input box below the terminal, handy for multi-line commands:

- **Enter** starts a new line;
- **⌘Enter** (Ctrl+Enter on Windows/Linux) or ▶ runs it.

![Editor mode](docs/screenshots/en/composer.png)

### Floating macro panel

Turn on "**Floating macro panel**" in Settings for a small window that stays on top of others. On the left are the current project's macros (click a folder to open it); on the right, the output of the last macro run from the panel. While a command runs, the red ■ stops it.

The panel's macros run in the main window's current tab, and they ask before running the same way as in the sidebar.

Under the macros, **Tabs** lists the current project's tabs (green dot = a command is running). Click one to make it the main window's current tab — the main window stays in the background — and to show its output on the right, starting with its last lines. Macros from the panel then run there. (0.1.20 and later)

The **‹** at the output's top right folds the output away to the left, leaving the macros and tabs, and the window narrows; the stop button stays. **›** unfolds it to its earlier width. The panel takes the colours chosen in Settings. (0.1.21 and later)

![Floating macro panel](docs/screenshots/en/float.png)

### Menu bar icon (macOS, 0.1.22 and later)

While z-temir runs, a black-and-white **Z_** sits in the menu bar at the top of the screen. Its menu has:

- **Show z-temir**: brings the main window to the front;
- **Macros ›**: the current project's macros, each folder opening to the side with "Run All" first. They run in the current tab without bringing up the main window; it only comes forward when a macro asks before running or warns about uncommitted changes;
- **Tabs ›**: the current project's tabs (green dot = a command is running, check = current tab); click one to switch to it and show the main window; New Tab at the bottom;
- **Stop**: Ctrl-C to the current tab while a command runs there;
- **New version** / **Restart to Update**: only when there is one, same as the button in the title row;
- **Quit z-temir**.

If you don't want it, turn off "**Menu bar icon**" in Settings.

### Appearance

In Settings you can change:

- the appearance (System, Light, Dark);
- the colors (6 palettes);
- a terminal background image and how much it is shaded;
- the font size;
- the language (English, 繁體中文, 简体中文, 日本語).

### Keyboard shortcuts

| Action | macOS | Windows / Linux |
|---|---|---|
| New tab | ⌘T | Ctrl+Shift+T |
| Close tab | ⌘W | Ctrl+Shift+W |
| Next / previous tab | ⌘⇧] / ⌘⇧[ | Ctrl+Tab / Ctrl+Shift+Tab |
| Go to tab 1–8 | ⌘1–⌘8 | Alt+1–8 |
| Go to the last tab | ⌘9 | Alt+9 |
| Settings | ⌘, | Ctrl+, |
| Copy / paste | ⌘C / ⌘V | Ctrl+Shift+C / Ctrl+Shift+V |
| Open a link | ⌘-click | Ctrl-click |

### Opening folders with z-temir (macOS)

Like the Terminal app:

- `open -a z-temir ~/projects/web-app` opens a new tab in that folder; so does dropping a folder on z-temir's Dock icon.
- `open -a z-temir script.sh` runs the script in a new tab.

React Native's `run-ios` opens Metro this way.

## All versions

- [0.1.22c](releases/0.1.22c)
- [0.1.22b](releases/0.1.22b)
- [0.1.22a](releases/0.1.22a)
- [0.1.22](releases/0.1.22)
- [0.1.21](releases/0.1.21)
- [0.1.20](releases/0.1.20)
- [0.1.19a](releases/0.1.19a)
- [0.1.19](releases/0.1.19)
- [0.1.18](releases/0.1.18)
- [0.1.17c](releases/0.1.17c)
