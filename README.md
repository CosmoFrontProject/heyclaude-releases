<p align="center"><b>简体中文</b>　·　<a href="README.en.md">English</a></p>

<h1 align="center"><img src="images/cover-zh.png" width="100%" alt="heyClaude · 在电脑上改代码，用手机确认下一步"></h1>

<p align="center">
  <strong><a href="https://github.com/CosmoFrontProject/heyclaude-releases/releases/latest">下载&nbsp;↗</a></strong> &middot; <a href="使用说明.md">图文教程</a> &middot; <a href="使用说明.md#手机访问">手机配对</a> &middot; <a href="更新说明.md">更新亮点</a> &middot; <a href="https://github.com/CosmoFrontProject/heyclaude-desktop">源代码</a>
</p>

**heyClaude** 是 Windows 和 macOS 上的 Claude Code 桌面客户端。用 SSH 连上服务器，选中电脑里的项目，就能让 Claude 改代码、跑测试、读报表。离开书桌后，用手机浏览器接着聊，不用再装一个 App。

## 从改一行代码开始

> 给登录页加一个「记住我」选项，先让我看看改动，再跑测试。

在电脑上对照代码差异。切到「每次询问」后，如果 Claude 请求运行 `npm test`，你可以在手机上看清命令，再决定允许或拒绝。电脑需要保持唤醒，客户端也要开着。

<p align="center">
  <a href="images/6-changes.png"><img src="images/6-changes.png" width="80%" alt="桌面端对话和登录页的代码差异"></a>
  <a href="images/9-mobile-approval.png"><img src="images/9-mobile-approval.png" width="18%" alt="手机上审核 npm test 命令"></a>
</p>

## 选择安装包

[打开最新版下载页](https://github.com/CosmoFrontProject/heyclaude-releases/releases/latest)，在 **Assets** 里按文件名结尾选择 ZIP。使用前需要一台可通过 SSH 连接的 heyClaude 服务器。

| 你的电脑 | 文件名结尾 | 安装方法 |
| --- | --- | --- |
| Windows 10 / 11 · Intel 或 AMD | `win32-x64.zip` | 先装 [Git for Windows](https://gitforwindows.org/)，完整解压到可写目录，运行 `heyClaude.exe`。 |
| Windows 10 / 11 · Arm | `win32-arm64.zip` | 同上。 |
| Mac · Apple 芯片 | `darwin-arm64.zip` | 解压，将 `heyClaude.app` 拖进「应用程序」。 |

**首次打开**　Mac 版使用自签证书，未经 Apple 公证。Windows 版没有 Authenticode 签名，系统可能提示风险。请确认下载来源后再继续。[安装与更新说明](使用说明.md#安装与更新)

1. **连接服务器**　在终端确认 SSH 主机指纹并测试密钥登录。打开「设置 → 服务器 → 添加 SSH」，填写名称和 SSH 别名，点击「保存并连接」。[预装服务与自建主机](使用说明.md#连接服务器)
2. **选一个文件夹**　按 <kbd>Ctrl</kbd> + <kbd>N</kbd> 或 <kbd>⌘</kbd> + <kbd>N</kbd>，点输入框下方的文件夹标签，选本机项目。
3. **发出第一条消息**　试试「读一下这个项目的 README，告诉我怎么启动和测试，先不要改文件」。

## 还可以这样用

| 场景 | 可以直接发给 Claude 的话 |
| --- | --- |
| [核对文档](images/7-docs-and-diagram.png) | 对照季度报告和 Excel，标出对不上的数字，告诉我在哪一页、哪张表。 |
| [临时问一句](images/8-btw.png) | `/btw 这个项目用哪个命令跑单个测试？` |
| [检查界面](使用说明.md#检查界面) | 打开本地预览，把窗口缩到手机宽度，看看导航栏有没有挤到第二行。 |

## 数据与反馈

文件工具和命令在你的电脑上运行。对话与工具结果会发到服务器和模型服务，可能包含代码、截图和命令输出。Shell 命令可以访问所选文件夹之外的内容。初次使用建议选「每次询问」，先用 Git 保存当前工作。[了解审批模式](使用说明.md#审批模式)

这里提供安装包、教程和发布记录。想自己编译或参与开发，可以查看 [heyClaude 源码与构建指南](https://github.com/CosmoFrontProject/heyclaude-desktop#从源码运行)。提交 [公开反馈](https://github.com/CosmoFrontProject/heyclaude-releases/issues) 前，请移除密钥、主机地址、私人路径和对话内容。

[分享项目](https://github.com/CosmoFrontProject/heyclaude-releases) · [下载分享图](images/social-preview.png) · [English](README.en.md)
