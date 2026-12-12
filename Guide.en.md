# Using heyClaude

[Home](README.en.md) · [简体中文](使用说明.md) · [Download](https://github.com/CosmoFrontProject/heyclaude-releases/releases/latest) · [Release highlights](Highlights.en.md)

Claude Code runs on a Linux server. File tools and commands run on your Windows PC or Mac. The app's interface is in Chinese, so this guide gives the exact labels to look for.

## Install and update

You need SSH key access to a server. You can use a preinstalled service such as [heyclaude.io](https://heyclaude.io/) or prepare your own Linux host.

Choose a ZIP under **Assets** on the [latest release](https://github.com/CosmoFrontProject/heyclaude-releases/releases/latest).

- **Windows 10 / 11**　Choose `win32-x64.zip` for Intel or AMD and `win32-arm64.zip` for Windows on Arm. Install [Git for Windows](https://gitforwindows.org/) with Git Bash and OpenSSH. Extract the entire ZIP to a writable folder and open `heyClaude.exe`. The Windows build has no Authenticode signature and SmartScreen may warn you.
- **Mac with Apple silicon**　Choose `darwin-arm64.zip`. Unzip it and drag `heyClaude.app` into Applications. The app is self-signed and has not been notarized by Apple. Check the download source before deciding whether to allow it in System Settings → Privacy & Security.

Automatic updates verify the maintainer's signature on `release.json`, the archive size and SHA-256 hash. macOS also checks the app signature. Click the update icon in the lower left to restart, or install on quit.

## Connect a server

1. Configure your SSH alias in `~/.ssh/config` on Mac or `%USERPROFILE%\.ssh\config` on Windows. Try `ssh my-server` in Terminal or Git Bash with your own alias. Verify the host fingerprint with the administrator, test key-based sign-in and exit. The app cannot show interactive SSH prompts.
2. **Using a preinstalled service?** Keep the default mode. **Bringing your own Linux host?** Install Node.js 22+ and Podman or Docker. Check SSH socket forwarding and access to npm, a container registry and the model provider. Under Settings → About (设置 → 关于), quickly click the version number five times to reveal the run mode.
3. Go to Settings → Servers → Add SSH (设置 → 服务器 → 添加 SSH). Enter a name (名称) and the alias (SSH 主机). For your own Linux host, choose 容器（应用部署和启动）. Click Save and connect (保存并连接).

![The Add SSH form with a display name, SSH alias and Save and connect button](images/1-add-server.png)

**Claude 已登录** means you are ready. If you see 未登录 on your own server, select 登录 Claude and follow the sign-in prompts. If a preinstalled service should have been configured for you, contact its operator.

## Start a conversation

Press **Ctrl+N** on Windows or **⌘N** on Mac. Click the folder label under the message box and select a local project. Try “Find the test command in this project. Show me where it's defined without changing files.”

![Select a local project folder from the menu below the composer](images/2-choose-folder.png)

| Action | Shortcut or control |
| --- | --- |
| Send / insert a newline | Enter / Shift+Enter |
| Queue a message while Claude works | Enter. To send it into the current turn, use Ctrl+Enter or ⌘Enter. |
| Stop the current turn | Esc |
| Reference a project file | `@` |
| Browse commands | `/`, for example `/compact` |
| Ask a separate question | `/btw` followed by the question |
| Attach a file or image | Click **+** or paste. An external file may be copied into your project. Images travel with the message. |

![Conversations grouped by project on the left, chat in the middle, message box at the bottom](images/3-overview.png)

## Choose an approval mode

Open the menu at the lower right of the composer. Start with **每次询问** while you learn the tools.

| Label | Behavior |
| --- | --- |
| 每次询问 · Ask every time | Regular reads and searches can proceed. Edits and commands request approval. |
| 自动编辑 · Auto-edit | Direct edits can proceed. Shell commands request approval. |
| Auto | Claude Code or local rules decide when to ask. Native Auto can allow sensitive operations without another local prompt. |
| 计划 · Plan | Review the plan before implementation. |
| Bypass | Skips approval, including for potentially destructive operations. |

![Approval mode menu. Options may differ by version.](images/4-mode-menu.png)

On the approval card, **允许** allows once and **拒绝** declines. **本会话都允许** may authorize the entire tool for the conversation, including other commands.

![A request to run npm test](images/5-approval.png)

Open Changes (改动) with Ctrl+\ or ⌘\ and select 撤销 to undo a direct edit. Shell commands can reach outside the workspace and their effects do not appear in this panel. Keep a Git checkpoint or backup.

![The one-line HTML change and per-file undo control](images/6-changes.png)

## Work with documents and tasks

- **Check a report.** Compare text and tables across PDFs, Word documents, Excel workbooks and PowerPoint slides. Scanned PDFs require a text layer. Use Files (文件) to cross-check the source.
- **Switch conversations.** Orange dots flag requests for your attention, gray indicates work in progress and blue marks an unread result.
- **Ask on the side.** [See an example](images/8-btw.png) of `/btw`. The answer stays out of the main conversation. The request still uses model capacity.
- **Schedule a check.** Describe a recurring task and review the confirmation. Keep the app open and your computer awake.
- **Find previous work.** Search conversations with Ctrl+K or ⌘K. Use Ctrl+F or ⌘F inside a conversation.

![The document reader comparing a report and a spreadsheet](images/7-docs-and-diagram.png)

## Check a layout

In 设置 → 权限与文件, enable **让 Claude 看界面** to try the experimental preview. It is off by default. Claude can interact with a local webpage, inspect the console or request a screenshot of a named window. macOS requires Screen Recording permission for window captures.

Screenshots go to the model. Auto mode can allow a capture without a separate prompt. Close sensitive content first.

## Pair your phone

Leave your computer awake with heyClaude open. You can use the browser on your phone.

1. Connect both devices to **trusted Wi-Fi** or use [Tailscale](https://tailscale.com/download) with the same account on both. Local Wi-Fi access uses unencrypted HTTP. Tailscale also works away from home.
2. Enable phone access in 设置 → 手机访问. Check the selected address and scan the QR code with your phone. It expires in two minutes and works once. Choose 重新生成 to generate another.
3. Open a conversation to check replies, answer questions or review a command. You can add the page to your home screen. Switching between a local address and a Tailscale address requires a new pairing.

<p align="center"><img src="images/9-mobile-approval.png" width="300" alt="Phone approval request. Deny is on the left and Allow on the right."></p>

**Paired phones can approve actions on your computer.** Use your own devices and revoke a lost phone under 手机访问. By default access switches off after four hours without a phone connection. You can change the timeout. A network change can disable local access while Tailscale stays available.

## Privacy and troubleshooting

- **Data flow.** Messages, images and tool results can go to the server and model provider. Session history may remain on the server. Choose a trusted host and a narrow workspace.
- **Connection failed?** Test SSH in a terminal and check your server mode. If the fingerprint changed, verify it independently before reconnecting.
- **Phone offline?** Check that both devices can reach each other, the desktop is awake and phone access is still enabled. Try the local IP if the computer name does not resolve.
- **Disconnected?** The client will try to reconnect. Phone access works through your existing desktop session.
- **Still stuck?** Choose 反馈 in the lower-left menu. Review the diagnostics before opening [GitHub Issues](https://github.com/CosmoFrontProject/heyclaude-releases/issues). Issues are public. Remove credentials, addresses, local paths, QR codes and private messages.
