# 结界 Barrier

[中文](#中文) | [English](#english)

> **说明：** 本公开仓库仅包含产品介绍与截图，**不包含**应用程序源码。发布页上 GitHub 自动附带的 Source code 压缩包也只是这些文件。
>
> **Note:** This public repository contains product documentation and screenshots only — **not** the application source code. The Source code archives GitHub attaches to Releases are the same files.

![结界主界面 / Barrier home](screenshots/home.png)

---

## 中文

**为全球化工作，提供稳定纯净的网络环境。**

无论是使用 AI 工具、跨境远程协作、开展外贸业务，还是边旅行边工作，结界都会在连接前核验环境，让每一次连接稳定、干净。

先检测环境，再核验静态住宅 IP，然后连接。

### 适合谁

- AI 工具用户
- 跨境办公与远程协作
- 数字游民
- 外贸团队

### 主要能力

| 能力               | 说明                                                                 |
| ------------------ | -------------------------------------------------------------------- |
| 环境检测           | 一键检查系统与账号环境，发现不一致或风险设置时给出清晰的修复建议。   |
| 网络诊断           | 实时查看连接状态与网络质量，发现异常时协助恢复稳定连接。             |
| 泄漏核验           | 对连接与运行环境进行多维核验，切换前后均可核验，并可导出报告。       |
| 流量管控与网络防护 | 启动和切换期间保持网络保护，只有在环境确认安全后才恢复连接。         |
| 指纹浏览器         | 为每个账号提供独立的浏览器工作区，减少账号之间的数据和状态相互影响。 |
| 痕迹与磁盘清理     | 清理使用留下的缓存、状态和临时文件，敏感数据需二次确认。             |
| 多账号管理         | 为每个账号绑定独立的使用环境，一键切换并恢复对应的本地状态。         |
| 静态住宅 IP（SIP） | 支持平台线路或自定义线路接入，启动前自动核验使用环境是否一致。       |

### 启动流程

点击启动后，结界依次执行四个环节，在环境核验通过前始终保持网络保护：

1. **环境接管**：准备账号专属连接并建立安全通道。
2. **环境扫描**：检查系统与账号环境，识别可能影响使用的异常设置。
3. **网络隔离**：开启网络保护并确认当前连接与账号环境保持一致。
4. **安全放行**：确认各项检查通过后，自动恢复正常网络连接。

连接不可用时，结界会保持网络保护并暂停相关应用的连接，避免意外直连。

### 你的数据

- **凭据留在本机**：代理与静态住宅 IP 的凭据保存在系统钥匙串或凭据管理器中，不会上传。
- **服务端只存必要信息**：保存到服务端的账号只包含名称、国家和静态住宅 IP 链接，不含密码。
- **报告由你决定**：环境报告保存在你的电脑上，只有你同意时才会上传。
- **日志脱敏**：导出内容在离开应用前会先处理敏感信息。

### 截图

| 环境检测                                                     | 多账号管理                              | 指纹浏览器                             |
| ------------------------------------------------------------ | --------------------------------------- | -------------------------------------- |
| ![环境检测(仅显示问题项)](screenshots/environment-check.png) | ![多账号管理](screenshots/accounts.jpg) | ![指纹浏览器](screenshots/browser.jpg) |

### 下载与安装

安装包发布在本仓库的 [Releases](https://github.com/naturean798/stealth-cc/releases/latest) 页面，请按系统和芯片选择：

| 系统                         | 安装包                      |
| ---------------------------- | --------------------------- |
| Windows（64 位）             | 文件名以 x64-setup.exe 结尾 |
| macOS · Apple 芯片（M 系列） | 文件名以 arm64.pkg 结尾     |
| macOS · Intel 芯片           | 文件名以 x86_64.pkg 结尾    |

- 不确定 Mac 的芯片类型：点击屏幕左上角苹果菜单 › 关于本机，“芯片”一栏显示 Apple M 系列即选 Apple 芯片版本，显示 Intel 即选 Intel 版本。
- macOS 安装包会请求一次管理员权限，把结界安装到“应用程序”文件夹，并同时安装后台服务。
- 如果 macOS 提示无法验证开发者：先关闭提示，打开 系统设置 › 隐私与安全性，点击“仍要打开”，再次打开安装包即可。
- 指纹浏览器在 Apple 芯片的 Mac 上提供完整指纹能力；Intel 芯片的 Mac 使用不含指纹能力的独立浏览器，客户端会在使用前说明。
- 暂不支持 Linux。

### 账号与套餐

- **免费**：选择节点与测速，严格模式、规则与日志；登录后可使用账号、痕迹与磁盘清理。
- **VIP 或 SVIP 会员**：启动（环境核验、连接核验与网络保护）、环境检测与一键修复、自有静态住宅 IP 与机场、指纹浏览器、托管账号与平台静态住宅 IP（按套餐）、环境报告与导出。

套餐、价格与使用文档请访问官网：[www.openai-sg.com](https://www.openai-sg.com)

---

## English

**A stable, clean network for work across borders.**

Whether you use AI tools, collaborate remotely across borders, run a trade business or work while you travel, Barrier verifies the environment before it connects, so every connection stays stable and clean.

Check the environment. Verify the Static Residential IP. Then connect.

### Built for

- AI tool users
- Cross-border and remote work
- Digital nomads
- Global trade teams

### What Barrier does

| Capability                             | What it does                                                                                                                       |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Environment checks                     | Checks the system and account environment, then shows clear repair suggestions for settings that do not match.                     |
| Network diagnostics                    | Shows connection health and network quality, and helps recover a stable connection when a problem appears.                         |
| Leak verification                      | Runs independent checks across the connection and local environment, before and after a switch, with an exportable report.         |
| Traffic control and network protection | Keeps traffic protected during a Start or an environment switch, and restores the connection only after the checks pass.           |
| Isolated browsers                      | Provides an independent browser workspace for each account, reducing cross-account state and data mixing.                          |
| Trace and disk cleanup                 | Cleans account-related caches, state and temporary files; sensitive data needs your confirmation.                                  |
| Multi-account management               | Gives each account its own environment; switching restores the matching local state and warns when the environment does not match. |
| Static Residential IPs (SIP)           | Use a platform route or add your own; Barrier checks the environment before starting.                                              |

### How a Start works

Pressing Start runs four stages in order. Traffic stays protected until the environment checks pass:

1. **Route**: prepares the account's protected connection.
2. **Check**: checks the system and account environment for mismatches.
3. **Network**: enables network protection and confirms the connection state.
4. **Verify**: releases the connection after the required checks pass.

If the connection is unavailable, Barrier keeps protection active and pauses related app connections to prevent accidental direct access.

### Your data

- **Credentials stay local**: proxy and Static Residential IP credentials are stored in the system keychain or Credential Manager and never uploaded.
- **Metadata only on the server**: accounts saved to the server hold names, countries and Static Residential IP links, not passwords.
- **Reports by consent**: environment reports are saved on your computer and uploaded only when you agree.
- **Masked logs**: exports process sensitive information before it leaves the app.

### Screenshots

| Environment checks                                       | Multi-account management                              | Isolated browsers                             |
| -------------------------------------------------------- | ----------------------------------------------------- | --------------------------------------------- |
| ![Environment checks](screenshots/environment-check.png) | ![Multi-account management](screenshots/accounts.jpg) | ![Isolated browsers](screenshots/browser.jpg) |

### Download and install

Installers are published on this repository's [Releases](https://github.com/naturean798/stealth-cc/releases/latest) page. Pick the one for your system and chip:

| System                           | Installer                        |
| -------------------------------- | -------------------------------- |
| Windows (64-bit)                 | The file ending in x64-setup.exe |
| macOS · Apple silicon (M series) | The file ending in arm64.pkg     |
| macOS · Intel                    | The file ending in x86_64.pkg    |

- Not sure which Mac you have? Open the Apple menu › About This Mac: "Chip" shows Apple M-series for Apple silicon, or Intel.
- The macOS installer asks for administrator rights once, installs Barrier in the Applications folder and sets up its background service in the same step.
- If macOS says it cannot verify the developer, close the message, open System Settings › Privacy & Security, click "Open Anyway", then open the installer again.
- The isolated browser has full fingerprint features on Apple silicon Macs; Intel Macs get an isolated browser without fingerprint features, and the client says so before use.
- Linux is not supported.

### Accounts and plans

- **Free**: node selection and speed tests, Strict Mode, rules and logs; signed in, account, trace and disk cleanup.
- **VIP or SVIP plan**: Start (environment checks, connection verification and network protection), environment checks with one-click fixes, Static Residential IPs and airports of your own, isolated browsers, managed accounts and platform Static Residential IPs (by plan), environment reports and export tools.

Plans, pricing and documentation: [www.openai-sg.com](https://www.openai-sg.com)
