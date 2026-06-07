# akashic Agent 系统架构总结

> 源码参考：[kachofugetsu09/akashic-agent](https://github.com/kachofugetsu09/akashic-agent)
> 快照：`6310c87e80148167dfff2eda7e48f598cb23e177`

## 整体架构

```text
用户/平台事件
  -> infra.channels.*
  -> bus.MessageBus
  -> agent.looping.AgentLoop
  -> agent.core.CoreRunner
  -> agent.core.AgentCore
  -> PassiveTurnPipeline
  -> Reasoner / ToolExecutor / MemoryRuntime
  -> OutboundPort
  -> bus.MessageBus
  -> infra.channels.*
```

主动链路独立运行：

```text
ProactiveLoop
  -> Sensor 拉取 alert/content/context
  -> energy / anyaction 控制触发频率
  -> LLM judge 判断是否值得发
  -> TurnOrchestrator 写 session 并发送
  -> 没内容时进入 Drift skill 后台任务
```

## 核心模块一览

| 模块 | 典型文件 | 职责 |
|---|---|---|
| 入口 | `main.py` | setup/init/gateway/dashboard/cli 分发 |
| 应用组装 | `bootstrap/app.py`, `bootstrap/tools.py` | 构造 runtime、工具、记忆、MCP、插件、channel、dashboard、proactive |
| 消息总线 | `bus/queue.py`, `bus/events.py` | inbound/outbound 队列，消息类型，channel 与 agent 解耦 |
| 事件总线 | `bus/event_bus.py`, `bus/events_lifecycle.py` | 生命周期事件、观察者、干预链、后台 fanout |
| 主循环 | `agent/looping/core.py` | 消费 MessageBus，管理中断、流式事件、session 和 passive runtime |
| 核心转发 | `agent/core/runner.py` | 区分普通消息与 typed 内部事件 |
| 被动管线 | `agent/core/passive_turn.py` | BeforeTurn 到 AfterTurn 的 phase 编排 |
| 生命周期 | `agent/lifecycle/*` | Phase、slot、requires、ctx、默认模块 |
| 上下文 | `agent/context.py`, `agent/core/prompt_block.py` | system prompt、历史、媒体、skills、记忆注入 |
| 工具系统 | `agent/tools/*`, `agent/tool_hooks/*` | 工具注册、搜索、执行、pre/post hook |
| 插件系统 | `agent/plugins/*`, `plugins/*` | 插件发现、元数据、工具、生命周期模块、KV |
| 记忆系统 | `core/memory/*`, `memory2/*`, `plugins/default_memory/*` | Markdown profile、consolidation、SQLite/向量/关键词检索 |
| MCP | `agent/mcp/*`, `bootstrap/toolsets/mcp.py` | stdio MCP server 管理和工具包装 |
| 主动推送 | `proactive_v2/*` | sensor、energy、judge、state、MCP sources、Drift |
| Channel | `infra/channels/*` | IPC、CLI、Telegram、QQ、QQBot 接入 |
| Dashboard | `bootstrap/dashboard_api.py`, `static/dashboard/*`, `frontend/dashboard/*` | 本地观察与管理界面 |

## 三条主线

**被动回复**

```text
InboundMessage
  -> session/context prepare
  -> memory retrieval
  -> prompt render
  -> LLM + tools loop
  -> parse/persist
  -> dispatch
```

**主动触达**

```text
tick
  -> pull sources
  -> compute trigger score
  -> compose candidate
  -> judge
  -> send or skip
```

**空闲 Drift**

```text
no useful proactive content
  -> scan drift skills
  -> run selected SKILL.md with restricted tools
  -> finish_drift records progress
  -> optional message_push
```

## 关键设计取向

- Channel 尽量薄，只把平台消息转成统一 InboundMessage。
- Agent 主回复不是硬编码流水线，而是 Phase + slot + ctx 的模块链。
- 插件不是旁路脚本，可以进入生命周期、注册工具、挂工具钩子、写 dashboard 面板。
- 记忆既有 Markdown 注入面，也有 SQLite/embedding 检索面。
- 主动推送不是定时群发，而是经过 presence、energy、quota、LLM judge 和去重的决策。
- Drift 是“空闲时做事”的机制，不等同于 proactive message。

## 阅读清单

- [ ] `main.py`: 看运行模式入口。
- [ ] `bootstrap/app.py`: 看 AppRuntime 如何启动所有子系统。
- [ ] `bootstrap/tools.py`: 看 CoreRuntime 如何装配工具、MCP、记忆、插件。
- [ ] `bus/queue.py` + `bus/events.py`: 看消息边界。
- [ ] `agent/looping/core.py`: 看主循环和中断/流式处理。
- [ ] `agent/core/passive_turn.py`: 看被动回复的真正骨架。
- [ ] `agent/lifecycle/*`: 看 Phase/slot/ctx。
- [ ] `proactive_v2/loop.py`: 看主动推送运行时。

