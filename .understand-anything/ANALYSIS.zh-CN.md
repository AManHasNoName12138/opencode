# OpenCode 中文源码导览

在终端输入“请用一句话问好”后，什么时候能确认消息已经保存？又要等到什么时候才能读到回复？

**服务端确认接收时，输入可能仍在收件箱里。** 先看 [提示请求处理器](../packages/server/src/handlers/session.ts#L350) 和 [会话准入逻辑](../packages/core/src/session/session.ts#L173-L214)。把请求的 `resume` 设为 `false`，就能在测试里单独观察输入已经保存、对话历史仍为空的状态。

本次分析基于 [study-notes 的合并提交 `5538305600`](https://github.com/AManHasNoName12138/opencode/commit/5538305600c7115a745f46c878298a531fcad105)，包含 [上游 dev 的 `721437d49b`](https://github.com/anomalyco/opencode/commit/721437d49b258e3a1a334074a4cc62cbe1b5f2ff)。使用 Understand Anything 2.10.7 全量生成。分析时间为 2026-12-19 06:16:33 UTC。

| 分析范围 | 数量 |
| --- | ---: |
| 扫描清单中已覆盖的文件 | 15,399 / 15,399 |
| 节点 | 81,432 |
| 关系 | 183,931 |
| 架构层与功能分组 | 10 层，80 组 |
| 源码导览 | 14 步，30 个文件，115 段讲解 |

## 跟随一次请求

```mermaid
flowchart TD
  CLI["CLI 启动与 TUI 输入"] --> Client["Solid 客户端分配消息 ID"]
  Client --> HTTP["POST /api/session/{sessionID}/prompt"]
  HTTP --> Prompt["Session.prompt 核对重试并准备内容"]
  Prompt --> Inbox["提交收件箱记录"]
  Inbox --> Accepted["返回已接收的条目"]
  Inbox -->|默认唤醒| Coordinator["SessionExecution 与会话协调器"]
  Coordinator --> Runner["Runner 在步骤边界选择输入"]
  Runner --> History["事务中移除待处理行并写入可见消息"]
  History --> Model["组装模型请求并调用 llm.stream"]
  Model -->|请求本地工具| Tools["执行工具并记录结果"]
  Tools -->|需要继续| Runner
  Model --> Events["发布输出事件并更新消息投影"]
  Events --> Feed["通过 SSE 通知客户端"]
  Feed --> UI["TUI 展示回复"]
```

用 [收件箱测试](../packages/core/test/session-prompt.test.ts#L340-L361) 验证接收时机，再用 [录制回放测试](../packages/core/test/session-runner-recorded.test.ts) 对照完整执行后的消息顺序。每次尝试都会从 [SessionStep.attempt](../packages/core/src/session/runner/step.ts#L145) 发起一次流式调用。一个逻辑步骤可能因为重试而出现多次尝试。

## 14 步阅读路径

### 1. 从一个问题认识 OpenCode

先读 README 中的代理介绍，再设想向 build 发送一句“请用一句话问好”。我们会沿着这条消息，从终端追到模型，再回到屏幕。study-notes 的中文开发指南记录了旧版向 V2 迁移的过程，其中的 `packages/opencode` 入口和 Electron 桌面架构已过时，当前入口在 `packages/cli`，桌面端使用 Rune。

- [README.md](../README.md) · [从项目介绍找到入口](../README.md#L10-L19)
- [study-notes/DEVELOPMENT_GUIDE.zh-CN.md](../study-notes/DEVELOPMENT_GUIDE.zh-CN.md) · [识别旧版目录结构](../study-notes/DEVELOPMENT_GUIDE.zh-CN.md#L1-L23)

### 2. 启动 TypeScript 终端

从 `packages/cli/src/index.ts` 的 `Runtime.handlers` 找到默认命令 `$`。跟进 `default.ts`，查看它如何核验目录、通过 `ServerConnection.resolve` 取得服务端点，再把连接信息传给终端界面（TUI）。拿到这个端点，TUI 就能把问题发往选定的服务。

- [packages/cli/src/index.ts](../packages/cli/src/index.ts) · [准备本地连接与日志](../packages/cli/src/index.ts#L22-L52)
- [packages/cli/src/commands/handlers/default.ts](../packages/cli/src/commands/handlers/default.ts) · [验证工作目录](../packages/cli/src/commands/handlers/default.ts#L20-L37)

### 3. 按下回车之后

在 TUI 输入框的 submitInner 里跟随普通文本分支，找到 `data.session.prompt`。新会话会先在本地创建，实际发送要等创建请求和环境设置完成。Solid 数据层给提示分配 ID，先显示待发送内容，再调用 api().session.prompt，失败时撤回尚未得到服务端确认的本地记录。

- [packages/tui/src/component/prompt/index.tsx](../packages/tui/src/component/prompt/index.tsx) · [过滤重复提交与特殊输入](../packages/tui/src/component/prompt/index.tsx#L1267-L1353)
- [packages/client/src/solid/data.ts](../packages/client/src/solid/data.ts) · [串行发送并合并本地记录](../packages/client/src/solid/data.ts#L546-L614)

### 4. 读懂 HTTP 回执

在 Protocol 中搜索 `session.prompt`，找到 POST `/api/session/:sessionID/prompt`，再到 Server 中找同名处理器。处理器把路径中的会话 ID 和请求体交给核心服务，成功响应只确认输入已被接收。要拿到问候语，还要等后续执行事件并读取会话消息。

- [packages/protocol/src/groups/session.ts](../packages/protocol/src/groups/session.ts) · [创建或复用会话](../packages/protocol/src/groups/session.ts#L196-L229)
- [packages/server/src/handlers/session.ts](../packages/server/src/handlers/session.ts) · [取得服务并准备错误映射](../packages/server/src/handlers/session.ts#L40-L67)

### 5. 识别会话与消息

对照 `sql.ts` 中的会话、收件箱和消息三张表，区分会话 ID 与刚才发出的消息 ID。`Session.prompt` 会确认会话仍开放，再按消息 ID 核对已有记录。同一会话重试同一条用户消息会沿用首次提交的内容，即使它已从收件箱转入历史记录。

- [packages/core/src/session/sql.ts](../packages/core/src/session/sql.ts) · [会话身份与执行状态](../packages/core/src/session/sql.ts#L31-L92)
- [packages/core/src/session/session.ts](../packages/core/src/session/session.ts) · [获取共享服务与检查归属](../packages/core/src/session/session.ts#L37-L70)

### 6. 持久化待处理输入

首次提交时，`admission.admit` 发布 `session.inbox.enqueued`，事件投影写入 session_inbox。默认情况下，`SessionDoorbell.ring` 在同一事务内标记会话有工作待处理，随后 `Session.prompt` 调用 `execution.poke`(sessionID) 通知执行器。将 resume 设为 false 时只接收输入，本次提交不会主动触发执行。

- [packages/core/src/session/inbox.ts](../packages/core/src/session/inbox.ts) · [查找原始输入](../packages/core/src/session/inbox.ts#L97-L144)
- [packages/core/src/session/doorbell.ts](../packages/core/src/session/doorbell.ts) · [读懂四种组合](../packages/core/src/session/doorbell.ts#L9-L37)

### 7. 按会话协调执行

跟着 poke 进入 SessionRunCoordinator，观察同一会话忙碌时如何合并新的唤醒请求，以及不同会话为何能并行。SessionExecution 开始处理时才从存储读取会话，按 Location 取得对应的 Runner。进程关闭导致的中断会保留恢复标记，方便重启后接续。

- [packages/core/src/session/execution.ts](../packages/core/src/session/execution.ts) · [登记本次执行](../packages/core/src/session/execution.ts#L117-L158)
- [packages/core/src/session/run-coordinator.ts](../packages/core/src/session/run-coordinator.ts) · [为每个键保存状态](../packages/core/src/session/run-coordinator.ts#L61-L128)

### 8. 把输入写入对话历史

在 `runner/llm.ts` 中找到 `SessionInbox.boundary`。默认的 steer 可在安全的步骤边界送入新指令，queue 通常要等到空闲时才逐条投递。跟进 `inbox.promote` 和投影器的 InboxDelivered 分支，看它如何在同一事务中删除待处理行并写入可见的用户消息。

- [packages/core/src/session/runner/llm.ts](../packages/core/src/session/runner/llm.ts) · [先检查当前边界](../packages/core/src/session/runner/llm.ts#L90-L153)
- [packages/core/src/session/projector.ts](../packages/core/src/session/projector.ts) · [保存消息与片段](../packages/core/src/session/projector.ts#L805-L839)

### 9. 组装模型请求

Runner 现在可以从历史读到那句问候请求。SessionContext 解析代理、模型和可用工具，SessionModelRequest 把这些信息组合成模型请求，并绑定本次可调用的工具。顺着 `@opencode/ai/effect` 的导出查看 Core 与模型适配层共用的接口。

- [packages/core/src/session/context.ts](../packages/core/src/session/context.ts) · [区分两个阶段](../packages/core/src/session/context.ts#L53-L107)
- [packages/core/src/session/model-request.ts](../packages/core/src/session/model-request.ts) · [从历史构造提示](../packages/core/src/session/model-request.ts#L105-L157)
- [packages/ai/src/effect.ts](../packages/ai/src/effect.ts) · [定位文本接口](../packages/ai/src/effect.ts#L1-L33)

### 10. 追踪流式回复与工具

在 `step.ts` 定位 `llm.stream`，每次尝试只发起一次流式模型调用。问候语会经过文本事件分支。如果模型请求本地工具，Runner 会先发布 `Tool.Called`，再启动工具并记录执行结果。需要继续推理时，上层会重新加载历史并准备下一步。

- [packages/core/src/session/runner/step.ts](../packages/core/src/session/runner/step.ts) · [准备快照和工具回调](../packages/core/src/session/runner/step.ts#L74-L139)
- [packages/core/src/session/runner/publish-stream-event.ts](../packages/core/src/session/runner/publish-stream-event.ts) · [标记步骤开始](../packages/core/src/session/runner/publish-stream-event.ts#L98-L170)

### 11. 让回复回到屏幕

沿着文本结束事件查看 Bus 如何在事务中运行持久化投影，再看 message-updater 如何更新助手消息片段。服务端 EventFeed 把订阅事件编码成 SSE 数据帧，第三步的 Solid 数据层收到事件后更新界面。这样既能边生成边显示，也能在重新打开会话时读取已保存的回复。

- [packages/core/src/bus.ts](../packages/core/src/bus.ts) · [确定下一个序号](../packages/core/src/bus.ts#L34-L68)
- [packages/core/src/session/message-updater.ts](../packages/core/src/session/message-updater.ts) · [区分整条消息和片段](../packages/core/src/session/message-updater.ts#L6-L36)
- [packages/server/src/event-feed.ts](../packages/server/src/event-feed.ts) · [识别 SSE 帧边界](../packages/server/src/event-feed.ts#L8-L45)

### 12. 用测试验证时间顺序

先读 `session-prompt.test.ts` 中设置 resume 为 false 的用例，确认输入已经入箱时，对话历史仍可为空。再读 `session-runner-recorded.test.ts`，找到要求用一句话问好的提示和录制的 HTTP 响应。对照断言，检查执行完成后是否依次出现用户消息和助手回复。

- [packages/core/test/session-prompt.test.ts](../packages/core/test/session-prompt.test.ts) · [隔离执行器](../packages/core/test/session-prompt.test.ts#L56-L81)
- [packages/core/test/session-runner-recorded.test.ts](../packages/core/test/session-runner-recorded.test.ts) · [固定模型和 HTTP 录制](../packages/core/test/session-runner-recorded.test.ts#L51-L82)

### 13. 对照 Rust 原生终端

换到开发中的 Rust CLI，从 `main.rs` 找到参数解析与命令分派。沿非交互式 run 分支进入 `prompt.rs`，查找 `Client::session_prompt_call`，再观察它如何分别记录输入已接收、执行结束和后台任务状态。这些状态对应前面在 TypeScript 服务里看到的不同时间点。

- [packages/cli-rs/crates/cli/src/main.rs](../packages/cli-rs/crates/cli/src/main.rs) · [准备启动环境](../packages/cli-rs/crates/cli/src/main.rs#L23-L38)
- [packages/cli-rs/crates/cli/src/run/prompt.rs](../packages/cli-rs/crates/cli/src/run/prompt.rs) · [先订阅再发送](../packages/cli-rs/crates/cli/src/run/prompt.rs#L55-L137)

### 14. 回到 Rune 桌面界面

最后用桌面架构文档定位原生应用与浏览器共用的 Rust 和 Rune 界面代码，再打开会话输入框的 `send.rs`。跟随 SubmitMode 找到 `Delivery::Steer` 和 `Delivery::Queue`，看看快捷键如何影响消息投递。回想第八步，便能预判会话正忙时，下一条输入何时会进入模型上下文。

- [packages/desktop/ARCHITECTURE.md](../packages/desktop/ARCHITECTURE.md) · [区分输入与收件箱](../packages/desktop/ARCHITECTURE.md#L15-L34)
- [packages/desktop/apps/desktop/src/session/inbox/send.rs](../packages/desktop/apps/desktop/src/session/inbox/send.rs) · [分开提交方式与来源](../packages/desktop/apps/desktop/src/session/inbox/send.rs#L8-L42)

## 架构层

| 层 | 文件数 | 职责 |
| --- | ---: | --- |
| TypeScript 命令行与终端界面 | 969 | Bun 命令行负责启动或连接后台服务，OpenTUI 负责会话交互、快捷键、主题和图表公式渲染。 |
| Rust 原生终端客户端 | 2,249 | 开发中的 Rust CLI 通过生成的客户端连接 TypeScript 服务，提供终端交互与插件接口，并用相同场景对照两端行为。 |
| Rune 桌面与浏览器客户端 | 4,459 | 原生桌面应用和 WebGPU 浏览器应用共用 Rust 与 Rune 的会话视图、工作区状态和插件运行时，各平台分别处理窗口与系统集成。 |
| 客户端 SDK 与插件 | 360 | 客户端库把 HTTP 接口封装为 Promise 和 Effect 调用，SDK 支持嵌入服务，插件接口供浏览器、编辑器及外部工具接入。 |
| 共享契约与 HTTP 服务 | 380 | Schema 定义跨端数据结构，Protocol 描述 HTTP 接口。服务端将请求交给核心服务，客户端生成器从协议读取类型与路由。 |
| TypeScript 会话与工具执行 | 1,398 | Core 通过 Effect 协调消息入队、事件持久化和会话恢复，在工作区内解析模型、检查权限并调用工具和本地进程。 |
| 模型调用与服务商适配 | 1,310 | TypeScript 与 Rust 的 AI 库分别将统一的消息、工具和媒体请求转换为各家模型服务的协议，再解析响应与流式事件。 |
| 官网、共享界面与数据服务 | 1,844 | 官网和用量统计站点复用 Solid 组件与多语言导航，配套的 Cloudflare Workers 处理数据同步、文件下载、版本更新和旧版请求。 |
| 工程配置、测试与发布 | 514 | Bun 和 Cargo 清单、构建脚本、模拟与回放工具及 GitHub Actions 共同支持依赖管理、自动化验证和跨平台发布。 |
| 产品文档与开发指南 | 1,916 | 多语言使用手册、模块说明、设计规范和学习笔记介绍 OpenCode 的操作方法、架构取舍与贡献流程。 |

## 覆盖与校验

<details>
<summary>文件类别</summary>

| 文件类别 | 数量 |
| --- | ---: |
| `code` | 9,906 |
| `config` | 2,845 |
| `docs` | 2,309 |
| `markup` | 182 |
| `script` | 111 |
| `infra` | 30 |
| `data` | 16 |

</details>

<details>
<summary>节点类型</summary>

| 节点类型 | 数量 |
| --- | ---: |
| `function` | 56,915 |
| `file` | 10,199 |
| `class` | 8,888 |
| `config` | 2,845 |
| `document` | 2,309 |
| `endpoint` | 217 |
| `pipeline` | 28 |
| `table` | 25 |
| `service` | 6 |

</details>

<details>
<summary>关系类型</summary>

| 关系类型 | 数量 |
| --- | ---: |
| `contains` | 66,033 |
| `exports` | 43,709 |
| `calls` | 28,717 |
| `imports` | 22,860 |
| `depends_on` | 15,475 |
| `documents` | 2,263 |
| `tested_by` | 1,676 |
| `configures` | 1,654 |
| `related` | 1,079 |
| `defines_schema` | 260 |
| `routes` | 113 |
| `triggers` | 76 |
| `migrates` | 11 |
| `deploys` | 4 |
| `implements` | 1 |

</details>

本次核对了 15,399 份文件内容指纹、22,860 条扫描器解析的内部导入、所有节点的源码行号范围和关系端点。每个文件都恰好归入一个架构层。合并后对照测试代码，恢复了 7 条从 JSON 配置指向测试的关系。

扫描遵循技能默认规则和 [.understandignore](.understandignore)。排除分析目录后，这份提交包含 17,920 个跟踪文件。清单排除了其中 2,521 个文件，包括站点文档中匹配 `build/` 规则的 255 个文件。扫描器的 `code` 类别也含部分资源文件。124 条分批提示涉及大型依赖群拆分和相邻文件提示数量上限，完整导入清单已单独核对。

图谱描述静态结构。符号摘要结合语法结构和源码上下文生成。包依赖、类型引用和静态调用无法证明代码一定会在某次请求中执行。对于没有可确认关系的 1,183 个节点，图谱保留其文件记录，方便按路径查找。

## 在本地查看

检出 `study-notes` 并安装 [Understand Anything](https://github.com/KnowifyLab/Understand-Anything) 后，在仓库根目录运行 `/understand-dashboard`。搜索 `Session.prompt` 或 `session/session.ts`，按上面的步骤定位到输入准入逻辑。导览涉及的文件有逐段讲解，其余文件提供概览。

- [知识图谱](knowledge-graph.json) 包含节点、关系、架构层和导览，体积较大，建议使用面板查看。
- [源码讲解](code-lessons.json) 按相对路径保存概览和源码行号。
- [分析报告](analysis-report.json) 记录文件分类、批次、验证结果与范围说明。
- [扫描清单](intermediate/scan-result.json)、[指纹](fingerprints.json)和[元数据](meta.json)用于检查来源和后续更新。
