# akashic-agent 阅读笔记

> 基于 [kachofugetsu09/akashic-agent](https://github.com/kachofugetsu09/akashic-agent) `main` 分支整理。
> 参考快照：`6310c87e80148167dfff2eda7e48f598cb23e177`，提交时间 `2026-06-04 23:02:23 +08:00`。

这个仓库不是 akashic-agent 的源码镜像，而是一组类似 `nanobot` 阅读笔记的中文架构拆解：先看系统全景，再按核心骨架、被动回复、上下文与记忆、工具插件、主动推送与 Drift、运行配置分章阅读。

## 阅读顺序

1. [0_akashic_Agent_系统架构总结.md](./0_akashic_Agent_系统架构总结.md)
2. [1_理解核心骨架_1-4.md](./1_理解核心骨架_1-4.md)
3. [2_理解被动回复链路_5-9.md](./2_理解被动回复链路_5-9.md)
4. [3_理解上下文与记忆_10-14.md](./3_理解上下文与记忆_10-14.md)
5. [4_理解工具插件MCP_15-19.md](./4_理解工具插件MCP_15-19.md)
6. [5_理解主动推送与Drift_20-24.md](./5_理解主动推送与Drift_20-24.md)
7. [6_配置启动与阅读路线_25-28.md](./6_配置启动与阅读路线_25-28.md)
8. [SOURCES.md](./SOURCES.md)

## 一句话理解

akashic-agent 是一个以“被动对话 + 主动触达 + 空闲后台任务”为核心的个人 AI 伙伴运行时。它的主线不是单一 agent loop，而是一套可插拔生命周期：Channel 负责接入，MessageBus 负责解耦，AgentLoop/CoreRunner/AgentCore 负责被动消息，Phase 管线给插件留钩子，MemoryRuntime 提供 Markdown 与语义检索，ProactiveLoop 负责主动判断何时打扰用户。

## 速查图

```text
外部消息
  -> Channel
  -> MessageBus
  -> AgentLoop
  -> CoreRunner
  -> AgentCore / PassiveTurnPipeline
  -> Reasoner + ToolRegistry + MemoryRuntime
  -> OutboundPort
  -> MessageBus
  -> Channel

主动触达
  -> ProactiveLoop
  -> Sensor / Energy / AnyAction / Judge
  -> TurnOrchestrator
  -> MessagePushTool

空闲任务
  -> Drift skill
  -> Drift tools
  -> finish_drift / optional message_push
```

## 和本地 MyAgent 的关系

本地 `MyAgent` 已经在非记忆 runtime 上吸收了 akashic-agent 的方向：channel、dispatcher/runtime、phase、events、tools、plugins、MCP 和 dashboard。记忆系统则走 GBrain 风格的 page/source/chunk/search/graph substrate，不等同于 akashic-agent 的 `memory2`。

