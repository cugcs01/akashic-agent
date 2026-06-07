# akashic-agent 源码阅读笔记

> 基于 [kachofugetsu09/akashic-agent](https://github.com/kachofugetsu09/akashic-agent) `main` 分支整理。
> 参考快照：`6310c87e80148167dfff2eda7e48f598cb23e177`，提交时间 `2026-06-04 23:02:23 +08:00`。

这个仓库不是源码镜像，而是一组类似 `agent-share/nanobot` 风格的中文源码解读。目标是回答三个问题：

1. 这个 agent 的消息到底怎么从 channel 走到 LLM，再走回用户？
2. 插件、Phase、slot、EventBus、工具 hook 是怎么共同组成扩展系统的？
3. 主动推送和 Drift 为什么不是简单定时任务？

## 阅读顺序

1. [0_akashic_Agent_系统架构总结.md](./0_akashic_Agent_系统架构总结.md)
2. [1_理解核心骨架_1-4.md](./1_理解核心骨架_1-4.md)
3. [2_理解被动回复链路_5-9.md](./2_理解被动回复链路_5-9.md)
4. [3_理解上下文与记忆_10-14.md](./3_理解上下文与记忆_10-14.md)
5. [4_理解工具插件MCP_15-19.md](./4_理解工具插件MCP_15-19.md)
6. [5_理解主动推送与Drift_20-24.md](./5_理解主动推送与Drift_20-24.md)
7. [6_配置启动与阅读路线_25-28.md](./6_配置启动与阅读路线_25-28.md)
8. [SOURCES.md](./SOURCES.md)

## 一句话架构

akashic-agent 是一个带主动触达能力的个人 agent runtime。被动消息走 `Channel -> MessageBus -> AgentLoop -> CoreRunner -> AgentCore -> PassiveTurnPipeline -> Reasoner -> OutboundPort`；主动消息走 `ProactiveLoop -> Sensor/DataGateway -> Energy/AnyAction/Judge -> TurnOrchestrator -> MessagePushTool`；空闲后台任务走 Drift skill。

## 代码主轴

```text
启动层
  main.py
  bootstrap/app.py
  bootstrap/tools.py

消息与生命周期
  bus/queue.py
  bus/events.py
  bus/event_bus.py
  agent/looping/core.py
  agent/core/runner.py
  agent/core/passive_turn.py
  agent/lifecycle/*

上下文与记忆
  agent/context.py
  agent/core/prompt_block.py
  core/memory/*
  memory2/*
  plugins/default_memory/*

扩展系统
  agent/tools/*
  agent/tool_hooks/*
  agent/plugins/*
  agent/mcp/*

主动与后台
  proactive_v2/*
  agent/core/proactive_turn.py
  agent/core/drift_turn.py
```

