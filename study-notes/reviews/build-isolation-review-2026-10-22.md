# 源码构建与隔离指南：OpenCode review 复核记录

审查于 2026-10-21 开始，2026-10-22 完成。对象为[指南](../OpenCode_Linux_Windows_Source_Build_and_Isolation_Guide.md)和两个配套启动器，覆盖 Linux 与原生 Windows。

使用本机 OpenCode 的 `run --agent plan --auto --format json` 执行独立审查，会话为 `ses_ea0d4c7f6ffeaJBnhieGee3bkO`。随后由 Codex 对照源码与局部探针逐条复核。未确认审查模型名称，不作推测。OpenCode 的问题编号保留在下表中，严重程度和结论不直接照单采用。

指南固定源码为 `e31136bdbdb43e934d8bbd81e75a2065a2625699`，复核时本地 HEAD 为 `c15ef77b463c9c3ac82de142dbd72908ba4af3e8`。指南原有 28 个、补充后共 31 个固定源码链接均存在，对应文件与 HEAD 一致；本轮没有修改产品源码或公共 API。

## 逐条处理

| OpenCode 编号 | 原意见摘要 | 复核与处理 |
| --- | --- | --- |
| P1-1 | `run dev --standalone <path>` 的 TUI 仍以 `packages/cli` 为 cwd | **不采纳。** 根脚本的初始 cwd 不等于 TUI 最终 cwd。[default.ts](../../packages/cli/src/commands/handlers/default.ts) 第 21–23 行读取 `directory` 并在启动 TUI 前执行 `process.chdir(requestedDirectory)`。指南传入绝对 scratch 路径；先切到 scratch 再运行 `bun run dev` 反而找不到源码仓库的脚本。 |
| P1-2 | PowerShell 应把 `PWD` 赋值移到 `Set-Location` 之后 | **不采纳。** [启动器](../scripts/opencode-dev.ps1) 第 79 行切目录，第 81 行才设置 `env:PWD`，已经满足建议。子程序后来主动切目录不属于启动器赋值顺序缺陷。 |
| P2-1 | `--exec` 继承父 PATH，可能调用官方二进制 | **部分采纳，补充说明。** 这是刻意保留工具链的行为，并非已证实写入官方数据。第 2 节明确区分普通模式与 `--exec` 的 PATH，提醒使用开发入口或明确的二进制绝对路径；不删改用户 PATH。 |
| P2-2 | Linux 只设置 HOME，未设置 USERPROFILE | **不作为缺陷。** Linux 与 Windows 的主目录变量不同；启动器已分别设置。报告没有证明 Linux 行为错误，将来的运行时变化不构成当前 bug。不向 Linux 增加 Windows 专用变量，保留实际路径验收要求。 |
| P2-3 | `server.info.paths` 只有 tmp，不能验证全部服务路径 | **采纳。** [协议](../../packages/protocol/src/groups/server.ts) 第 10–12 行及 [ServerInfo](../../packages/server/src/server-info.ts) 第 10–15 行均只有 `tmp`。第 5.1 节改为核对版本、PID 和 `paths.tmp`，明确 CLI 路径不能代表服务路径，并补充服务环境覆盖项核验；同步更新第 6、7 节。 |
| P2-4 | 删除 ROOT 会连带删除官方校验基线 | **不作为缺陷。** 移除开发环境前已有保留所需备份的要求，指南没有承诺永久审计档案。删除基线不会删除官方程序或数据，无需另建全局基线目录。 |
| P2-5 | 官方 ZIP 未加入 PATH 时初始化中断 | **采纳。** `$Official` 的查找和后续 `Get-Command -All` 都需要处理无匹配情况；只改赋值行还不够。两处改为容错查找，并在创建 ROOT 前明确检查可执行文件路径、提示用户填写实际位置。 |
| P2-6 | 复制产物目录的层级可能让读者误解 | **不作为缺陷。** 报告自身已确认两端命令语义正确；安装前均拒绝已存在的 release 目录，后续自检验证 `bin/opencode[.exe]`。不因推测的误读修改有效命令。 |
| P3-1 | 缓存 bin 与官方安装 bin 容易混淆 | **不作为缺陷。** 原表已明确写为 `ROOT/cache/opencode` 的 `bin`，与官方绝对安装路径不同，没有路径错误。 |
| P3-2 | 项目配置开关未关闭 TUI 本地插件发现 | **采纳并纠正扫描范围。** [插件发现](../../packages/tui/src/plugin/discovery.ts) 第 8–20 行和 [目录计算](../../packages/tui/src/util/config-directories.ts) 表明，主题扫描所有祖先，插件扫描 Git/Hg 项目根至 cwd，并含开发全局目录；二者并非完全同一范围。第 2 节新增插件边界和首次打开项目的检查要求。 |
| P3-3 | 默认 ROOT 祖先可能含官方主题/插件，应清空官方目录 | **不采纳该修正。** 主题祖先扫描及更换 ROOT 的办法原文已经披露；插件不应泛化为扫描所有祖先。清空官方主题或插件违背保留官方环境的目标，未执行。插件遗漏已由 P3-2 修正。 |
| P3-4 | 注册信息打印片段没有独自证明版本/PID 有效 | **不作为缺陷。** 第 5.1 节已经要求结合版本、服务信息、PID 和实际可执行文件路径验证；片段没有声称单独足以证明隔离。 |
| P3-5 | PID 不存在时 `Get-Process -ErrorAction Stop` 会抛错 | **不采纳。** 验收应明确失败，原文已解释 PID 消失或路径异常的处理方式。静默忽略不存在的进程会削弱检查。 |
| P3-6 | 秒级版本号可能重复，需要额外检查 | **不作为新增缺陷。** 安装命令已经拒绝存在的版本目录，第 6.2 节也说明重新构建及检查版本号；无需为未证实的同秒完整构建增加机制。 |
| P3-7 | Linux 备份目录重用会合并已有内容 | **采纳。** `mkdir -p "$BACKUP"` 会接受已有目录，后续 `cp -a` 可能覆盖文件并留下旧文件。改为只对父目录使用 `mkdir -p`，对本次备份目录使用 `mkdir`，配合 `set -e` 在重用时中止。Windows 原有 `New-Item` 未带 `-Force`，已经会失败，无需重复防护。 |
| P3-8 | 非支持架构的退出提示不够友好 | **不采纳。** 报告也声明此项不是缺陷；继续执行或手填未支持架构不会解决缺少目标资产的问题。 |

报告中另外两处表述没有沿用：`local` 默认数据库名与官方发布通道不同，显式 `OPENCODE_DB` 用于进一步固定路径；不能从自动安装方式未识别推断手工 `upgrade --method ...` 永远安全，指南原有警告继续保留。

## 复核时补充的修复

1. 指南声称 Bash 启动器已通过 `.gitattributes` 固定 LF，但实际 `git check-attr` 返回 `unspecified`，且本机 `core.autocrlf=true`。补入 `study-notes/scripts/opencode-dev.sh text eol=lf`，同步更正历史验证说明。
2. 两个启动器仅检查首参是否为 `upgrade/update/uninstall`。第 1.2 节明确其为常见误操作防护，说明前置全局参数、`--exec` 和直接调用二进制都不在该拦截保证内；没有添加另一套 CLI 参数解析器。
3. 第 6.1 节 Windows 示例在 `service stop` 后检查 `$LASTEXITCODE`，避免停止失败后继续启动使用同一开发数据的独占服务。

## 验证与限制

- PowerShell 7.6.5：启动器及全部 11 段 PowerShell 示例解析通过。
- Git Bash：启动器及全部 10 段 Bash 示例解析通过；以 `core.autocrlf=true` 执行 Git checkout filter 后，输出仍为 LF 且可通过 `bash -n`。
- 从修改后的指南提取 Windows 官方入口查找片段：清空子进程 PATH 后，未填写路径会得到明确提示；显式设置有效路径可通过，原先无保护的 `Get-Command -All` 失败也已复现。未启动官方 OpenCode。
- 从修改后的指南提取 Linux 备份命令，在仓库 tmp 夹具中首次备份成功；重复使用同一目标目录时失败，第一份备份内容未被覆盖。使用 Git Bash，不是原生 Linux 文件系统实测。
- 31 个固定源码链接存在且与复核时 HEAD 一致。已核对服务信息协议、CLI `chdir`、PowerShell 赋值顺序和 TUI 插件调用链。
- `git diff --check` 通过。根目录 `bun run check` 因未安装依赖、缺少 `oxlint` 失败，未进入类型检查；没有为文档审查安装整仓依赖。
- 未执行 Linux/Windows 全量产品构建、真实 TUI 交互、模型调用、双服务并存或数据库回退验收，不能把上述局部检查视为第 3–5 节的完整运行证明。

本轮采纳了 5 项有依据的修正或说明建议，并补充 3 项修复；两个 P1 意见均不成立。已有的 `docs/ONBOARDING.md` 内容未改动，按用户后续要求与本轮变更一并提交。
