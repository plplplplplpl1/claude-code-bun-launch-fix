# Claude Code Windows 版启动成 Bun？诊断与修复指南

> **症状**：在 Windows 上运行 `claude`，出来的不是 Claude Code，而是 Bun 的帮助信息；`claude --version` 输出的也是 Bun 的版本号（如 `1.4.0`）。
>
> 这是 Claude Code Windows 原生二进制的**已知问题**（Anthropic 官方仓库 `anthropics/claude-code` 有多个同类 issue，本仓库创建于 2026-08-17）。本文档记录完整的诊断方法、根因分析和三种修复方案，全部经过实机验证。

## 目录

- [症状](#症状)
- [快速自检（30 秒）](#快速自检30-秒)
- [完整诊断步骤](#完整诊断步骤)
- [根因深入分析](#根因深入分析)
- [修复方案 A：直接替换二进制（推荐）](#修复方案-a直接替换二进制推荐)
- [修复方案 B：官方安装脚本重装](#修复方案-b官方安装脚本重装)
- [修复方案 C：npm 重装](#修复方案-cnpm-重装)
- [修复后验证与回滚](#修复后验证与回滚)
- [附：2.1.233+ 的 npm 包结构变化](#附21233-的-npm-包结构变化)
- [FAQ](#faq)
- [相关 issue 汇总](#相关-issue-汇总)

---

## 症状

### 无参数运行 `claude`

```powershell
PS> claude
Bun is a fast JavaScript runtime, package manager, bundler, and test runner. (1.4.0+eb835313a)

Usage: bun <command> [...flags] [...args]

Commands:
  run       ./my-script.ts       Execute a file with Bun
            lint                 Run a package.json script
  test                           Run unit tests with Bun
  x         vite                 Execute a package binary (CLI), installing if needed (bunx)
  repl                           Start a REPL session with Bun
  exec                           Run a shell script directly with Bun
  install                        Install dependencies for a package.json (bun i)
  add       tailwindcss          Add a dependency to package.json (bun a)
  ...
  <command> --help               Print help text for command.
```

### `--version` 输出 Bun 版本

```powershell
PS> claude --version
1.4.0        # ← 正常应该是 2.x.x (Claude Code)
```

### 关键特征

| 特征 | 说明 |
|---|---|
| 文件体积 | 损坏的 exe 通常有几百 MB（实测 307MB），不是几百字节的占位符，所以容易误以为"装好了" |
| 文件元数据 | PE 版本资源仍显示 "Claude Code 2.x.x / Anthropic PBC"，看起来像正版 |
| 运行时行为 | 却是裸 Bun 运行时：`--version` 输出 Bun 版本、无参数显示 Bun 帮助 |
| 出现时机 | 通常在安装/更新后突然出现，之前可能一切正常 |

---

## 快速自检（30 秒）

**第 1 步：确认命令没被劫持**

```powershell
Get-Command claude -All | Select-Object CommandType, Source, Definition
```

预期看到它解析到正常的安装路径，例如：

- npm 安装：`C:\Users\<用户名>\AppData\Roaming\npm\claude.ps1` / `claude.cmd`
- 官方脚本安装：`C:\Users\<用户名>\.local\bin\claude.exe`

如果解析到以上路径 → 说明不是别名/劫持问题，继续第 2 步。

**第 2 步：对比"文件元数据"和"运行时行为"**

npm 安装路径（本文后续以它为例）：

```powershell
(Get-Item "$env:APPDATA\npm\node_modules\@anthropic-ai\claude-code\bin\claude.exe").VersionInfo |
    Format-List ProductName, FileVersion, CompanyName
```

官方脚本安装路径则改为 `$env:USERPROFILE\.local\bin\claude.exe`。

**第 3 步：直接运行 exe，绕开一切脚本层**

```powershell
& "$env:APPDATA\npm\node_modules\@anthropic-ai\claude-code\bin\claude.exe" --version
```

**判断标准**

| 现象 | 结论 |
|---|---|
| 输出 `2.x.x (Claude Code)` | 二进制正常，若命令仍异常则是 PATH/别名问题 |
| 输出 `1.x.x`（如 `1.4.0`），无参数时显示 Bun 帮助 | **二进制损坏，只剩 Bun 外壳**（本文所述问题） |
| 报"找不到命令 / 无法识别" | PATH 未配置，与本文无关 |
| exe 只有几百字节 | optionalDependencies 未安装，见[包结构变化](#附21233-的-npm-包结构变化) |

---

## 完整诊断步骤

如果快速自检无法定位，按以下顺序逐项排查（每项都附预期输出）：

### 1. 检查命令解析链

```powershell
Get-Command claude -All
where.exe claude
```

排查是否有同名程序抢先（cmd.exe 中 `.exe` 优先级高于 `.cmd`/`.ps1`；如果 `~\.local\bin` 和 npm 目录都装了 claude，PATH 顺序决定谁生效）。

### 2. 检查 PowerShell 别名和 profile 是否劫持

```powershell
Get-Alias claude -ErrorAction SilentlyContinue
Test-Path $PROFILE
Select-String -Path $PROFILE -Pattern "claude"   # 仅当 profile 存在时
```

如果 profile 里有 `Set-Alias claude bun` 之类的行，删掉即可，与本文无关。

### 3. 检查二进制本身

```powershell
# 文件大小（损坏的通常几百 MB）
(Get-Item "$env:APPDATA\npm\node_modules\@anthropic-ai\claude-code\bin\claude.exe").Length

# PE 元数据（损坏的仍显示 Claude Code，具有迷惑性）
(Get-Item "...\claude.exe").VersionInfo | Format-List *

# 运行时行为（决定性证据）
& "...\claude.exe" --version
```

**元数据正常 + 运行时是 Bun = 二进制损坏，这是决定性判断。**

### 4. 记录坏文件留证（可选）

```powershell
Copy-Item "...\claude.exe" "...\claude.exe.broken-$(Get-Date -Format yyyyMMdd)"
```

修复前留个备份，出问题可回滚。

---

## 根因深入分析

### 为什么 Claude Code 的 exe 里会有 Bun

Claude Code 的 Windows 原生二进制使用 **`bun build --compile`** 打包：应用代码（JS）内嵌在 Bun 运行时里，编译成一个独立的 exe。正常运行流程是：exe 启动 → 内嵌的 Claude Code 入口加载 → 进入交互界面。

### 损坏是怎么发生的

当落盘的 exe **只剩 Bun 运行时外壳、内嵌的应用入口缺失**时，Bun 找不到应用代码，就退化为默认 CLI 行为——打印自己的帮助和版本。

已知的损坏环节（综合官方 issue 结论）：

1. **自动更新竞态**：官方安装器/自动更新在替换 `claude.exe` 时存在竞态条件，新文件没写完就被当作完成（issue #69884 的分析）
2. **下载不完整**：安装时网络中断/代理异常，二进制被截断
3. **发布环节出错**：某些版本发布时平台包本身就打成了裸 Bun（issue #63402、#26186、#55520 均报告过发布侧问题）

### 为什么文件元数据"看起来正常"

`bun build --compile` 会把应用版本信息写进 PE 版本资源。损坏的二进制虽然丢了内嵌应用，但 PE 元数据区还在，所以：

- 任务管理器、`Get-ItemProperty` 显示 "Claude Code 2.1.228 / Anthropic PBC"
- 实际运行却输出 Bun 1.4.0

**不要被文件属性骗了，`--version` 的运行时输出才是真相。**

### 受影响版本（据公开 issue 汇总）

| 报告版本 | 来源 issue | 备注 |
|---|---|---|
| 2.1.126 | [#55520](https://github.com/anthropics/claude-code/issues/55520) | npm 包直接发了裸 Bun 二进制 |
| 2.1.154 → 2.1.156 | [#63402](https://github.com/anthropics/claude-code/issues/63402) | 自动更新推送坏二进制，症状与本文完全一致 |
| 2.1.175 | [#67801](https://github.com/anthropics/claude-code/issues/67801) | Windows 上启动为 Bun |
| 2.1.185 | [#69884](https://github.com/anthropics/claude-code/issues/69884) | claude.exe 安装成 plain Bun v1.4.0 |
| 2.1.204 | [#75611](https://github.com/anthropics/claude-code/issues/75611) | 与本仓库创建时的案例完全一致（Bun 1.4.0） |
| 2.1.228 | 本仓库实机案例 | npm 安装，exe 307MB，元数据 2.1.228.0，运行时 Bun 1.4.0 |

不同案例中损坏二进制的 Bun 版本不同（1.3.14、1.4.0 等），与 Claude Code 版本无固定对应关系，判断时以"输出的是不是 `2.x.x (Claude Code)`"为准。

---

## 修复方案 A：直接替换二进制（推荐）

**优点**：不用关掉正在运行的 claude 会话；几行命令搞定；旧文件保留可回滚；对国内网络友好（走 npmmirror）。

**核心原理**：Windows 不允许**覆盖/删除**正在运行的 exe（所以直接重装会报 `EBUSY`），但**允许改名**。官方自动更新正是这么干的：旧文件改名 → 新文件落盘 → 下次启动用新文件。本方案手动复刻这个过程。

### 步骤详解

**① 下载平台二进制包**

真实二进制在 npm 包 `@anthropic-ai/claude-code-win32-x64` 里（ARM 设备用 `claude-code-win32-arm64`）：

```powershell
# 查询包信息和下载地址
npm view @anthropic-ai/claude-code-win32-x64 version          # 当前版本号
npm view @anthropic-ai/claude-code-win32-x64 dist.tarball     # tarball 下载地址

# 下载并解压（Windows 10/11 自带 tar）
cd $env:TEMP
curl.exe -L -o win32.tgz "https://registry.npmmirror.com/@anthropic-ai/claude-code-win32-x64/-/claude-code-win32-x64-<版本号>.tgz"
tar -xzf win32.tgz
# 解压后 $env:TEMP\package\claude.exe 即真实二进制（约 320MB）
```

> 国内网络建议用 npmmirror 地址（上面示例）；海外可直接用 `https://registry.npmjs.org/...` 或让 `npm view` 返回的地址。tarball 大小约 100MB，解压后约 320MB。

**② 先验证新二进制，再动手替换**

```powershell
& "$env:TEMP\package\claude.exe" --version
# 必须输出：2.x.x (Claude Code)
# 如果输出 1.x.x，说明下载的包本身也有问题，换版本号重试或改用方案 B
```

**③ 替换（旧文件改名保留）**

先确认你的安装路径是哪种：

| 安装方式 | 路径 |
|---|---|
| npm 全局安装 | `$env:APPDATA\npm\node_modules\@anthropic-ai\claude-code\bin` |
| 官方脚本安装 | `$env:USERPROFILE\.local\bin` |

```powershell
# npm 安装路径（按实际调整）
cd "$env:APPDATA\npm\node_modules\@anthropic-ai\claude-code\bin"

Rename-Item claude.exe claude.exe.broken            # 改名：允许，即使正在运行
Copy-Item "$env:TEMP\package\claude.exe" claude.exe # 放入新二进制
```

**④ 验证**

```powershell
claude --version
# 应输出：2.x.x (Claude Code)
```

**⑤ 清理**

```powershell
Remove-Item "$env:TEMP\win32.tgz", "$env:TEMP\package" -Recurse -Force
```

`.broken` 备份先保留（约 300MB），确认新版稳定运行几天后再删。

### 方案 A 常见报错

| 报错 | 原因 | 处理 |
|---|---|---|
| `Rename-Item: 文件被占用` | 极端情况下杀毒软件等持有句柄 | 临时退出所有 claude 进程再改名（改名后当前会话会断，属正常） |
| 下载的 tarball 只有几十 KB | 镜像返回了错误页/重定向没跟上 | 用 `curl.exe -L -v` 检查重定向链，或换 npmjs 源 |
| 新二进制 `--version` 也是 1.x | 该版本的平台包本身就是坏的 | 换一个版本号重试（如上一个稳定版） |

---

## 修复方案 B：官方安装脚本重装

```powershell
irm https://claude.ai/install.ps1 | iex
```

- 适合 `.local\bin` 安装方式的用户
- 脚本会重新下载官方二进制并重设 launcher
- 如果重装后仍是裸 Bun（说明当前发布渠道的二进制还是坏的），改用方案 A 并换一个版本号
- 国内网络直连 `claude.ai` 可能较慢或失败，需要代理时注意代理是否篡改/截断了大文件下载

---

## 修复方案 C：npm 重装

```powershell
npm install -g @anthropic-ai/claude-code@latest --force
```

**适用场景**：没有正在运行的 claude 会话（比如刚开机、已退出所有终端里的 claude）。

**为什么必须有"没有运行中的会话"这个前提**：

npm 重装会先 `rename` 整个包目录。Windows 下**正在运行的 exe 会锁定自身文件**，目录里存在被锁文件时，重命名整个目录失败，于是报：

```
npm error code EBUSY
npm error syscall rename
npm error path C:\Users\<用户名>\AppData\Roaming\npm\node_modules\@anthropic-ai\claude-code
npm error errno -4082
npm error EBUSY: resource busy or locked
```

所以：

1. 如果报 EBUSY → 退出所有 claude 会话后重跑，或改用方案 A
2. 重装完成后验证 `claude --version`
3. 国内网络建议先配镜像：`npm config set registry https://registry.npmmirror.com`

---

## 修复后验证与回滚

### 验证清单

- [ ] `claude --version` 输出 `2.x.x (Claude Code)`（而不是 `1.x`）
- [ ] 无参数运行 `claude` 进入 Claude Code 交互界面
- [ ] 新开 PowerShell/cmd 窗口测试（避免旧环境变量缓存干扰）
- [ ] 稳定使用几天后，删除 `.broken` 备份释放约 300MB

### 回滚方法

```powershell
cd "$env:APPDATA\npm\node_modules\@anthropic-ai\claude-code\bin"   # 按实际路径
Rename-Item claude.exe claude.exe.new-broken
Rename-Item claude.exe.broken claude.exe
```

### 关于正在运行的会话

修复过程**不会影响正在运行的 claude 会话**：进程加载的是内存中的镜像，磁盘文件被改名/替换不影响它继续工作（官方 issue #63402 也确认了这一点）。新开的终端才会使用新二进制。

---

## 附：2.1.233+ 的 npm 包结构变化

新版 npm 包改成了"壳包"结构，排查时理解它很有用：

### 结构

| 包 | 内容 | 大小 |
|---|---|---|
| `@anthropic-ai/claude-code`（壳包） | `bin/claude.exe` 占位符（约 500 字节）+ `install.cjs` + `cli-wrapper.cjs` | 约 25KB |
| `@anthropic-ai/claude-code-win32-x64`（平台包，optionalDependency） | 真实 `claude.exe` | 约 320MB |

### 安装流程

1. npm 安装壳包，`bin/claude.exe` 先落一个 500 字节占位符
2. postinstall 执行 `install.cjs`：按平台找到平台包（`win32-x64` / `win32-arm64` / `linux-x64` / `darwin-arm64` 等），把真实二进制**硬链接**（失败则复制）到 `bin/claude.exe`
3. `claude` 命令从此直接执行原生二进制，无 Node.js 常驻进程

### 两种不同的"坏法"，别搞混

| 现象 | 原因 | 修复 |
|---|---|---|
| `bin/claude.exe` 只有几百字节，运行报错或显示占位提示 | 平台包没装上（`--omit=optional`、下载失败、部分镜像不拉 optional 依赖） | 重装依赖，或按方案 A 手动放置 |
| `bin/claude.exe` 有几百 MB，元数据是 Claude Code，运行时却是 Bun | **本文所述：二进制本身损坏** | 方案 A / B / C |

---

## FAQ

**Q：`Get-Command claude` 显示路径正常，为什么还是坏的？**
A：命令解析和文件内容是两个层面的事。路径正常只说明"能找到这个文件"，文件本身坏了照样坏。

**Q：为什么任务管理器/文件属性里显示的是 Claude Code 2.x，运行却是 Bun？**
A：PE 版本资源是打包时写死的元数据，损坏只丢内嵌应用代码，元数据区还在。`--version` 的运行时输出才是真相。

**Q：卸载 Bun 能解决吗？**
A：不能。问题不在你装的 Bun（很多案例里机器上根本没装 Bun），是 claude.exe 这个文件本身退化成了 Bun 外壳。issue #75611 的当事人卸载 Bun 后问题依旧。

**Q：这个 bug 官方修了吗？**
A：截至 2026-08-17，#75611 仍 open，官方未给出根因修复。个别版本发布正常、个别版本发布坏二进制，属于反复出现的发布/更新链路问题。中招了按本文替换即可，同时关注官方 issue 进展。

**Q：怎么防止再发生？**
A：自动更新由官方控制，暂无用户侧开关可完全规避。建议：保留 `.broken` 备份直到下一次更新验证正常；更新后习惯性跑一下 `claude --version`。

**Q：Windows ARM 设备怎么办？**
A：把方案 A 里的包名换成 `@anthropic-ai/claude-code-win32-arm64`，其余步骤相同。

**Q：Linux/macOS 会有同样问题吗？**
A：原理上可能（同样的打包方式），但公开报告集中在 Windows 原生二进制。Linux 的 AVX 兼容问题另见 [#82951](https://github.com/anthropics/claude-code/issues/82951)、[#79425](https://github.com/anthropics/claude-code/issues/79425)，症状不同。

---

## 相关 issue 汇总

| Issue | 状态 | 标题 |
|---|---|---|
| [#75611](https://github.com/anthropics/claude-code/issues/75611) | open | 2.1.204 Just opens Bun instead of claude（与本仓库案例症状完全一致） |
| [#69884](https://github.com/anthropics/claude-code/issues/69884) | closed | Windows: claude.exe installs as plain Bun v1.4.0 |
| [#63402](https://github.com/anthropics/claude-code/issues/63402) | closed | Auto-update shipped a binary that boots into Bun's CLI |
| [#67801](https://github.com/anthropics/claude-code/issues/67801) | closed | Windows v2.1.175 launches as Bun instead of Claude |
| [#43023](https://github.com/anthropics/claude-code/issues/43023) | closed | claude.exe launches Bun instead of Claude Code（native installer） |
| [#40544](https://github.com/anthropics/claude-code/issues/40544) | closed | 同 #43023 的更早报告 |
| [#55520](https://github.com/anthropics/claude-code/issues/55520) | open | npm install ships Bun binary v2.1.126 |
| [#26186](https://github.com/anthropics/claude-code/issues/26186) | closed | v2.1.44 ships standard Bun binary instead of baseline |

---

## 许可

本仓库仅包含文档，欢迎随意引用、转载、提 PR 补充新案例与解法。
