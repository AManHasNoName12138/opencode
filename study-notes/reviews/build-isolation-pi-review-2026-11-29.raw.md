# OpenCode 源码构建与隔离手册 — 独立静态审查报告

## 一、范围与基线

| 项 | 值 |
| --- | --- |
| 审查对象 | `study-notes/OpenCode_Linux_Windows_Source_Build_and_Isolation_Guide.md`（633 行，下称"手册"）及其引用的 `study-notes/scripts/opencode-dev.sh`（51 行）、`study-notes/scripts/opencode-dev.ps1`（101 行） |
| 手册基线 | 上游 `dev` 快照 `e31136bdbdb43e934d8bbd81e75a2065a2625699`（根包 2.0.26，手册第 9 行声明） |
| 本地源码 | 当前 HEAD `5daa6dffe1`（调用方提供），用于逐条对照手册陈述 |
| 审查方法 | 纯只读静态审查（仅 read/grep/find/ls）。未执行任何程序、构建、服务或网络请求；未读取 `study-notes/reviews`、`tmp/` 中的历史审查报告 |
| 范围 | Linux 与原生 Windows 的源码构建、独立安装、日常开发、双实例隔离、备份与回退 |

审查方式：将手册的每一处实质性机制陈述与当前可读源码逐一对照。手册是固定快照教程，本地 HEAD 位于其后；两者不一致处不视为手册错误，标注"疑似基线漂移，待调用方核实"。

## 二、问题清单（按严重程度排序）

**P0：无。P1：无。P2：无（已证实问题）。**

未发现任何"手册陈述与源码相矛盾"或"示例按序执行必然失败"的问题。以下 4 项 P3 级观察均不影响隔离结论，仅涉及边角兼容性与失败时序。

### P3-1 Bash 启动器对 bash < 4.4 的隐式版本依赖

- **手册**：`study-notes/OpenCode_Linux_Windows_Source_Build_and_Isolation_Guide.md:138` 仅要求"使用 Bash"，未声明最低版本。
- **源码**：`study-notes/scripts/opencode-dev.sh:3`（`set -euo pipefail`）、`:8-14`（`keep=()` + 条件填充）、`:41`（`exec env -i "${keep[@]}" ...`）。
- **触发条件**：bash ≤ 4.3 且 `keep` 数组为空时，`set -u` 下展开 `"${keep[@]}"` 报 `unbound variable`。实践中 `PATH`、`USER` 总被继承，`keep` 几乎不可能为空；且当前主流 Linux 发行版均为 bash ≥ 4.4。
- **实际影响**：极低概率下启动器报错退出，不涉及错误隔离。
- **最小修改建议**：在手册第 138 行注明"Bash 4.4+"，或将启动器改为 `"${keep[@]+"${keep[@]}"}"`。

### P3-2 Windows 端口预检可能静默失效，冲突推迟到服务启动才发现

- **手册**：`OpenCode_..._Guide.md:381-383`（`Get-NetTCPConnection -LocalPort 49476 -State Listen -ErrorAction SilentlyContinue`）。
- **源码/机制**：cmdlet 整体失败（受限会话、非管理员访问他人连接）时被 `SilentlyContinue` 吞掉并返回空；而服务侧对端口占用的兜底在 `packages/cli/src/server-process.ts:157-168`（EADDRINUSE 时输出 `Managed service port ... is already in use` 并给出 `service set port` 指引）。
- **实际影响**：预检空跑 → 后续 `service start` 以明确报错终止并给出可操作的处置命令。不影响正确性与隔离，仅失败时机后移。
- **最小修改建议**：可不改；若要强化，预检后追加"cmdlet 本身是否可用"的判断，或依赖 `service start` 报错即可（手册第 7 节已有该故障行）。

### P3-3 手册 4.4 的 git 补丁命令依赖会话默认原生参数传递模式

- **手册**：`OpenCode_..._Guide.md:360`（`& $Git diff --binary "--output=$(Join-Path $Release 'source-changes.patch')" HEAD --`）、`:375` 的说明。
- **源码**：`study-notes/scripts/opencode-dev.ps1:4` 只在**启动器内部**设置 `$PSNativeCommandArgumentPassing = 'Standard'`；手册 4.4 的这条命令运行在用户的普通 PowerShell 会话里（默认 `'Windows'` 模式，手册未在示例中显式设置）。
- **触发条件**：安装路径含空格且带引号/结尾反斜杠等特殊字符时，`'Windows'` 模式的自动加引号可能使 Git 收到错形参数。
- **实际影响**：`--output` 与路径作为同一参数传递的约定（手册第 375 行已按 gitcli 约定说明）在常规路径下成立；手册自述已用 PowerShell 7.6.5 验证。属"需运行验证"而非已证实缺陷。
- **最小修改建议**：在 4.4 示例前增加一行 `$PSNativeCommandArgumentPassing = 'Standard'`，与启动器内部一致，消除模式依赖。

### P3-4 官方版校验和/服务的"静止"假设需在快照语境下解读

- **手册**：`OpenCode_..._Guide.md:437-443`（`sha256sum -c`）、`:445-451`（哈希比对后 `throw`）。
- **源码/机制**：官方版若自行自动更新（updater 策略 `auto`），二进制哈希会变化；手册第 453 行已明确要求"区分原因"。这不是缺陷，而是验收手段对官方自身行为的固有依赖。
- **实际影响**：验收可能把"官方自动更新"误报为"开发版覆盖了官方文件"；手册已给出区分指引，无需修改。

## 三、关键机制核对（手册陈述 ↔ 当前源码）

以下为逐条静态核对结果，全部与本地 HEAD 源码一致：

| # | 手册陈述（行号） | 源码证据 | 结论 |
| --- | --- | --- | --- |
| 1 | 根包 `packageManager: bun@1.4.2`，脚本接受 `^1.4.2`（L44） | `package.json:7`；`packages/script/src/index.ts:6-16`（`semver.satisfies(process.versions.bun, "^" + expected)`） | 一致 |
| 2 | 无覆盖时按 Git 分支推导 channel，`dev` 分支 → `dev`（L45） | `packages/script/src/index.ts:23-32`（`git branch --show-current` 净化） | 一致 |
| 3 | `OPENCODE_RELEASE` 按非空字符串判断，"0" 亦为真（L48） | `packages/script/src/index.ts:82-83`（`!!env.OPENCODE_RELEASE`） | 一致 |
| 4 | 发布流程使用方：根 `script/publish.ts`、桌面元数据脚本当 GitHub release ID（L50） | `script/publish.ts:44,51`（`Script.release`）；`packages/desktop/scripts/finalize-latest-json.ts:20-22`（`process.env.OPENCODE_RELEASE` 作 releaseId） | 一致 |
| 5 | `channel === "local"` 视为本地构建；无编译常量时版本为 `local`（L52、L493） | `packages/cli/src/version.ts:1-10`（`OPENCODE_LOCAL`；默认 `"local"`） | 一致 |
| 6 | 自动更新跳过 local + `OPENCODE_DISABLE_AUTOUPDATE` + `"update":"disable"`（L52） | `packages/cli/src/services/updater.ts:456-459`（inspect 跳过）、`:502-505`（check 返回 unavailable）；`decodePolicy` 认 `update: disable`（updater.ts:118-135） | 一致 |
| 7 | 手工 `upgrade`/`update --method` 无 local 守卫，拦截仅限启动器首参数（L54） | `packages/cli/src/commands/handlers/upgrade.ts:13-49`（无 OPENCODE_LOCAL 判断）；`opencode-dev.sh:22-24`、`opencode-dev.ps1:22-26` | 一致，且为已披露限制 |
| 8 | 编译产物 channel/version 为构建时常量，运行时设 `OPENCODE_CHANNEL` 无效（L47） | 全仓仅 `packages/script/src/index.ts:21` 与 `packages/cli/src/commands/handlers/default.ts:100`（TUI channel 覆盖）读该环境变量；`version.ts` 用编译期 `declare const` | 一致 |
| 9 | dev 与 latest/beta/next 共用服务文件名与端口、默认库名；local 用后缀（L45、L78） | `packages/cli/src/services/service-config.ts:33-42`（`service.json` / `service-local.json`；端口 `0xc0de`=49374、`0xc0df`=49375）；`packages/cli/src/database-path.ts:5-12`（`opencode-local.db`） | 一致 |
| 10 | 隔离表：home/config/data/state/cache/tmp/pty/cli.json 全部派生路径（L59-74） | `packages/util/src/global.ts:11-24`（home=data/cache/config/state/tmp、bin、log、repos）；`packages/util/src/global-roots.ts:4-21`（XDG + 追加 `opencode`，tmp=os.tmpdir()/opencode）；`packages/cli/src/config/config.ts:30-31`（`global.config/cli.json`）；`packages/core/src/persistent-pty/index.ts:128-129`（`global.state/pty`）；`packages/tui/src/context/storage.tsx:47-56,146`（`state/<channel>/tui`） | 一致 |
| 11 | `OPENCODE_CONFIG_DIR`、`OPENCODE_DB` 显式固定（L62-63） | `packages/util/src/global.ts:41`（`process.env.OPENCODE_CONFIG_DIR` 覆盖）；`packages/cli/src/database-path.ts:6-7`（`OPENCODE_DB` 优先） | 一致 |
| 12 | 凭据/会话存于 SQL 表（L64） | `packages/core/src/credential.ts:9-13,68-80`（`CredentialTable`）；`packages/core/src/session/sql.ts:22-145`（`session_v2` 等表） | 一致 |
| 13 | 默认 TUI 对版本不匹配托管服务采用替换策略；发现=注册文件+探测（L80） | `packages/cli/src/commands/handlers/default.ts:31-35`（`mismatch: "replace"`）；`packages/client/src/effect/service.ts:19-28,72-107`（读注册文件 → `probeResult` → replace/stop） | 一致 |
| 14 | 复用官方状态目录会重启/替换官方服务（L80） | 替换路径 `service.ts:97-105`（`stop` 旧 PID → 起 `selfCommand`）；注册文件按 channel 落在 `global.state`（`service-config.ts:93`） | 一致 |
| 15 | `dev:live` 有意连已安装服务（L80） | 根 `package.json:10`（`OPENCODE_PASSWORD="$(opencode service get password)" ... --server "$(opencode service status)"`） | 一致 |
| 16 | 构建脚本：清理 dist、补平台依赖、打包 Web UI、插件运行时、文件监视器、PTY 资产、Bun.compile、产物校验、autoloadDotenv=false（L88-95、L120） | `packages/cli/script/build.ts:18-21`（`rm(outdir,{recursive})`）、`:63-64`（`bun install --os="*" --cpu="*"`）、`:65-79`（`.cache/bun-app-archive.bin`）、`:94-108`（插件运行时）、`:150-156`（parcel watcher）、`:116-133`（opencode-pty）、`:168-197`（`compile:{autoloadDotenv:false,...}`）、`:222`（`verifyArtifact`）；`app-assets.ts:9-12`（skipBuild → 空归档） | 一致 |
| 17 | 目标/产物名映射与 `-baseline`、`--single`（L97-103） | `build.ts:301-311`（`opencode-<os>-<arch>[-baseline][-abi]`）、`:53-61`（single 过滤，linux 不含 musl）、`:35-51`（allTargets） | 一致 |
| 18 | `--outdir` 递归清理风险（L107） | `build.ts:18-21` 仅防护 `outdir === 包目录` | 已充分披露，非缺陷 |
| 19 | 启动器白名单重建环境；改写 HOME/APPDATA 等；`--exec` 不加 release/bin、不要求 current.txt；scratch 兜底（L116-122） | `opencode-dev.sh:8-14,16-37,41-51`；`opencode-dev.ps1:33-44,14-19,56-63` | 一致 |
| 20 | `OPENCODE_CONFIG_PROJECT_DISABLE=1` 关服务端项目配置与项目指令（L124） | `packages/cli/src/server-process.ts:115-118`（`config.project`）→ `packages/server/src/routes.ts:127-132`（`Config.configured({project})`、`InstructionDiscovery.configured({project})`）→ `packages/core/src/config/discovery.ts:33-36`（`project === false` 不向上遍历）与 `packages/core/src/config/plugin/instruction.ts:36-49`（`discovery.project` 门控 AGENTS.md） | 一致 |
| 21 | 边界1：TUI 主题独立扫描工作目录祖先 `.opencode/themes`，不受该开关控制（L126） | `packages/tui/src/context/theme.tsx:67-70`（`createThemeSource` → `configDirectories(config, process.cwd())`）→ `packages/tui/src/util/config-directories.ts:4-6`（祖先遍历）→ `packages/tui/src/theme/discovery.ts:4-16`（读 themes/*.json） | 一致，披露属实 |
| 22 | 边界2：TUI 插件从 Git/Hg 根到 cwd 的 `.opencode/plugins` + 全局配置 plugins 目录发现，且可安装依赖运行（L128） | `packages/tui/src/plugin/discovery.ts:9-24`（`localPluginDirectories`）、`packages/tui/src/plugin/context.tsx:296-306`（`install:true` 条目）、`:667-670`（`packages.prepare` → npm 安装/加载） | 一致，披露属实 |
| 23 | 边界3：环境变量不是文件访问沙箱，OS 账户权限不变（L130） | 启动器仅改环境与 cwd，无降权机制（两脚本全文） | 一致，披露属实 |
| 24 | Standalone：`serve --stdio --port 0` 随机端口、生命周期随客户端、不改数据库/配置目录（L457-459） | `packages/cli/src/services/standalone.ts:27-35`（spawn 参数与随机口令）、`:36-67`；DB/配置仍由同一进程环境决定 | 一致 |
| 25 | `debug paths` 输出 home/data/config/state/cache/tmp/db（L403-405） | `packages/cli/src/commands/handlers/debug/paths.ts:10-22`（`{...global, db}`） | 一致 |
| 26 | 协议 `paths` 只有 `tmp`（L407） | `packages/protocol/src/groups/server.ts:5-19`；`packages/server/src/server-info.ts:5-18`；`packages/server/src/handlers/server.ts:24-30`（info 含 version/pid/urls/paths/capabilities.persistentPty） | 一致 |
| 27 | `service status` 输出 URL；`service set port` 会停止服务（L82 上下文、L545 表行） | `packages/cli/src/commands/handlers/service/status.ts:10-15`（`found?.url ?? "stopped"`）；`packages/cli/src/services/service-config.ts:253-258`（port 分支先 `Service.stop` 再写） | 一致 |
| 28 | Windows 持久 PTY 不可用，服务报 `persistentPty: false`；普通 PTY 有 ConPTY（L347-349） | `packages/core/src/persistent-pty/binary.bun.ts:6-7`（`available = process.platform !== "win32"`）；`packages/core/src/pty/pty.bun.ts:7-19`（kernel32 SetConsoleCtrlHandler 处理 ConPTY Ctrl+C）；`packages/cli/script/opencode-pty.ts:15-16`（win32 无资产） | 一致 |
| 29 | 注册文件含 PID/URL/版本/口令；探测校验 pid+version，旧 PID 靠探测识别（L70、L535） | `packages/client/src/effect/service.ts:15-18`（Info schema）、`packages/client/src/service-probe.ts:47-85`（`/api/info` 探测并比对 pid/version） | 一致 |
| 30 | 安装器固定 `$HOME/.opencode/bin`，`--no-modify-path` 不改目录（L155-157） | 根 `install:69-70`（`INSTALL_DIR=$HOME/.opencode/bin`）、`:73-78`（`--binary` 仍入该目录）、`:381-386` | 一致 |
| 31 | 升级拦截前 `--exec` 会绕过（L54 已披露）；`--exec` 中裸 `opencode` 可能命中官方版（L118） | 两脚本拦截逻辑与 PATH 构造（`opencode-dev.sh:22-24,41`、`opencode-dev.ps1:22-26,39`） | 一致，已披露 |
| 32 | 测试不能从仓库根运行（L501） | 根 `package.json:38`（`test: echo 'do not run tests from root' && exit 1`）；`packages/client/package.json:30`（`generate` 存在） | 一致 |
| 33 | `.gitattributes` 固定 sh 脚本 LF（L111） | `.gitattributes:6`（`study-notes/scripts/opencode-dev.sh text eol=lf`） | 一致，且已落地 |
| 34 | `service-local.json` 的 `env` 可覆盖继承环境（L411） | `packages/cli/src/services/service-config.ts:95-101`（options 返回 `env`）→ `packages/client/src/effect/service.ts:115-119`（spawn 环境注入） | 一致 |
| 35 | 服务停止后注册可能残留旧 PID，发现靠探测（L425-427、L535） | `packages/client/src/service-probe.ts:47-85`（探测失败 → `service: undefined`） | 一致 |
| 36 | Windows 调用结束恢复父 PowerShell 环境与 cwd（L116） | `opencode-dev.ps1:31-32,57-78`（快照/清空/恢复 env + `Set-Location` 恢复） | 一致 |
| 37 | 版本号格式 `0.0.0-local-<数字>` 且秒级时间戳（L46） | `packages/script/src/index.ts:35-36`（env `OPENCODE_VERSION` 直接采用）；`opencode-dev.sh:48`、`opencode-dev.ps1:50`（`date -u +%Y%m%d%H%M%S` / `UtcNow`） | 一致 |

另核实：`bun run packages/cli/script/build.ts --target=...` 与 `bun run dev --standalone <dir>` 的参数转发模式与仓库 CI 自用写法一致（`.github/workflows/test.yml:144`：`bun run script/build.ts --single --skip-install`），静态上成立；仍属需运行验证项（见第五节）。

## 四、示例按序执行检查

- **3.1 → 3.5（Linux）**：变量 `GUIDE_REPO/OFFICIAL/OC_ROOT/OC/BUN/OC_SOURCE/PIN/TARGET/ARTIFACT` 均在首次使用前定义；`"$OC" --exec "$BUN" --version` 在安装前可运行（`--exec` 不读 `current.txt`，`opencode-dev.sh:16-20`）；`service-local.json` 的 `{"hostname","port"}` 与 `ServiceConfig.Info` 模式一致（`service-config.ts:18-26`）；`ss` 过滤语法、`git switch -c <分支> <提交>`、`cp -a`、`sha256sum -c` 均有效。
- **4.1 → 4.5（Windows）**：`$Git/$Official` 在 4.1 定义、4.2/4.4 使用；`Expand-Archive` 解包目录名与手册一致（外部资产名，见第五节）；`--output=` 作为单参数传递符合 Git 约定；`current.txt` 写入带换行，启动器 `.Trim()` 可兼容（`opencode-dev.ps1:24`）。
- **第 5 节**：`$PersonalService.pid` 字段存在于注册 Schema（`effect/service.ts:15-18`）；Linux `/proc/<pid>/exe` 与 Windows `Get-Process -Id ... Path` 的核验方式对同用户进程成立。
- **第 6 节**：`service stop` 在无注册文件时也以 0 退出（`stop.ts:11-16` 空注册直接返回），Windows 的 `if ($LASTEXITCODE -ne 0) { throw }` 不会误触发；备份目录 `mkdir`（Linux）防重复合并；回退流程与备份布局对称。
- **顺序上未发现断链**：所有示例使用的文件/目录都在前序步骤创建。

## 五、需运行验证的事项（本次未执行）

| 事项 | 手册位置 | 说明 |
| --- | --- | --- |
| Bun 1.4.2 发布资产名与解包目录（`bun-linux-x64`、`bun-linux-aarch64[-musl]`、`bun-windows-x64/bun.exe`） | 3.2、4.2 | 外部资源，无法离线核实；手册已给出 expanded_assets 链接 |
| `os.tmpdir()` 尊重 `TMPDIR/TMP/TEMP`（据此推出 `ROOT/tmp/opencode`） | L71 | Node/Bun 兼容行为，需在真实环境确认 |
| `bun run dev --standalone <dir>` 双层参数转发、`bun -p require(...)` 输出 | 6.1、3.4 | 静态一致（仓库 CI 同款写法），运行确认 |
| 真实构建、服务启动、端口占用行为、双实例并存验收、`Get-NetTCPConnection` 行为 | 第 3-5 节 | 手册末尾（L577）已如实声明未做全量运行验收，本次同样未做 |
| 官方 ZIP 2.0.6 是否支持 `debug paths` 等诊断子命令 | 5.1 | 手册已给出"不支持则不升级"的降级路径 |
| PowerShell 4.4 补丁命令在 `'Windows'` 原生参数模式下的行为（P3-3） | 4.4 | 手册自述用 PS 7.6.5 验证过 |

## 六、手册已披露的限制（核实披露属实，不重复列为缺陷）

1. `local` channel 不保证手工 `upgrade/update` 不执行安装；启动器拦截不完整，`--exec`/前置参数可绕过（L54）——与源码一致（见核对表 #7）。
2. 主题与 TUI 插件两处客户端发现路径不受 `OPENCODE_CONFIG_PROJECT_DISABLE` 控制（L126、L128）——与源码一致（核对表 #21、#22）。
3. 环境变量不是文件沙箱，OS 账户权限不变（L130）——属实。
4. `debug paths` 只证 CLI 路径；协议 `paths` 只有 `tmp`，不能证明服务端全目录隔离（L405-407）——属实，手册同时给出了 PID/exe 与注册文件核验的补充手段。
5. Windows 持久 PTY 不可用（L347-349）——属实。
6. `--standalone` 不更换数据库/配置目录（L459）——属实。
7. 官方版自动更新会改变哈希/PID，需区分原因（L453）——属实。
8. `--skip-web-ui` 嵌入空归档、`--outdir` 递归清理、补丁只含已跟踪文件等（L105-107、L243、L375）——均与源码一致。

## 七、疑似基线漂移 / 待调用方核实

以下为本地 HEAD（`5daa6dffe1`）相对手册描述的差异观察，**不构成矛盾**，但需调用方在快照 `e31136b` 上确认：

1. `packages/cli/script/build.ts` 当前含手册 1.4 未提及的内容：`compile.windows: {}` 字段、`execArgv: ["--smol","--user-agent=...","--use-system-ca","--no-warnings"]`、simulation-graph 插件、`FFF_LIBC` define、local/dev 通道 inline sourcemap、`verifySimulationGraph`。这些更可能是快照之后的演进；手册 1.4 的"做了什么"清单不因新增而失真。
2. 手册 S1–S31 固定链接的本地相对路径**全部存在**且内容与手册陈述一致（本次逐条核对过 31 个引用文件）；但这些 URL 指向固定提交 `e31136b`，其在该提交时的具体内容无法离线比对。
3. 手册第 32 行的 git 历史声明（`5caf1f9` 是快照祖先）与"dev 是默认分支"无法在只读静态审查中验证（不允许执行 git）。
4. 官方 ZIP 2.0.6、`https://opencode.ai/v2/install` 滚动入口、Bun 发布资产清单为外部事实；手册已注明安装入口的滚动性。

## 八、结论

- 手册对**版本/channel、Bun 约束、构建目标与产物、Web UI 资产、路径派生（HOME/XDG/AppData/TMP/DB/凭据）、服务发现与替换、端口、项目配置与指令开关、TUI 主题与插件边界、自动更新与手工升级、独占服务、Windows PTY、备份回退、启动器参数与环境恢复**的全部实质陈述，均与当前源码一致，共 37 项逐条核对通过。
- **未发现 P0/P1/P2 级已证实问题**；4 项 P3 级观察均为低概率兼容性或失败时序问题，且其中 2 项手册已主动披露。
- 三个隔离边界（主题扫描、TUI 插件、OS 账户权限）的披露**准确且未超过实际保证**——手册没有声称任何环境变量能关闭全部目录发现或构成文件沙箱。
- 示例可依文档顺序执行（静态核对无断链）；真实构建、端口、服务与双实例验收仍需按手册第 3-5 节实际运行，本报告不做运行验收声明。
- 唯一建议动作：P3-3 的 4.4 节补一行 `$PSNativeCommandArgumentPassing = 'Standard'`，以及在 3.1 节注明 Bash 4.4+，其余无需修改。