# AI Agent 应用与参考方案

你可以使用 BiBit 桌面智能体、安装本地 AI 应用，或在 Bianbu 上部署第三方 Agent。每份指南都列出了适用板卡、系统和获取方式。

## 使用或扩展桌面智能体

| 任务 | 入口 |
| --- | --- |
| 第一次使用 BiBit：开始对话、添加文件、查找工具 | [BiBit 快速上手](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/agentic/user_guide/quickstart.md) · [用户手册](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/agentic/user_guide/index.md) · [桌面客户端源码](https://github.com/spacemit-com/bibit) |
| 开发 Agent OS，了解运行时、记忆、安全和桌面组件的组成 | [Bianbu Agentic 架构与组件索引](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/agentic/index.md) · [主仓与配套源码版本](https://github.com/spacemit-com/bianbu-agentic) |
| 为 BiBit 添加技能、插件或工具 | [Agent Hub](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/agentic/user_guide/agent-hub.md) · [公开技能目录](https://github.com/spacemit-com/bianbu-skill) · [能力管理工具](https://github.com/spacemit-com/agent-power-manager) |
| 用 Web 界面管理多个 Agent | [点将 AgentForce 说明](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/agentforce.md)（指南列出的安装源目前限内部使用） |

## 安装本地应用或搭建参考方案

| 想做什么 | 使用指南 | 源码或获取方式 |
| --- | --- | --- |
| 会议录音、转写、翻译与总结 | [与会 Yumeet](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/yumeet.md) | K3 Bianbu 应用。配置源码仓库后，可使用 `apt source yumeet` 获取源码包。 |
| 用自己的文档建立本地问答知识库 | [知了 Zenow](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/zenow.md) | K3 Bianbu 桌面应用，软件包名为 `zenow`。 |
| 把 PDF、Office 文档或图片转成 Markdown | [File2MD](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/file2md.md) | 桌面应用包名为 `file2md`。可在自己的程序中复用 [文档转换组件](https://github.com/spacemit-com/model-zoo-file2md)。 |
| 用自然语言查找视频片段 | [见智 Seewise](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/seewise.md) | K3 Bianbu 应用，支持本地视频与 RTSP 视频源。 |
| 在开发板上搭建带本地推理的 NAS | [AI NAS 搭建方案](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/ainas.md) | K1/K3 系统镜像、存储服务与 AI 组件的搭建指南。 |
| 试用模型或评估 K3 推理效果 | [SpacemiT AI Lab](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/ailab.md) | 指南介绍云端 K3 申请和本地安装方法。模型服务源码见 [ai-gateway](https://github.com/spacemit-com/ai-gateway)。 |
| 并行分析多路视频 | [多路视频分析（YOLO Demo）](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/multi_stream_vision.md) | [视频分析示例源码](https://github.com/spacemit-com/multi-stream-vision) |
| 同时转写多路音频 | [多路语音识别](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/multi_stream_asr.md) | 指南介绍 `multi-stream-asr` 软件包，以及 Web 和命令行用法。 |

## 在 Bianbu 上部署第三方 Agent

| 工具 | 用途 | 部署与源码 |
| --- | --- | --- |
| OpenClaw | 在 RISC-V 板上配置并使用 OpenClaw | [板端配置指南](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/openclaw.md) · [社区 RISC-V 移植仓](https://github.com/Astra20230303/openclaw-riscv64) |
| Hermes Agent | 在终端中运行可调用工具的 Agent | [Bianbu 安装指南](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/hermes.md) · [上游仓库](https://github.com/NousResearch/hermes-agent) |
| Claude Code | 在终端接入云端编程助手 | [Bianbu 配置指南](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/claude.md) |
| DeepSeek Harness | 通过 Web 界面使用编程 Agent | [K3 Bianbu LXQt 部署指南](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/ds_harness.md) |

## 在自己的应用中复用 AI 能力

数字人口型同步功能可直接从 [model-zoo-avatar](https://github.com/spacemit-com/model-zoo-avatar) 获取组件源码。视觉、语音和模型服务组件可通过 [AI SDK](https://github.com/spacemit-com/ai-sdk) 组件清单查找。要在机器人中接入语音对话，请参考 [Omni Agent](https://github.com/spacemit-robotics/omni-agent)。

[完整 AI Computer 方案目录](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/index.md) · [AI 模型示例与推理工具](ai-development.md) · [机器人示例与 ROS 2 软件包](robot-development.md) · [返回首页](../../README_zh.md)

