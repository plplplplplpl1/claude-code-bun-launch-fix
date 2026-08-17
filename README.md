# Claude Code Windows 版启动成 Bun？诊断与修复指南

> 症状：在 Windows 上运行 `claude`，出来的不是 Claude Code，而是 Bun 的帮助信息；`claude --version` 输出的也是 Bun 的版本号（如 `1.4.0`）。

这是 Claude Code Windows 原生二进制的一个已知问题（Anthropic 官方仓库 `anthropics/claude-code` 有多个同类 issue）。本仓库记录完整的诊断方法和三种修复方案。

---

## 症状

```powershell
PS> claude
Bun is a fast JavaScript runtime, package manager, bundler, and test runner. (1.4.0+eb835313a)

Usage: bun <command> [...flags] [...args]
...

PS> claude --version
1.4.0        # ← 应该是 2.x.x (Claude Code)
```

---

## 诊断（30 秒确认是否中招）

**第 1 步：确认命令没被劫持**

```powershell
Get-Command claude -All | Select-Object CommandType, Source
```

只要它解析到正常的安装路径（如 `~\AppData\Roaming\npm\claude.ps1` 或 `~\.local\bin\claude.exe`），就说明不是别名/劫持问题。

**第 2 步：对比"文件元数据"和"运行时行为"**

```powershell
(Get-Item "$env:APPDATA\npm\node_modules\@anthropic-ai\claude-code\bin\claude.exe").VersionInfo |
    Format-List ProductName, FileVersion, CompanyName
```

如果元数据显示 `Claude Code` / `Anthropic PBC`（看起来是正版），但运行时 `--version` 输出的是 Bun 版本号、无参数时显示 Bun 帮助——**那就是二进制损坏了**。

**判断标准**

| 现象 | 结论 |
|---|---|
| `claude --version` → `2.x.x (Claude Code)` | 正常 |
| `claude --version` → `1.x.x`，无参数显示 Bun 帮助 | 二进制损坏（只剩 Bun 外壳） |
| `claude` 报"找不到命令" | PATH 问题，与本文无关 |

---

## 根因

Claude Code 的 Windows 原生二进制使用 `bun build --compile` 打包，应用代码内嵌在 Bun 运行时里。安装或自动更新过程中下载/替换 `claude.exe` 时存在竞态条件或下载不完整，导致落盘的二进制**只剩 Bun 运行时外壳，内嵌的 Claude Code 应用缺失**。文件的 PE 版本资源仍显示 "Claude Code 2.x.x"，但运行时行为退化成裸 Bun。

官方仓库同类 issue（截至 2026-08）：

- [anthropics/claude-code#75611](https://github.com/anthropics/claude-code/issues/75611) — 2.1.204 Just opens Bun instead of claude（open，与本文症状完全一致）
- [anthropics/claude-code#69884](https://github.com/anthropics/claude-code/issues/69884) — claude.exe installs as plain Bun v1.4.0（closed）
- [anthropics/claude-code#63402](https://github.com/anthropics/claude-code/issues/63402) — Auto-update shipped a binary that boots into Bun's CLI（closed）
- 其他同类：#67801、#43023、#40544（均 closed）

---

## 修复方案

### 方案 A：直接替换二进制（推荐）

**优点**：不用关掉正在运行的 claude 会话，几行命令搞定，且旧文件保留可回滚。

**关键原理**：Windows 不允许覆盖/删除**正在运行**的 exe（所以 `npm install` 会报 `EBUSY`），但**允许改名**。官方自动更新正是利用这一点：先把旧文件改名，再放入新文件。

```powershell
# 1. 下载平台二进制包（npm 包 @anthropic-ai/claude-code-win32-x64 内就是真实 claude.exe）
$url = npm view @anthropic-ai/claude-code-win32-x64 dist.tarball
curl.exe -L -o win32.tgz $url
tar -xzf win32.tgz
# 解压后 package\claude.exe 即真实二进制（约 320MB）

# 2. 先验证新二进制是好的，再替换
.\package\claude.exe --version    # 应输出 2.x.x (Claude Code)

# 3. 替换（旧文件改名保留，可回滚）
cd "$env:APPDATA\npm\node_modules\@anthropic-ai\claude-code\bin"   # npm 安装路径
# 如果是官方脚本安装的，路径改为 $env:USERPROFILE\.local\bin
Rename-Item claude.exe claude.exe.broken
Copy-Item "<上一步解压出的 package\claude.exe 的完整路径>" claude.exe

# 4. 验证
claude --version    # 应输出 2.x.x (Claude Code)
```

### 方案 B：官方安装脚本重装

```powershell
irm https://claude.ai/install.ps1 | iex
```

适合 `.local\bin` 安装方式。若重装后仍是裸 Bun，改用方案 A。

### 方案 C：npm 重装

```powershell
npm install -g @anthropic-ai/claude-code@latest --force
```

**注意**：如果当前正有 claude 会话在运行，npm 会报 `EBUSY: resource busy or locked`（exe 被占用）。需要先退出所有 claude 进程，或改用方案 A。

---

## 验证清单

- [ ] `claude --version` 输出 `2.x.x (Claude Code)`（而不是 `1.x`）
- [ ] 无参数运行 `claude` 进入 Claude Code 交互界面
- [ ] 新旧版本各用几天确认稳定后，删除 `claude.exe.broken` 备份（约 300MB）

---

## 附：2.1.233+ 的 npm 包结构变化（排查时有用）

新版 npm 包变成了"壳包"结构：

- `@anthropic-ai/claude-code` 本体很小，`bin/claude.exe` 只是约 500 字节的占位符，postinstall 脚本 `install.cjs` 负责放置真实二进制
- 真实二进制在 optionalDependencies：`@anthropic-ai/claude-code-win32-x64`（约 320MB）
- postinstall 通过硬链接把依赖包里的二进制放到 `bin/claude.exe`

因此排查时注意两种不同的坏法：

| 现象 | 原因 |
|---|---|
| `bin/claude.exe` 只有几百字节，运行报错 | optionalDependencies 没装上（`--omit=optional` 或下载失败），重装依赖即可 |
| `bin/claude.exe` 有几百 MB，元数据是 Claude Code，运行却是 Bun | 本文所述：二进制本身损坏，用方案 A/B/C 替换 |

---

## 许可

本仓库仅包含文档，欢迎随意引用、转载、提 PR 补充其他案例。
