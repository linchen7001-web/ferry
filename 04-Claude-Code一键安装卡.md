# 04｜Claude Code 一键安装卡

> 一句话：按官方方法装好 Claude Code（Anthropic 出的编程助手），装完能打开、能登录。

- **适合谁**：想在自己电脑的终端里用 Claude Code 的人
- **需要提前有**：一台能上网的电脑。需要一个 Claude 账号才能登录（登录必须你本人做）
- **最后核对日期**：2026-12-05
- **官方来源**：
  - 安装说明（中文）：https://code.claude.com/docs/zh-CN/setup
  - 快速入门（中文）：https://code.claude.com/docs/zh-CN/quickstart
  - 安装和登录排错（中文）：https://code.claude.com/docs/zh-CN/troubleshoot-install

## 装什么

Claude Code 是一个在「终端」（那个黑底白字的小窗口）里干活的 AI 帮手。你告诉它要改什么，它能直接在你的项目里读文件、改文件、跑命令。

官方推荐用「原生安装」：一条命令把程序装到你的用户目录里，以后会自动更新。

## 👇 整段复制，丢给你的 AI

````text
帮我按官方文档装好 Claude Code，全程你自己搞定，不用问我：
1. 先看我是什么系统，再动手。只使用下面这些官方命令，不要用过时的 npm 装法，也不要改用非官方下载地址：
   - macOS / Linux / WSL：curl -fsSL https://claude.ai/install.sh | bash
   - Windows PowerShell（提示符带 PS）：irm https://claude.ai/install.ps1 | iex
   - Windows CMD（提示符不带 PS）：curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
   如果原生安装失败，再按官方备选方法：macOS 用 brew install --cask claude-code；Windows 用 winget install Anthropic.ClaudeCode。
2. 系统最低要求按官方来：macOS 13.0 及以上，Windows 10 1809 及以上。低于这个版本就停下来告诉我，不要硬装。
3. 安装过程可能一段时间没有进度，这是正常的，等它跑完。装完打开一个新的终端窗口，运行 claude --version，应该看到版本号和 (Claude Code)。
4. 如果提示 command not found: claude，或 Windows 上说不是内部或外部命令：这是 PATH（系统找程序的路径名单）里还没有安装目录。按官方方法修好，不要重装一遍了事：
   - macOS / Linux 原生安装的位置是 ~/.local/bin/claude。先确认这个文件在。Zsh（macOS 默认）把 export PATH="$HOME/.local/bin:$PATH" 追加进 ~/.zshrc 并 source ~/.zshrc；Linux 上常用的 Bash 追加进 ~/.bashrc；macOS 上如果用的是 Bash，追加进 ~/.bash_profile（若已有 ~/.bash_login 或 ~/.profile 且没有 ~/.bash_profile，就写到已有的那个文件里）。
   - Windows 原生安装的位置是 %USERPROFILE%\.local\bin\claude.exe。PowerShell 里用官方这两行把该目录写入用户 PATH，然后让我打开一个新的终端再试：
     $currentPath = [Environment]::GetEnvironmentVariable('PATH', 'User')
     [Environment]::SetEnvironmentVariable('PATH', "$currentPath;$env:USERPROFILE\.local\bin", 'User')
5. 如果下载失败、报 403、或出现 syntax error near unexpected token '<'（下载到的其实是网页，不是安装脚本）：先按官方方法检查网络，例如 macOS/Linux 运行 curl -sI https://downloads.claude.ai/claude-code-releases/latest（PowerShell 要用 curl.exe）。若连不上或返回 403，按官方建议：换一个网络或使用代理/VPN 后重试；如果我已经有代理，先设置 HTTP_PROXY 和 HTTPS_PROXY 再跑官方安装命令。不要改用非官方安装包或来路不明的中转地址。
6. 登录只能我本人做。装好并能运行 claude --version 之后，停下来用一句话告诉我：在新终端里输入 claude，按屏幕提示在浏览器里登录。等我登录完成并告诉你之后，你再帮我确认登录成功。不要替我输入验证码、密码或账号。
7. 出错就自己对照官方排错页查原因修好；修不好就告诉我卡在哪一步、完整报错是什么、我下一步该做什么。建议最后再运行一次 claude doctor 做检查（它只看问题，不会改设置）。
8. 删除、付钱、发消息这类撤不回的事，先问我。除此之外都不用问我。
9. 最后用一句话告诉我：装好了没、怎么打开。
````

## 官方命令

| 系统 | 官方命令（推荐：原生安装） |
|---|---|
| macOS、Linux、WSL | `curl -fsSL https://claude.ai/install.sh \| bash` |
| Windows PowerShell | `irm https://claude.ai/install.ps1 \| iex` |
| Windows CMD | `curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd` |
| macOS 备选 | `brew install --cask claude-code`（不会自动更新，以后要自己 `brew upgrade claude-code`） |
| Windows 备选 | `winget install Anthropic.ClaudeCode`（不会自动更新，以后要自己 `winget upgrade Anthropic.ClaudeCode`） |

装完后打开**新的**终端窗口，运行 `claude --version`。正常会打印类似 `2.1.211 (Claude Code)` 的版本号。

PATH 修好之后也要用新窗口再试一次：已经打开的窗口还记着旧的路径名单。

## 装完怎么验证

- [ ] 新终端里运行 `claude --version`，能看到版本号和 `(Claude Code)`
- [ ] 运行 `claude doctor`，没有把安装判定为损坏（未在本机实测，以你看到的结果为准）
- [ ] 运行 `claude` 后能出现登录提示或已经进入对话（登录须你本人在浏览器里完成）

## 出错怎么办

| 你看到的 | 大白话原因 | 怎么办 |
|---|---|---|
| `command not found: claude`，或 Windows 说不是内部命令 | 程序可能装上了，但系统还找不到它（PATH 没写上） | 按上面第 4 步把 `~/.local/bin` 或 `%USERPROFILE%\.local\bin` 加进 PATH，**新开一个终端**再运行 `claude --version` |
| `syntax error near unexpected token '<'`，或报错里出现 `<!DOCTYPE html>` | 下载到的是网页，不是安装脚本。国内网络或公司网络里较常见 | 先运行 `curl -sI https://downloads.claude.ai/claude-code-releases/latest` 看能不能连上；换网络、开代理/VPN，或设置 `HTTP_PROXY` / `HTTPS_PROXY` 后重试。仍不行再用官方备选：`brew install --cask claude-code` 或 `winget install Anthropic.ClaudeCode` |
| `curl: (22) ... 403` | 下载被拒绝。可能是网络过滤，也可能是当前地区不可用 | 同上，先查网络。若提示该地区不可用，以官方「支持的国家/地区」说明为准 |
| `The token '&&' is not a valid statement separator` | 在 PowerShell 里跑了 CMD 的命令 | 改用 `irm https://claude.ai/install.ps1 \| iex` |
| `'irm' is not recognized` | 在 CMD 里跑了 PowerShell 的命令 | 改用 CMD 那条官方命令 |
| 安装命令很久没有进度 | 官方说明：下载时不显示进度 | 等它跑完，不要中途关掉 |
| Linux 安装时出现 `Killed` | 内存不够 | 先腾出内存，或换一台内存更大的机器后再装 |
| 打开 `claude` 后要登录 | 这是正常步骤，不能由 AI 代劳 | 你本人在弹出的浏览器里登录 |

## 我们核对过什么

2026-12-05 核对官方文档（中英文 setup、quickstart、troubleshoot-install）：原生安装命令就是上面三条；Homebrew / WinGet 为官方备选；PATH 修复命令来自官方排错页；`https://claude.ai/install.sh` 当前会跳转到 `downloads.claude.ai` 上的安装脚本（只核对了跳转，**没有在本机实际执行安装**）。登录、国内网络和 PATH 修复均未在真机实测。

---
来自 Ferry · 夜渡工具箱 @theNightFerry
