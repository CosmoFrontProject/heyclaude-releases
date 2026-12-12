<p align="center"><a href="README.md">简体中文</a>　·　<b>English</b></p>

<h1 align="center"><img src="images/cover-en.png" width="100%" alt="heyClaude · Claude Code on your server. Tools on your computer."></h1>

<p align="center">
  <strong><a href="https://github.com/CosmoFrontProject/heyclaude-releases/releases/latest">Download&nbsp;↗</a></strong> &middot; <a href="Guide.en.md">Guide</a> &middot; <a href="#choose-a-download">Platforms</a> &middot; <a href="Highlights.en.md">Updates</a> &middot; <a href="https://github.com/CosmoFrontProject/heyclaude-desktop/blob/main/README.en.md">Source code</a>
</p>

**Use Claude Code over SSH without moving your repo or reinstalling your project dependencies on the server.**

Open **heyClaude** on Windows or macOS, connect to a Linux server and select your local project folder. Keep working in your usual editor. Claude can pick up your saved changes before you commit and run the tests on your computer.

[![heyClaude edits a local project and runs the tests. The Changes panel shows the diff.](images/6-changes.png)](images/6-changes.png)

<p align="center"><sub>Claude edits the same files you have open in your editor. Click to see the diff.</sub></p>

## Choose a download

Open the [latest release](https://github.com/CosmoFrontProject/heyclaude-releases/releases/latest) and find the matching ZIP under **Assets**. You'll need SSH access to a heyClaude server. The desktop interface is in Chinese. The [English guide](Guide.en.md) includes the exact labels to look for.

| Computer | Filename ends in | Install |
| --- | --- | --- |
| Windows 10 / 11 · Intel or AMD | `win32-x64.zip` | Install [Git for Windows](https://gitforwindows.org/), extract the entire ZIP to a writable folder and open `heyClaude.exe`. |
| Windows 10 / 11 · Arm | `win32-arm64.zip` | Follow the same steps as for x64. |
| Mac · Apple silicon | `darwin-arm64.zip` | Unzip and drag `heyClaude.app` into Applications. |

**First launch**　The Mac build is self-signed and unnotarized. The Windows build has no Authenticode signature. You may see a warning from your operating system. Verify the download source before proceeding. [Installation and updates](Guide.en.md#install-and-update)

1. **Connect.** Verify the SSH host fingerprint and test key-based sign-in in a terminal. Open Settings → Servers → Add SSH (设置 → 服务器 → 添加 SSH). Enter a name and SSH alias, then click 保存并连接. [Preinstalled and self-managed hosts](Guide.en.md#connect-a-server)
2. **Pick a folder.** Press <kbd>Ctrl</kbd> + <kbd>N</kbd> or <kbd>⌘</kbd> + <kbd>N</kbd>. Click the folder name under the message box and choose your local project.
3. **Try a first message.** “Read the README and tell me how to start the app and run the tests. Leave the files unchanged.”

## Three more things to try

| Task | Try this prompt |
| --- | --- |
| [Check a report](images/7-docs-and-diagram.png) | Compare the quarterly PDF with the spreadsheet. List mismatched figures with their page and sheet names. |
| [Ask a quick question](images/8-btw.png) | `/btw How do I run just one test in this project?` |
| [Check a layout](Guide.en.md#check-a-layout) | Open the local preview at phone width and check whether the navigation wraps onto a second line. |

[Pair a phone](Guide.en.md#pair-your-phone) to follow progress and review commands away from your desk. Keep heyClaude running and your computer awake.

## Data and feedback

File tools and commands run on your computer. Messages and tool results go to the server and model service, and can include code, screenshots and command output. Shell commands can access files outside the chosen folder. Start with **Ask every time** (每次询问) and save a Git checkpoint. [Approval modes](Guide.en.md#choose-an-approval-mode)

This repository hosts downloads, guides and release notes. To build the app or contribute, see [the source repository](https://github.com/CosmoFrontProject/heyclaude-desktop/blob/main/README.en.md#run-from-source). [Issues are public](https://github.com/CosmoFrontProject/heyclaude-releases/issues). Remove credentials, server addresses, personal paths and private conversations before submitting feedback.

[Share this project](https://github.com/CosmoFrontProject/heyclaude-releases/blob/main/README.en.md) · [Share image](images/social-preview.png) · [简体中文](README.md)
