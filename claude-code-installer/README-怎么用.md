# Claude Code 中文一键安装器 · 怎么用

> 最后核查：2026-11-26。在 GitHub 提供的干净云电脑上真装了一遍，Windows 和 macOS（苹果芯片）都通过：装得上、桌面图标正常、命令能启动、再装一次会跳过。没有测登录，也没有在国内网络下测；遇到问题请提 Issue。[测试记录](https://github.com/wutuobangai/claude-code-cn-installer/actions/workflows/installer-test.yml)

> 当前发布包 v1.0.1；2026-11-26 核对包内脚本与仓库一致。下文操作步骤尚待本轮真机验。

**预期安装结果**：创建「打开 Claude Code」和「CC Switch 切换 key」两个桌面入口。Claude Code 还需要登录或配置连接；CC Switch 用于切换供应商连接设置。

## 三步用法

### Windows
1. 把压缩包**全部解压**（右键 → 全部解压缩），别在压缩包里直接双击
2. 双击「**双击安装.bat**」。如果弹出蓝色的「Windows 已保护你的电脑」：点「**更多信息**」→「**仍要运行**」
3. 等它跑完（3～10 分钟），回桌面双击「**打开 Claude Code**」

### Mac
1. 双击压缩包解压
2. **右键**点「**双击安装.command**」→「打开」→ 再点「打开」。如果提示「无法验证开发者」：打开「系统设置 → 隐私与安全性」，拉到底点「**仍要打开**」
3. 等它跑完（3～10 分钟），回桌面双击「**打开 Claude Code**」

> 第一次打开 Claude Code 会让你登录 Claude 账号，或者在 CC Switch 里填中转站的 key。

## 预期安装位置（用户级安装，会修改 PATH 和启动入口）

| 东西 | 什么时候装 | Windows 装到 | Mac 装到 |
|---|---|---|---|
| Node.js LTS | 电脑上没有 22 以上版本时 | `%LOCALAPPDATA%\Programs\lingji-node\` | `~/.local/share/lingji-node/`（命令链接到 `~/.local/bin`） |
| Claude Code（官方 npm 包） | 没装过时 | npm 全局目录 | `~/.local/bin/claude` |
| CC Switch（原作者官方包，MIT） | 没装过时 | `%LOCALAPPDATA%\Programs\CC-Switch\`（免安装版） | `~/Applications/CC Switch.app` |
| 桌面图标 ×2 | 桌面上还没有时 | `.lnk` 快捷方式 | `打开 Claude Code.command` + `CC Switch 切换 key.app` |
| 工作文件夹 | — | `%USERPROFILE%\Claude工作区` | `~/Claude工作区` |

Windows 桌面「打开 Claude Code」是个只含英文字符的快捷方式：`powershell.exe -File "%LOCALAPPDATA%\Programs\lingji-claude\open-claude.ps1"`；中文提示、进入「Claude工作区」、运行 claude 都写在这个 UTF-8 带 BOM 的启动脚本里（2026-09-24 修：英文版 Windows 上 .lnk 里的中文会变成 `???`，快捷方式打不开）。旧版装出的坏图标，重新双击安装器会自动换新。

检测到已有 CLI 时会跳过，不保证升级；重复运行、失败恢复和两实例并发待真机验。安装日志：Windows `%LOCALAPPDATA%\ClaudeCode中文安装器.log`，Mac `~/Library/Logs/ClaudeCode中文安装器.log`。

## 下载走哪里（不内置任何翻墙/代理）
- Node.js：先国内镜像 `npmmirror.com/mirrors/node`，失败再官方 `nodejs.org/dist`
- Claude Code：先国内 npm 镜像 `registry.npmmirror.com`，失败再官方脚本 `claude.ai/install.sh` / `install.ps1`
- CC Switch：原作者 GitHub Release（国内偶尔打不开 → 提示稍后重试或手动下载；`config.json` 里 `cc_switch.extra_download_base` 留给将来我们自己的 OSS 备份）

## 维护者说明：配置位 `installer-files/config.json`
- `api.base_url` / `api.api_key`：**现在为空**。此预填分支当前停用，不建议自行填入密钥；历史逻辑在两项都不为空时会写入用户的 `~/.claude/settings.json`（`env.ANTHROPIC_BASE_URL` + `env.ANTHROPIC_AUTH_TOKEN`，写前备份）。Mac 旧分支会把密钥置于进程参数，本轮未启用；用本站 API 请按根 README 的国内站一键接入指路，并先选好是否由 CC Switch 管理连接
- `node.fallback_version` / `cc_switch.fallback_version`：查不到最新版时用的保底版本（2026-09-23 核实：Node v24.21.0 LTS、CC Switch v3.20.4）

## 测试开关（普通用户用不到）
- Mac：`./双击安装.command --dry-run [--pretend-fresh] [--no-pause]`
- Windows：`双击安装.bat -DryRun [-PretendFresh] [-NoPause]`
- `--dry-run` 只打印步骤 + 探测下载地址能不能通，不下载、不装、不改任何文件
- 云端真机测试：`.github/workflows/installer-test.yml`（手动触发；2026-11-26 Windows、macOS 均通过）
