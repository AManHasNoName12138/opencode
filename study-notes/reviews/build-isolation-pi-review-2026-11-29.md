# 源码构建与隔离指南：pi 审查复核记录

2026-11-29 使用本机 **pi 1.7.0** 审查[指南](../OpenCode_Linux_Windows_Source_Build_and_Isolation_Guide.md)和两个配套启动器，范围包含 Linux 与原生 Windows。pi 的运行事件确认本轮使用 `deepseek/deepseek-v4-pro`，未指定模型覆盖。

调用采用 `--print --mode json --no-session --no-extensions --no-mcp --no-skills --no-prompt-templates --offline --no-approve --tools read,grep,find,ls`。其中 `--offline` 关闭启动时联网操作，模型推理仍通过已配置提供商完成。pi 只读仓库，未执行手册命令、联网检索或读取历史审查报告；随后由 Codex 核实意见、修改指南并运行局部探针。

[pi 原始报告](build-isolation-pi-review-2026-11-29.raw.md)保留最终回复原文。报告中的行号、疑似问题与推测不是复核结论，应以本记录的处理表和当前源码为准。

## 基线与结论

- 分支为 `study-notes`，审查前 HEAD 为 `5daa6dffe1264bfc3d8b9e743e32ca0a36823dc6`，工作区干净。
- 指南继续固定在 `e31136bdbdb43e934d8bbd81e75a2065a2625699`，未改成最新上游教程。
- pi 未发现 P0/P1/P2 级已证实问题，列出 4 项 P3 观察；本轮采纳一项前置条件说明和一项预检修正，另两项不改。
- 只修改文档，不修改产品源码、公共 API 或两个启动器。

## 逐条处理

| pi 编号 | 意见 | 复核与处理 |
| --- | --- | --- |
| P3-1 | 未说明 Bash 最低版本；旧版本在 `set -u` 下展开空数组可能报错 | **部分采纳为前置条件说明。** 在第 2、3.1 节明确使用 Bash 4.4+，并提示用 `bash --version` 检查。Bash 维护者的 [CHANGES](https://tiswww.case.edu/php/chet/bash/CHANGES) 确认 4.4 开发阶段调整了空数组与 `nounset` 的行为。但本轮没有旧版 Bash，也未复现实际启动器的白名单数组为空；不将其描述为已经复现的启动器故障，不增加兼容旧 Bash 的脚本分支。 |
| P3-2 | Windows 端口预检的 `SilentlyContinue` 吞掉查询错误 | **采纳并复现。** 在受限环境下，原命令遇到 CIM 查询失败时返回空结果且继续执行，无法区分查询失败与端口空闲。第 4.5 节改为先用 `Get-NetTCPConnection -State Listen -ErrorAction Stop` 查询，再筛选目标端口；避免将“目标端口无匹配”本身作为查询错误，同时让实际查询失败中止。补充错误处理说明。用真实随机回环监听端口验证占用时中止、释放后通过；受限环境下验证查询失败会中止。服务启动仍负责最终绑定检查，预检不保证后续一定绑定成功。 |
| P3-3 | 建议为 Git 补丁命令额外设置 `Standard` 参数传递模式 | **不采纳。** 指南明确解析 `git.exe`。微软 [about_Parsing](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_parsing?view=powershell-7.6) 说明 `Windows` 与 `Standard` 的差别在于特定命令回退到旧模式，`git.exe` 不属于该名单。用指南原命令，在含空格、中文和单引号的 release 路径下分别以两种模式生成补丁，结果字节完全一致；文本及二进制文件均成功恢复且哈希一致。没有依据要求为这条命令改写会话偏好变量。 |
| P3-4 | 官方自动更新可能改变哈希或服务 PID | **无需修改。** 指南第 5.2 节已经说明需区分官方自行更新与开发流程覆盖；Windows 哈希失败提示也包含两种原因。pi 自身同样将其认定为已披露限制。 |

pi 对构建脚本中 `compile.windows`、`execArgv` 等内容的“可能是快照之后的演进”推测不成立：31 个固定引用文件均通过 Git 对比，与本轮 HEAD 完全一致，构建脚本也在其中。指南未逐项介绍构建脚本的所有字段，不代表源码漂移。另以 `git merge-base --is-ancestor` 确认 V2 提升提交 `5caf1f9f6f5f30e13fc50a788ad953d97ae3748f` 是固定快照的祖先。

## 验证与限制

- Windows 使用 PowerShell 7.6.9、Bun 1.4.3 执行局部探针；这些是本轮验证工具，不替代指南固定的 Bun 1.4.2 构建要求。
- 修改后的全部 11 段 PowerShell、10 段 Bash 示例及两个启动器通过语法检查；Bash 使用 Git Bash，不等于原生 Linux 运行验证。Git checkout filter 在 `core.autocrlf=true` 下保持启动器 LF。
- Windows 启动器探针验证实际 `global-roots.ts`、`database-path.ts` 的路径位于开发根目录，测试用凭据/发布覆盖变量被移除，参数、工作目录和退出码保留，调用后的环境恢复正常；普通模式进入 scratch 并选中开发 release。探针仅操作仓库 tmp 夹具。
- 第 4.5 节新端口预检验证了占用、释放后空闲、CIM 查询失败三个分支；没有改动正式服务或使用正式服务端口。
- 第 4.4 节原 Git 命令在 `Windows`、`Standard` 两种参数模式下生成相同补丁，LF/中文文本及二进制文件恢复哈希一致。
- 31 个固定源码链接对应文件存在且与 HEAD 一致；`git diff --check` 通过。
- 根目录 `bun run check` 在 lint 阶段因缺少 `oxlint` 失败，未进入类型检查。没有为文档审查安装整仓依赖。
- 未运行 Linux/Windows 产品全量构建、真实 TUI、模型调用、双服务并存或数据库回退验收。pi 的静态审查和本轮局部探针不能代替指南第 3–5 节的真实验收。
