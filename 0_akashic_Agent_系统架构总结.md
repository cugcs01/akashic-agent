# akashic Agent 系统架构总结

> 源码参考：[kachofugetsu09/akashic-agent](https://github.com/kachofugetsu09/akashic-agent)
> 快照：`6310c87e80148167dfff2eda7e48f598cb23e177`

## 0. 先抓住三条运行线

akashic-agent 不是一个单线程脚本式 agent，它至少有三条长期存在的运行线。

### 被动回复线

```text
用户消息
  -> infra.channels.* 把平台事件转成 InboundMessage
  -> bus.MessageBus.publish_inbound()
  -> agent.looping.AgentLoop.run()
  -> CoreRunner.process()
  -> AgentCore.process()
  -> PassiveTurnPipeline.run()
  -> Reasoner.run_turn()
  -> ToolRegistry / ToolExecutor / LLMProvider
  -> AfterReasoning 持久化
  -> AfterTurn dispatch
  -> MessageBus.publish_outbound()
  -> channel callback 发回用户
```

### 主动推送线

```text
ProactiveLoop tick
  -> Sensor / DataGateway 拉 alert、content、context
  -> energy + anyaction + quota 判断是否值得进入主动轮
  -> ProactiveTurnPipeline 组织候选消息
  -> Judge 做打扰价值判断
  -> TurnOrchestrator 写 proactive session 并发送
```

### Drift 后台线

```text
没有值得主动推送的内容
  -> DriftStateStore 扫描 drift/skills/*/SKILL.md
  -> DriftTurnPipeline 运行 skill
  -> Drift 工具执行文件/网页/MCP/消息操作
  -> finish_drift 保存进度
```

## 1. 模块职责表

| 模块 | 典型文件 | 关键类/函数 | 职责 |
|---|---|---|---|
| 入口 | `main.py` | `serve()`, `connect_cli()`, `inspect_modules()` | 命令分发，不承载核心业务 |
| 应用 runtime | `bootstrap/app.py` | `AppRuntime.start()`, `AppRuntime.shutdown()` | 启动和关闭所有子系统 |
| 核心 wiring | `bootstrap/tools.py` | `build_core_runtime()`, `build_registered_tools()` | 构造 loop、tools、memory、MCP、plugins |
| 消息总线 | `bus/queue.py` | `MessageBus` | inbound/outbound 两队列与 channel 订阅 |
| 消息模型 | `bus/events.py` | `InboundMessage`, `OutboundMessage`, `SpawnCompletionItem` | 统一 transport 消息与内部 work item |
| 生命周期事件 | `bus/event_bus.py` | `EventBus.emit/observe/fanout/enqueue` | GATE、TAP、后台观察队列 |
| 主循环 | `agent/looping/core.py` | `AgentLoop` | 消费 inbound、管理中断/流式事件、调用 CoreRunner |
| 单条消息分流 | `agent/core/runner.py` | `CoreRunner.process()` | 普通消息与 spawn completion 分流 |
| 被动管线 | `agent/core/passive_turn.py` | `PassiveTurnPipeline`, `DefaultReasoner` | BeforeTurn 到 AfterTurn 全流程 |
| Phase 框架 | `agent/lifecycle/phase.py` | `Phase`, `topo_sort_modules()` | slot、requires、拓扑排序、依赖树 |
| Phase ctx | `agent/lifecycle/types.py` | `BeforeTurnCtx`, `AfterReasoningCtx` 等 | 每个阶段可读/可写的数据契约 |
| Prompt | `agent/context.py` | `ContextBuilder`, `MessageEnvelopeBuilder` | system prompt、历史、媒体、skills、记忆注入 |
| Prompt block | `agent/core/prompt_block.py` | `SystemPromptBuilder`, `PromptBlock` | 身份、规则、记忆、自我模型等块 |
| 工具注册 | `agent/tools/registry.py` | `ToolRegistry`, `ToolDocument`, `ToolMeta` | 工具 schema、搜索、执行、来源管理 |
| 工具 hook | `agent/tool_hooks/executor.py` | `ToolExecutor` | pre_tool_use / post_tool_use / post_tool_error |
| 插件 | `agent/plugins/manager.py` | `PluginManager` | 发现、加载、注册、回滚、收集 phase/tool/hook |
| MCP | `agent/mcp/registry.py`, `agent/mcp/client.py` | `McpServerRegistry`, `McpClient` | stdio MCP 连接、tools/list、tools/call |
| Markdown 记忆 | `core/memory/markdown.py` | `MarkdownMemoryRuntime`, `MarkdownMemoryMaintenance` | MEMORY/SELF/HISTORY/PENDING/RECENT_CONTEXT |
| 语义记忆 | `memory2/*` | `MemoryStore2`, `Retriever`, `Memorizer` | SQLite、embedding、关键词、RRF、supersede |
| 主动循环 | `proactive_v2/loop.py` | `ProactiveLoop` | tick、context 文件、MCP pool、主动 pipeline |
| 主动判断 | `proactive_v2/energy.py`, `judge.py` | `compute_energy()`, `Judge` | 控频、维度评分、最终发送判断 |
| Drift | `proactive_v2/drift_state.py`, `drift_tools.py` | `DriftStateStore`, `FinishDriftTool` | skill 扫描、运行记录、后台工具 |

## 2. 两个 Bus，不要混淆

### MessageBus

`bus/queue.py` 的 `MessageBus` 是传输总线，关心的是消息流：

```text
Channel -> inbound queue -> AgentLoop
AgentLoop -> outbound queue -> Channel callback
```

它还维护 channel 订阅者：

```text
subscribe_outbound(channel, callback)
dispatch_outbound()
```

所以 Telegram/QQ/CLI 都不需要知道 agent 内部怎么推理，只要把消息放进 inbound，再订阅自己的 outbound。

### EventBus

`bus/event_bus.py` 的 `EventBus` 是生命周期总线，关心的是内部事件：

```text
emit(event)     顺序干预，handler 可返回修改后的 event
observe(event)  顺序观察，单个失败不打断主流程
fanout(event)   并发观察，用于后处理
enqueue(event)  放进后台 fanout 队列
```

插件、dashboard、observe、channel live update 都更依赖 EventBus。

## 3. 被动 turn 的真实骨架

`agent/core/passive_turn.py` 文件开头已经把主流程写得很清楚：

```text
BeforeTurn
  -> session acquire + ContextStore.prepare + EventBus.emit
BeforeReasoning
  -> tool context sync + EventBus.emit + prompt warmup
Reasoner.run_turn
  -> PromptRender
  -> BeforeStep
  -> LLM + tool loop
  -> AfterStep
AfterReasoning
  -> parse + EventBus.emit + persist + outbound build
AfterTurn
  -> TurnCommitted fanout + AfterTurn fanout + dispatch
```

这就是 akashic-agent 的核心抽象：每一步都能被 phase module 和 event handler 观察或改写。

## 4. 插件为什么能做得很深

插件不是只注册工具。它能同时参与：

- PhaseModule: 通过 `slot` / `requires` 精确插入某个阶段。
- EventBus decorator: `@on_before_turn`, `@on_after_reasoning` 等。
- Tool pre hook: `@on_tool_pre` 拦截、改参、拒绝工具调用。
- Tool: `@tool` 注册模型可调用的新能力。
- KV/config/dashboard: 插件有自己的状态和配置。

这解释了为什么 `citation`、`meme`、`shell_safety`、`tool_loop_guard`、`status_commands` 能以插件形式改变核心行为，而不是改主循环源码。

## 5. 主动能力的本质

主动推送不是 cron 发消息，而是一个独立 agent turn：

```text
外部 MCP 数据 + PROACTIVE_CONTEXT.md + memory sample + recent chat
  -> LLM 工具循环
  -> mark_interesting / mark_not_interesting
  -> finish_turn(reply|skip)
  -> Judge 再判断是否发
```

另外还有 deterministic gate：

- energy: 刚聊完少打扰，久没互动更可能触发。
- anyaction/quota: 控制单位时间内行为数量。
- dedupe/cooldown: 防止重复推送。
- passive busy: 被动对话忙时避免冲突。

## 6. 如果要复刻这套 runtime，优先学什么

适合学习：

- `Channel -> Runtime` 的薄适配。
- `MessageBus` 和 `EventBus` 分开。
- 被动 turn 用 Phase/slot 切开。
- 工具执行统一经过 registry + hook。
- 插件失败可回滚、可观测。
- MCP 工具包装成普通 Tool。
- proactive / drift 独立于被动主循环。

不宜直接照搬：

- `memory2` 的具体 schema。它适合当前项目的个人记忆设计，但二次开发时应先确定自己的记忆目标，再决定是否复用这个层级。
