# OpenCode 新开发者入门指南

这份指南帮助你从运行项目开始，沿一次用户输入读懂会话、模型、工具、服务与界面的协作，再找到适合修改和验证的位置。第一次阅读可先完成「本地开发与验证」，再走导览第 1–8 步；其余部分按负责的功能查阅。

依据：[知识图谱](../.understand-anything/knowledge-graph.json)及其[分析说明](../.understand-anything/ANALYSIS.zh-CN.md)。图谱分析时间为 **2026-10-14 23:52（Asia/Shanghai）**，源码快照为 `57e0614a5eb2acd08bb23e50b09ea9362168168d`。本指南于 **2026-10-18** 核对工作区提交 `c15ef77b46`；两者之间的已提交差异仅涉及图谱及分析产物。图谱覆盖 7,191 个文件、10 个架构层和 15 步导览。

行为与类型以当前源码为准；跨模块语义看 [V2 规范](../specs/v2/README.md)，贡献约束看根目录及目标包的 `AGENTS.md`。旧学习笔记中的 `packages/opencode`、`packages/llm`、`packages/sdk/js` 等路径不应直接用作当前 V2 开发入口。

## 1. 项目概览（Project Overview）

OpenCode 是开源 AI 编程代理。它把持久会话、模型接入、工具执行与 HTTP 服务组织成可组合的运行时，同时提供终端、Web 和 Electron 桌面界面，以及远程客户端、嵌入式 SDK、插件和独立云端服务。

| 维度 | 主要技术及用途 |
| --- | --- |
| 主体语言 | TypeScript、JavaScript；界面使用 TSX、HTML、CSS，站点使用 Astro |
| 工程与配置 | Bun 工作区、Turborepo；JSON/JSONC、YAML、TOML；Shell、PowerShell、Dockerfile、Nix 等辅助构建与部署 |
| 核心运行时 | Effect：服务依赖、错误、并发、资源生命周期；Drizzle ORM 与 SQL：持久化和投影 |
| 用户界面 | SolidJS、OpenTUI、Vite、Electron；共享组件与 Tailwind CSS |
| 云端和站点 | SolidStart、Astro、SST、Docker、GitHub Actions |
| 验证 | Bun 包级测试、Playwright、组件故事、HTTP 录制回放 |

理解产品时先区分三条边界：**会话状态由 Core 管理，公共访问由 Protocol/Server 定义，呈现与交互由各客户端管理。** 独立部署的 Console、Stats、下载与更新服务可在涉及相关任务时再学习。

## 2. 架构分层（Architecture Layers）

下表沿用图谱的 10 个层。它们是阅读分组；具体运行时依赖仍受包边界约束。

| 图谱层 | 职责 | 优先入口 |
| --- | --- | --- |
| 共享数据契约与协议 | Schema 定义领域数据及编码；Protocol 声明 HTTP、事件与错误契约 | [Schema Session](../packages/schema/src/session.ts)、[Protocol API](../packages/protocol/src/api.ts) |
| 会话核心与模型执行 | 输入准入、事件投影、执行协调、指令、压缩、工具与权限；AI 和 CodeMode 提供底层能力 | [Session 操作](../packages/core/src/session/session.ts)、[Runner](../packages/core/src/session/runner/llm.ts) |
| 服务端 API 与事件分发 | 实现公共端点，装配认证、事件流、监听和嵌入式入口 | [HttpApi](../packages/server/src/api.ts)、[Handlers](../packages/server/src/handlers.ts) |
| 终端、桌面与共享界面 | CLI、TUI、Web App、Electron，以及共享会话呈现、UI、主题、图表与公式 | [CLI](../packages/cli/src/index.ts)、[TUI](../packages/tui/src/app.tsx)、[App](../packages/app/src/app.tsx) |
| GUI 扩展与窗口宿主 | 浏览器、终端、文件预览等扩展的契约、IPC、依赖、存储与生命周期 | [扩展宿主](../packages/app/src/runtime/extension/host.tsx)、[扩展 SDK](../packages/gui-extensions/src/sdk/index.ts) |
| 客户端 SDK 与外部集成 | Promise/Effect 等客户端表面、进程内 SDK、插件和外部集成 | [Client](../packages/client/README.md)、[SDK](../packages/sdk/README.md)、[插件契约](../packages/plugin/src/effect/plugin.ts) |
| 云端控制台与站点服务 | Console、Stats、企业与分享功能，以及独立 files、update、www 服务 | [账单领域](../packages/console/core/src/billing.ts)、[独立服务说明](../services/README.md) |
| 测试与验证 | 包级测试、录制夹具、组件故事、性能场景与模拟工具 | [准入测试](../packages/core/test/session-prompt.test.ts)、[HTTP 录制器](../packages/http-recorder/src/index.ts) |
| 工程配置、基础设施与发布 | 工作区、构建、代码生成、CI、容器、发布和部署 | [根清单](../package.json)、[检查流水线](../.github/workflows/check.yml)、[发布流水线](../.github/workflows/publish.yml) |
| 文档与设计规范 | 产品说明、贡献规则、当前跨模块契约、历史决策与学习材料 | [贡献指南](../CONTRIBUTING.md)、[AGENTS](../AGENTS.md)、[V2 规范索引](../specs/v2/README.md) |

下面的箭头表示「为下游提供运行时能力或契约」，不是执行顺序，也不是完整依赖图。

```mermaid
flowchart LR
  Schema[Schema] --> Core[Core]
  Schema --> Protocol[Protocol]
  Core --> Server[Server]
  Protocol --> Server
  Schema --> Client[Client]
  Protocol --> Client
  Client --> SDK[SDK]
  Core --> SDK
  Server --> SDK
```

Client 的运行时代码只能依赖允许的轻量契约，不能引入 Core 或 Server。**生成阶段**读取 Server 装配后的 `HttpApi`；这与客户端运行时依赖是两个边界。SDK 负责组合 Client、Core 和 Server，可以在进程内直接执行路由。

## 3. 关键概念（Key Concepts）

### 3.1 Effect 服务、实例与 Location

阅读 Core 时，先找文件的 `Service`、`layer` 或 `node`：服务声明需要什么能力，Layer 提供实现，节点图组织依赖和生命周期。`Effect.gen` 中的 `yield*` 获取服务或执行效果；`Scope` 管理相关资源的释放。新代码应先把服务绑定到命名变量，再调用它的方法。

Session ID 标识持久会话；Location 描述执行位置。`SessionExecution` 按 Session ID 在进程内协调工作，Runner、模型解析、工具、权限与文件系统则属于 Location 作用域。同一个会话移动后，执行应重新取得目的位置的能力。

当前源码有一层值得认识的适配：[`execution.ts`](../packages/core/src/session/execution.ts) 在 drain 开始时读取 Session，然后调用 `Instance.Service.provide(session)`；默认宿主在 [`app-node-builder.ts`](../packages/core/src/effect/app-node-builder.ts) 把它绑定到 `locations.get(session.location)`。因此，看到 `Instance` 时，继续追踪宿主绑定即可连接到 Location 服务图。不要为每个 Session ID 建立一套独立 Layer。

### 3.2 输入先持久准入，再交付给模型

`Session.prompt(...)` 先发布 `session.inbox.enqueued`，其投影插入 `session_inbox`。默认随后请求 `SessionExecution.wake(sessionID)`；`resume: false` 只接纳输入，不调度执行。

输入尚在 inbox 时不属于模型可见历史。交付用户或合成输入时，`session.inbox.delivered` 的投影在同一事务中消费 inbox 行并插入可见消息。压缩、移动等控制项也会被消费，但不作为普通消息进入 transcript。

同 Session、同类型的用户或合成输入 ID 重试采用首次准入结果，后来的内容、元数据和交付方式被忽略；交付后仍可通过投影消息识别重试。跨 Session 或跨类型复用会失败。控制项有各自的冲突语义，不能直接套用普通输入规则。

### 3.3 一条输入经过哪些边界

```mermaid
flowchart TD
  UI[TUI / Web / Desktop] --> Client[Client]
  Client --> Handler[Server 会话处理器]
  Handler --> Prompt[Session.prompt]
  Prompt --> Enqueue[发布 session.inbox.enqueued]
  Enqueue --> Inbox[投影写入 session_inbox]
  Inbox -. 默认请求 wake .-> Execution[SessionExecution / RunCoordinator]
  Execution --> Instance[读取 Session 并选择 Location 能力]
  Instance --> Boundary[Runner 安全边界]
  Boundary --> Delivery[发布 delivered：消费 inbox 并写入可见消息]
  Delivery --> History[读取投影历史、指令、模型与工具]
  History --> Step[逻辑 Step / 物理尝试]
  Step --> AI[一次显式 llm.stream]
  AI --> Output[记录模型输出与工具调用]
  Output --> Tools[工具运行时与权限]
  Tools --> Projector[持久结果与投影]
  Output --> Projector
  Projector --> Boundary
  Projector --> Read[客户端读取投影与接收事件]
  Read --> UI
```

这是用户或合成输入的主路径。Runner 也会在边界处理控制项、压缩、重试与结束条件；一次 drain 不一定从新输入开始。

`steer` 是默认交付方式，可在安全 Step 边界推进。`queue` 在可继续执行时保持待处理，在空闲边界才按规则交付一项，随后重新判断是否继续。steer 优先；steered compaction 还受首个 steered move 的边界约束。新增用户输入被提升时重置所选代理的步骤额度，一批 steers 只重置一次。修改相关行为前同时阅读 inbox 与 Runner。

### 3.4 逻辑 Step、物理尝试与进程恢复

一个逻辑 Step 表示一次逻辑 LLM 调用。重试、续接被拒后的完整上下文重建、不完整流续接或溢出压缩可能产生多次物理尝试；每次物理尝试只有一个显式 `llm.stream(request)` 调用。预输出通用重试保留步骤编号，不额外消耗代理步骤额度。持久续接前重新加载投影历史，执行编排仍由 Core 控制。

`SessionRunCoordinator` 让同 Session 的显式 resume 加入当前执行，合并重复 wake，并允许不同 Sessions 并发。已知但空闲或未由本进程拥有的 Session 中断是空操作；公共 API 会拒绝未知 Session。

执行 claim 标记需要重启恢复的忙碌期。正常完成、失败和用户中断会释放 claim；关闭中断或进程死亡会保留它。启动时恢复被 claim 的顶层 Sessions，并记录每次执行的恢复尝试。它不提供集群锁、fencing 或外部副作用恰好发生一次的保证。代码与说明中用 Step 指单次逻辑调用，保留 turn 给将来的 assistant-turn 单元。

### 3.5 事件、投影、指令与压缩

持久事件只记录无法从既有有序历史推导的新事实。Projector 折叠事件，维护会话、消息、inbox、用量等读模型。消费者需要额外上下文时，应先考虑丰富投影，而不是在每个事件里重复派生状态。会话 durable log 与实时流式增量也有不同边界：文本等 live-only delta 不属于可重放历史。

Instructions 定义组合与变化规则，Discovery 观察全局和向上目录的环境指令，Session 保存 `instruction_state`、`instruction_blob` 与条目。更新事件记录来源键和内容哈希，可冻结后续按时间排列的更新文本；初始基线从已存值渲染。来源暂不可用时保留旧值，只阻止首次完整初始化。

完成压缩会推进指令 epoch；Session 移动保留 epoch，让目的位置变化成为后续更新；提交 revert 清空指令状态；fork 使用父会话最新指令值作为基线。`SessionCompaction` 负责摘要或原生压缩的选择、重试、中断、用量和检查点；provider 原生机制留在 AI 的 `LLMClient.compact` 后面。

### 3.6 工具、客户端与界面边界

工具运行时负责输入校验、执行与输出编码，权限服务决定操作的授权结果。完整本地工具调用先持久记录，再开始副作用；恢复不能直接重放结果不明的外部操作。工具契约的更多语义见 [Tools](../specs/v2/tools.md)。

远程调用使用 Client；进程内嵌入使用 SDK。Web App 负责活动会话、路由及交互，`session-ui` 提供共享展示模型。GUI 扩展还涉及依赖激活、IPC、存储和卸载，修改时应沿宿主与扩展两侧核对生命周期。

TUI 颜色按语义选 token：反馈使用 `text.feedback` / `background.feedback`，表单使用 `formfield`，动作使用 `action`。缺少角色时扩展主题表面。验证公共 token 修改时覆盖亮色、暗色与自定义主题 fallback。故事应渲染真实组件，使用本地夹具与副作用，提供状态切换、`StoryFooter` 说明和必要的重置操作。

## 4. 导览路线（Guided Tour）

下面保留图谱的 15 步顺序，并为每步增加一个阅读完成标志。先打开入口文件，再沿相关导入跟进；不必一次读完整个包。

| 步骤 | 阅读入口与动作 | 读完应能说明 |
| --- | --- | --- |
| 1. 认识产品与工作区 | [README](../README.md) → [package.json](../package.json)，确认产品界面、工作区和根脚本 | 默认开发入口在哪个包；各界面共享哪些能力 |
| 2. 命令入口与延迟装配 | [index.ts](../packages/cli/src/index.ts) → [commands.ts](../packages/cli/src/commands/commands.ts) → [Runtime](../packages/cli/src/framework/runtime.ts) → [默认 handler](../packages/cli/src/commands/handlers/default.ts) | 选中命令后如何加载实现、连接服务器并启动 TUI |
| 3. 公共契约到 HTTP 服务 | [Session Schema](../packages/schema/src/session.ts) → [Protocol](../packages/protocol/src/api.ts) → [Server API](../packages/server/src/api.ts) → [Handlers](../packages/server/src/handlers.ts) | 数据形状、端点定义与领域执行分别由谁负责 |
| 4. 先准入，再交付输入 | [Session](../packages/core/src/session/session.ts) → [inbox](../packages/core/src/session/inbox.ts) → [event](../packages/core/src/session/event.ts) → [projector](../packages/core/src/session/projector.ts) | `resume: false`、输入 ID 重试、交付事务各保证什么 |
| 5. 执行协调与重启恢复 | [execution](../packages/core/src/session/execution.ts) → [run-coordinator](../packages/core/src/session/run-coordinator.ts) → [Instance 契约](../packages/core/src/instance/service.ts) → [服务进程](../packages/server/src/process.ts) | wake、resume、中断、claim 与 Location 选择如何协作 |
| 6. 逻辑步骤与物理尝试 | [runner/llm](../packages/core/src/session/runner/llm.ts) → [runner/step](../packages/core/src/session/runner/step.ts) → [AI llm](../packages/ai/src/llm.ts) → [AI route](../packages/ai/src/route.ts) | 逻辑重试在哪里决定，单次流式请求在哪里发生 |
| 7. 指令历史与上下文压缩 | [Instructions](../packages/core/src/instructions/index.ts) → [Discovery](../packages/core/src/instruction-discovery.ts) → [instruction-state](../packages/core/src/session/instruction-state.ts) → [history](../packages/core/src/session/history.ts) → [compaction](../packages/core/src/session/compaction.ts) | 指令变化如何成为历史，压缩如何改变活动上下文与 epoch |
| 8. 工具执行与能力边界 | [工具运行时](../packages/core/src/tool/runtime.ts) → [权限](../packages/core/src/permission.ts) → [CodeMode](../packages/codemode/src/codemode.ts) → [插件契约](../packages/plugin/src/effect/plugin.ts) | 模型工具请求如何成为已校验、可授权、可持久观察的操作 |
| 9. 客户端与嵌入式 SDK | [Promise Client](../packages/client/src/promise/index.ts) → [SDK host](../packages/sdk/src/internal/host.ts) → [SDK README](../packages/sdk/README.md) | 网络客户端与进程内宿主在依赖和生命周期上有何区别 |
| 10. 会话数据成为界面 | [App](../packages/app/src/app.tsx) → [model](../packages/app/src/session/model.ts) → [screen](../packages/app/src/session/screen.tsx) → [document](../packages/session-ui/src/document.ts) | 活动会话身份、路由、输入与时间线在哪一层连接 |
| 11. GUI 扩展连接宿主 | [host](../packages/app/src/runtime/extension/host.tsx) → [host-apis](../packages/app/src/runtime/extension/host-apis.tsx) → [SDK](../packages/gui-extensions/src/sdk/index.ts) → [main](../packages/gui-extensions/src/main.ts) / [renderer](../packages/gui-extensions/src/renderer.ts) | 主进程与渲染进程如何按契约提供能力并清理扩展 |
| 12. 终端组件与语义主题 | [TUI](../packages/tui/src/app.tsx) → [主题 Schema](../packages/theme/src/tui/schema.ts) → [resolve](../packages/theme/src/tui/resolve.ts) → [故事注册](../packages/tui/src/feature-plugins/system/storybook/index.tsx) | 如何选择语义 token，并用真实组件夹具验证状态 |
| 13. 云端功能与分发服务 | [billing](../packages/console/core/src/billing.ts) → [stat-sync](../packages/stats/server/src/stat-sync.ts) → [files](../services/files/src/index.ts) → [update](../services/update/src/index.ts) | 本地会话服务之外有哪些独立业务及部署边界 |
| 14. 验证与契约生成 | [测试 CI](../.github/workflows/test.yml) → [检查 CI](../.github/workflows/check.yml) → [HTTP 录制器](../packages/http-recorder/src/index.ts) → [客户端生成](../packages/client/script/build.ts) | 如何为变更选验证入口，何时必须重新生成客户端 |
| 15. 从源码到发布产物 | [服务说明](../services/README.md) → [CLI Dockerfile](../packages/cli/Dockerfile) → [publish](../.github/workflows/publish.yml) → [deploy-update](../.github/workflows/deploy-update.yml) | CLI、桌面制品与独立服务如何进入发布流程 |

完成主线后，尝试不看源码解释：输入已经成功准入，但进程在模型请求前退出，会留下什么持久事实？恢复是否发生还需要检查什么？回答时应区分 inbox、advisory wake 与 execution claim。

## 5. 关键文件地图（File Map）

这里按层整理日常查找入口。复杂度是图谱的定性标签：`simple`、`moderate`、`complex`，不代表运行成本或代码质量。只列关键文件，不展开函数和类节点。

### 共享数据契约与协议

| 文件 | 负责什么 | 复杂度 |
| --- | --- | --- |
| [packages/schema/src/session.ts](../packages/schema/src/session.ts) | 共享会话状态、Effect Schema、类型和编码约束 | moderate |
| [packages/protocol/src/groups/session.ts](../packages/protocol/src/groups/session.ts) | 会话 HTTP 端点、请求响应和类型化错误 | complex |
| [packages/protocol/src/api.ts](../packages/protocol/src/api.ts) | 组合领域 API groups 与公共中间件 | complex |
| [packages/protocol/src/errors.ts](../packages/protocol/src/errors.ts) | 公共 HTTP 错误及状态语义 | complex |

### 会话核心与模型执行

| 文件 | 负责什么 | 复杂度 |
| --- | --- | --- |
| [packages/core/src/session.ts](../packages/core/src/session.ts) | ID 寻址的应用服务门面，连接集合操作、位置能力与会话操作 | complex |
| [packages/core/src/session/session.ts](../packages/core/src/session/session.ts) | 共享宿主服务的会话句柄；输入准入、幂等及唤醒策略 | complex |
| [packages/core/src/session/inbox.ts](../packages/core/src/session/inbox.ts) | 待交付输入、身份校验、steer/queue 与控制边界 | complex |
| [packages/core/src/session/projector.ts](../packages/core/src/session/projector.ts) | 在事务中折叠事件并维护会话、消息与 inbox 等投影 | complex |
| [packages/core/src/session/execution.ts](../packages/core/src/session/execution.ts) | 进程内 Session 执行、能力选择和恢复 claim | moderate |
| [packages/core/src/session/run-coordinator.ts](../packages/core/src/session/run-coordinator.ts) | 加入 resume、合并 wake、中断与执行收尾 | moderate |
| [packages/core/src/instance.ts](../packages/core/src/instance.ts) | 编译 Location 服务图，绑定插件与生命周期 | moderate |
| [packages/core/src/session/runner/llm.ts](../packages/core/src/session/runner/llm.ts) | 安全边界、逻辑 Step、重试、压缩与继续执行策略 | complex |
| [packages/core/src/session/runner/step.ts](../packages/core/src/session/runner/step.ts) | 单次物理尝试、流式输出、工具执行与持久结算 | complex |
| [packages/core/src/session/instruction-state.ts](../packages/core/src/session/instruction-state.ts) | 指令 blob、当前值与 epoch 初始值 | complex |
| [packages/core/src/session/compaction.ts](../packages/core/src/session/compaction.ts) | 摘要或原生压缩、重试、用量与检查点 | complex |
| [packages/core/src/tool/runtime.ts](../packages/core/src/tool/runtime.ts) | 工具参数校验、执行及输出编码 | complex |
| [packages/core/src/permission.ts](../packages/core/src/permission.ts) | 权限规则匹配和待决请求结果 | complex |
| [packages/ai/src/llm.ts](../packages/ai/src/llm.ts) | 统一文本、流式及结构化生成入口 | moderate |
| [packages/codemode/src/codemode.ts](../packages/codemode/src/codemode.ts) | 受限 JavaScript 入口、资源限制与工具连接 | moderate |

### 服务端 API 与事件分发

| 文件 | 负责什么 | 复杂度 |
| --- | --- | --- |
| [packages/server/src/api.ts](../packages/server/src/api.ts) | 客户端生成使用的权威 `HttpApi` | simple |
| [packages/server/src/handlers.ts](../packages/server/src/handlers.ts) | 装配领域处理器 | moderate |
| [packages/server/src/handlers/session.ts](../packages/server/src/handlers/session.ts) | 将会话请求交给 Core，并转换响应与领域错误 | complex |
| [packages/server/src/event-feed.ts](../packages/server/src/event-feed.ts) | 事件编码、订阅及溢出/编码失败处理 | moderate |
| [packages/server/src/process.ts](../packages/server/src/process.ts) | 服务监听、进程生命周期及启动恢复入口 | complex |
| [packages/server/src/fetch.ts](../packages/server/src/fetch.ts) | 不监听端口的嵌入式 fetch 入口 | moderate |

### 终端、桌面与共享界面

| 文件 | 负责什么 | 复杂度 |
| --- | --- | --- |
| [packages/cli/src/index.ts](../packages/cli/src/index.ts) | Effect CLI 入口、延迟处理器和进程生命周期 | moderate |
| [packages/tui/src/app.tsx](../packages/tui/src/app.tsx) | OpenTUI/Solid 上下文、路由、命令、插件与清理 | complex |
| [packages/app/src/app.tsx](../packages/app/src/app.tsx) | Web App 的全局提供者、路由与多服务器环境 | moderate |
| [packages/app/src/session/model.ts](../packages/app/src/session/model.ts) | 解析活动会话、服务器、工作区及项目归属 | moderate |
| [packages/app/src/session/screen.tsx](../packages/app/src/session/screen.tsx) | 组合时间线、输入框、请求区与扩展面板 | complex |
| [packages/session-ui/src/document.ts](../packages/session-ui/src/document.ts) | 共享会话文档与消息展示边界 | simple |
| [packages/desktop/src/main/index.ts](../packages/desktop/src/main/index.ts) | Electron 早期窗口、服务探测与延迟主进程装配 | simple |
| [packages/theme/src/tui/schema.ts](../packages/theme/src/tui/schema.ts) | 主题色阶与语义 token 校验 | complex |
| [packages/theme/src/tui/resolve.ts](../packages/theme/src/tui/resolve.ts) | 主题解析、上下文覆盖与完整主题构造 | complex |

### GUI 扩展与窗口宿主

| 文件 | 负责什么 | 复杂度 |
| --- | --- | --- |
| [packages/app/src/runtime/extension/host.tsx](../packages/app/src/runtime/extension/host.tsx) | 扩展依赖、激活、禁用、失败和贡献清理 | complex |
| [packages/app/src/runtime/extension/host-apis.tsx](../packages/app/src/runtime/extension/host-apis.tsx) | 向扩展提供布局、会话、存储等宿主能力 | complex |
| [packages/gui-extensions/src/sdk/index.ts](../packages/gui-extensions/src/sdk/index.ts) | 扩展作者使用的契约与原语 | simple |
| [packages/gui-extensions/src/main.ts](../packages/gui-extensions/src/main.ts) | 组合内置扩展主进程入口 | simple |
| [packages/gui-extensions/src/renderer.ts](../packages/gui-extensions/src/renderer.ts) | 组合窗口扩展并检查契约提供与消费关系 | moderate |

### 客户端 SDK 与外部集成

| 文件 | 负责什么 | 复杂度 |
| --- | --- | --- |
| [packages/client/src/promise/index.ts](../packages/client/src/promise/index.ts) | Promise 客户端公共入口 | simple |
| [packages/client/src/effect/api.ts](../packages/client/src/effect/api.ts) | Effect 领域 API 类型入口 | simple |
| [packages/sdk/src/internal/host.ts](../packages/sdk/src/internal/host.ts) | 嵌入式运行时、插件、恢复和关闭生命周期 | moderate |
| [packages/plugin/src/effect/plugin.ts](../packages/plugin/src/effect/plugin.ts) | Location 作用域的 Effect 插件上下文与生命周期契约 | moderate |
| [github/index.ts](../github/index.ts) | 将 GitHub 上下文与代理配置接入执行 | complex |

### 云端控制台与站点服务

| 文件 | 负责什么 | 复杂度 |
| --- | --- | --- |
| [packages/console/core/src/billing.ts](../packages/console/core/src/billing.ts) | 工作区余额、充值和支付领域 | complex |
| [packages/stats/server/src/stat-sync.ts](../packages/stats/server/src/stat-sync.ts) | 统计同步进程入口 | moderate |
| [services/files/src/index.ts](../services/files/src/index.ts) | 公共对象下载、缓存、条件请求与范围读取 | moderate |
| [services/update/src/index.ts](../services/update/src/index.ts) | 按渠道、版本和发布条件选择更新制品 | complex |

### 测试与验证

| 文件 | 负责什么 | 复杂度 |
| --- | --- | --- |
| [packages/core/test/session-prompt.test.ts](../packages/core/test/session-prompt.test.ts) | 输入准入与交付回归 | complex |
| [packages/core/test/session-execution.test.ts](../packages/core/test/session-execution.test.ts) | 执行、中断、失败与资源释放回归 | complex |
| [packages/core/test/session-runner-retry.test.ts](../packages/core/test/session-runner-retry.test.ts) | 重试与退避回归 | simple |
| [packages/server/test/event-feed.test.ts](../packages/server/test/event-feed.test.ts) | 事件流行为验证 | moderate |
| [packages/theme/test/theme.test.ts](../packages/theme/test/theme.test.ts) | 主题解析、模式及迁移接口验证 | simple |
| [packages/http-recorder/src/index.ts](../packages/http-recorder/src/index.ts) | HTTP 录制回放公共入口 | simple |

TUI 夹具故事入口在 [storybook/index.tsx](../packages/tui/src/feature-plugins/system/storybook/index.tsx)。图谱将它归入界面层；实践中它也是交互验证的重要入口。

### 工程配置、基础设施与发布

| 文件 | 负责什么 | 复杂度 |
| --- | --- | --- |
| [package.json](../package.json) | 工作区、共享依赖、开发与检查脚本 | moderate |
| [.github/workflows/check.yml](../.github/workflows/check.yml) | 规范与类型检查 | simple |
| [.github/workflows/test.yml](../.github/workflows/test.yml) | 包级测试矩阵 | complex |
| [.github/workflows/publish.yml](../.github/workflows/publish.yml) | 发行构建、上传和包发布 | complex |
| [.github/workflows/deploy-update.yml](../.github/workflows/deploy-update.yml) | update 服务部署 | simple |

客户端生成脚本 [packages/client/script/build.ts](../packages/client/script/build.ts) 在图谱中归入 SDK/集成层，复杂度为 `moderate`；做公共 API 变更时必须一并查看。

### 文档与设计规范

| 文件 | 使用方式 |
| --- | --- |
| [README.md](../README.md) | 产品定位、使用与安装入口 |
| [CONTRIBUTING.md](../CONTRIBUTING.md) | 开发、贡献范围与 PR 流程 |
| [AGENTS.md](../AGENTS.md) | 当前架构、风格、命名及验证约束 |
| [specs/v2/README.md](../specs/v2/README.md) | 找到当前契约与历史决策，确认各类信息的权威来源 |
| [specs/v2/session.md](../specs/v2/session.md) | 会话准入、执行、指令、压缩与恢复的跨文件语义 |
| [specs/v2/tools.md](../specs/v2/tools.md) | 工具构造、注册、执行及结果语义 |
| [packages/client/README.md](../packages/client/README.md) | 客户端入口、生成与运行时依赖边界 |
| [packages/sdk/README.md](../packages/sdk/README.md) | 嵌入式 SDK 和宿主生命周期 |

## 6. 复杂度热点（Complexity Hotspots）

图谱最高等级是 `complex`，没有数字评分或同级文件的精确排名。以下选取与新人常见任务直接相关的最高等级文件；「阅读重点」和「验证入口」结合当前源码与规范给出，不代表完整测试覆盖。

| 热点文件 | 修改前要理解的约束 | 可先阅读的验证入口 |
| --- | --- | --- |
| [session/inbox.ts](../packages/core/src/session/inbox.ts) | 首次准入获胜、steer/queue 顺序、控制边界与输入取消 | [session-prompt](../packages/core/test/session-prompt.test.ts)、[session-owned](../packages/core/test/session-owned.test.ts) |
| [session/projector.ts](../packages/core/src/session/projector.ts) | 事件重放、事务原子性及多张投影表的一致性 | [session-projector](../packages/core/test/session-projector.test.ts) |
| [runner/llm.ts](../packages/core/src/session/runner/llm.ts)、[runner/step.ts](../packages/core/src/session/runner/step.ts) | 逻辑 Step 与物理尝试、输出前后重试边界、工具结果结算 | [session-runner-retry](../packages/core/test/session-runner-retry.test.ts)、[session-step](../packages/core/test/session-step.test.ts) |
| [session/instruction-state.ts](../packages/core/src/session/instruction-state.ts) | 初始值、变化值、不可用来源和 epoch 生命周期 | [session-instructions](../packages/core/test/session-instructions.test.ts) |
| [session/compaction.ts](../packages/core/src/session/compaction.ts) | 摘要/原生路径、溢出重建、检查点与用量 | [session-compaction](../packages/core/test/session-compaction.test.ts)、[session-native-compaction](../packages/core/test/session-native-compaction.test.ts) |
| [tool/runtime.ts](../packages/core/src/tool/runtime.ts)、[permission.ts](../packages/core/src/permission.ts) | 未知输入的边界校验、输出编码及授权结果 | [tool-schema](../packages/core/test/tool-schema.test.ts)、[permission](../packages/core/test/permission.test.ts) |
| [server/handlers/session.ts](../packages/server/src/handlers/session.ts) | Protocol、Core 错误与公共返回值之间的对应关系 | [session-create](../packages/server/test/session-create.test.ts)、[session-update](../packages/server/test/session-update.test.ts)及客户端生成检查 |
| [app/session/screen.tsx](../packages/app/src/session/screen.tsx) | 活动会话身份变化、异步结果归属与页面状态 | [session-ownership](../packages/app/src/session/session-ownership.test.ts)及相关组件场景 |
| [extension/host.tsx](../packages/app/src/runtime/extension/host.tsx)、[host-apis.tsx](../packages/app/src/runtime/extension/host-apis.tsx) | 扩展依赖、激活失败、存储与贡献清理 | [extension-primitives](../packages/app/test-browser/extension-primitives.test.ts)、[extension-installed](../packages/app/test-browser/extension-installed.test.ts) |
| [theme/tui/schema.ts](../packages/theme/src/tui/schema.ts)、[resolve.ts](../packages/theme/src/tui/resolve.ts) | token 语义、亮暗主题与自定义主题回退 | [theme.test.ts](../packages/theme/test/theme.test.ts)及真实 TUI 故事 |

作为第一个改动，优先选择能用一个现有测试或组件故事重现的问题。涉及上述热点时，先写清输入、持久事实、可见结果和生命周期，再确定修改边界。

## 7. 本地开发与验证

### 7.1 安装并选择运行方式

仓库根清单声明 **`bun@1.4.2`**。此工作区使用 Bun 的脚本、测试与依赖约定，应优先按清单版本准备环境。

在仓库根目录执行：

```powershell
bun --version
bun install
```

本机若 PATH 中找不到 Bun，可将命令中的 `bun` 替换为 PowerShell 调用形式 `& 'C:\Users\shuwe\.bun\bin\bun.exe'`。以下命令只说明开发入口；运行前先确认目标目录与要连接的服务。

| 开发目标 | 根目录命令 | 前提与说明 |
| --- | --- | --- |
| 从源码启动 CLI/TUI | `bun run dev .` | 默认运行 `packages/cli/src/index.ts`；也可传入其他项目目录 |
| TUI 连接当前后台服务与真实会话 | `bun run dev:live .` | 推荐的 live TUI 流程；需要可用的已安装 `opencode` 服务及 `sh` |
| 独立 HTTP 后端 | `bun run dev serve --port 4096` | 与 Web 前端分开启动 |
| Web 界面 | `bun run dev:web` | 在另一个终端运行，并连接选定后端 |
| Electron 桌面开发 | `bun run dev:desktop` | 入口位于 desktop 包 |
| 文档站 | `bun run dev:www` | 入口位于 `services/www` |
| Web 组件 Storybook | `bun run dev:storybook` | 与 TUI 内部故事注册分开 |

`dev:live` 自动发现当前服务、注入本地凭据，并使用 `dev` TUI 存储通道。隐式托管服务连接在版本不一致时可能替换后台服务；脚本使用显式 `--server`，保留连接并给出版本提示。Windows 上先确认 Git Bash 等提供的 `sh` 在 PATH 中。

TUI 故事先在 [注册入口](../packages/tui/src/feature-plugins/system/storybook/index.tsx) 查找 story ID，再设置 `OPENCODE_STORY` 并运行 `bun run dev:live`。新增故事放在同目录，注册后分别检查窄、宽终端尺寸；提交和外部副作用留在本地夹具内。

### 7.2 运行与改动相关的检查

**测试在包目录执行。** 根目录的 `test` 脚本会主动拒绝运行。以 Core 为例：

```powershell
Set-Location packages/core
bun run test ./test/session-prompt.test.ts
bun typecheck
Set-Location ../..
bun run check
```

Core 的 `bun run test` 会通过 [script/test.ts](../packages/core/script/test.ts) 创建隔离的临时测试环境并转发测试参数。运行 Core 全包测试时使用不带文件参数的 `bun run test`。其他包先查看自己的 `package.json` 和 `AGENTS.md`；App 的 unit、browser、组件和 E2E 脚本有不同用途。

根目录 **`bun run check` 是完整 lint 与类型检查的标准入口**。迭代时在受影响包运行 `bun typecheck`；不要直接调用 `tsc`。测试应覆盖真实行为，避免复制实现逻辑或扩大不必要的 mock 范围。

修改公共 Protocol 或 Server `HttpApi` 后，从根目录进入 Client 重新生成：

```powershell
Set-Location packages/client
bun run generate
bun typecheck
Set-Location ../..
bun run check
```

生成结果随契约修改一起审阅，不手工编辑。检查已提交生成结果是否漂移时，在 Client 包运行 `bun run check:generated`；该命令会重新生成并用 Git diff 检查输出。

### 7.3 完成第一个贡献

1. 阅读根目录与目标包的 `AGENTS.md`，选择范围小且能重现的问题；新 UI 或核心产品功能按 [CONTRIBUTING](../CONTRIBUTING.md) 的设计审查流程推进。
2. 新分支默认基于 `dev`，本地没有时使用 `origin/dev`。分支名最多三个连字符分隔的词，不加斜杠或类型前缀。
3. 在负责该行为的包修改代码；公共数据形状看 Schema，HTTP 定义看 Protocol，实现看 Core/Server，客户端输出按需生成。
4. 运行相关测试、包级类型检查和根目录 `bun run check`。界面改动附可观察的前后效果，并验证相关状态。
5. 使用 `type(scope): summary` 提交与 PR 标题，PR 默认目标为 `dev`。仓库不使用 Changesets。需要关联 issue 的类型及 PR 模板要求见贡献指南。

这份指南可作为团队入门资料提交到仓库，建议提交标题为 `docs: add onboarding guide`。架构或入口变化后，连同图谱版本、文件链接、运行命令和学习路线一起更新。
