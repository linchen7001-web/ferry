# 02｜Orca 多开工具安装卡

> 一句话：装好 Orca，让好几个 AI 同时在不同的「小房间」里干活，互不打架。

- **适合谁**：已经在用 Claude Code 或 Codex，想同时让多个 AI 干不同的活的人
- **需要提前有**：Claude Code 或 Codex（没有的话，AI 会按官方方式先帮你装）
- **最后核对日期**：2026-12-05
- **对应长文**：https://x.com/theNightFerry/status/2129112943786660330
- **官方来源**：下载页 https://orca.dev/download ，项目 https://github.com/stablyai/orca （MIT 协议，开源）

## 装什么

Orca 是一个桌面软件，像一栋有很多小房间的楼。每个房间里坐一个 AI（Claude Code 或 Codex），各干各的，你在一个窗口里就能看着它们。一个 AI 排队干活很慢，开好几个房间就快了。

## 👇 整段复制，丢给你的 AI

````text
帮我装好多开会话工具 Orca，全程你自己搞定，不用问我：
1. 先看我是什么系统。
   - macOS：运行 brew install --cask stablyai/orca/orca （必须写全名 stablyai/orca/orca，不能只写 orca）。如果提示没有 brew，或系统低于 macOS 13.4，就改去 orca.dev/download 下载对应芯片（Apple 芯片 / Intel）的官方安装包装好。
   - Windows / Linux：去 orca.dev/download 下载官方安装包装好（Windows 选 Windows 10/11 安装程序，Linux 选 AppImage）。
2. 确认我已经装好 Claude Code 或 Codex。没有的话，按它们各自的官方文档先装上。登录这一步只能我本人做，到这一步请停下来，一句话告诉我该点哪里、输什么，我做完你再继续。
3. 打开 Orca，新建一个测试任务，确认能看到 Claude Code 或 Codex 在里面跑起来了。
4. 出错就自己查原因修好；实在修不好，告诉我卡在哪一步、看到什么报错、我下一步该做什么。
5. 删除东西、付钱、发消息这类撤不回的事，先问我。除此之外都不用问我。
6. 最后用一句话告诉我：装好了没、怎么打开。
````

## 官方命令

| 系统 | 命令或下载页 |
|---|---|
| macOS | `brew install --cask stablyai/orca/orca` |
| Windows | 官方下载页 https://orca.dev/download ，选 Windows 10/11 x64 安装程序（ARM 电脑选 ARM64） |
| Linux | 官方下载页 https://orca.dev/download ，选 AppImage |

为什么要写全名：`stablyai/orca/orca` 的意思是「stablyai 这家的 orca 仓库里的 orca」。只写 `orca`，brew 可能找不到，或者装成别的东西。

## 装完怎么验证

- [ ] macOS 上运行 `brew list --cask stablyai/orca/orca`，能看到 `orca`；或在「应用程序」里能看到 Orca
- [ ] 能打开 Orca 的窗口
- [ ] 新建一个测试任务后，窗口里能看到 Claude Code 或 Codex 在运行（有输出、能回话）

## 出错怎么办

| 你看到的 | 大白话原因 | 怎么办 |
|---|---|---|
| `brew: command not found` | 电脑里没装 Homebrew（macOS 的软件管家） | 改走 orca.dev/download 下载 DMG 安装包 |
| 提示需要 macOS 13.4 或更高 | 系统太旧，装不了 | 升级 macOS，或先别装这个 |
| 只写 `orca` 找不到 / 装错 | 名字没写全 | 用全名 `brew install --cask stablyai/orca/orca` |
| 下载很慢或失败 | 网络问题 | 换网络或设代理后重试；或去 GitHub Releases 页下载 https://github.com/stablyai/orca/releases |
| 打开后看不到 Claude Code / Codex | 它们没装或没登录 | 先在普通终端里分别运行 `claude` 或 `codex`，登录好再回来 |
| 苹果电脑弹出安全提示（可能出现，未实测） | 系统的安全提示 | 在「系统设置 → 隐私与安全性」里允许打开（只对 Orca 这一个软件） |

## 我们核对过什么

2026-12-05 核对：orca.dev/download 页面上的 Homebrew 命令就是 `brew install --cask stablyai/orca/orca`；官方 Homebrew 仓库里的 cask 配方存在，要求 macOS 13.4 及以上。Windows、Linux 的安装过程没有在真机上跑过，请以官方下载页为准。

---
来自 Ferry · 夜渡工具箱 @theNightFerry
