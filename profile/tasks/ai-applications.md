# AI Agent applications and reference designs

Use the BiBit desktop agent, install a local AI application, or deploy a third-party Agent on Bianbu. Each guide lists the supported board, system and acquisition method.

## Use or extend the desktop agent

| Task | Start here |
| --- | --- |
| Use BiBit for the first time, start a conversation, add files or find tools | [BiBit quick start](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/agentic/user_guide/quickstart.md) · [User guide](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/agentic/user_guide/index.md) · [Desktop client source](https://github.com/spacemit-com/bibit) |
| Develop Agent OS and understand its runtime, memory, security and desktop components | [Bianbu Agentic architecture and component index](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/agentic/index.md) · [Main repository and component versions](https://github.com/spacemit-com/bianbu-agentic) |
| Add skills, plugins or tools to BiBit | [Agent Hub](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/agentic/user_guide/agent-hub.md) · [Published skills](https://github.com/spacemit-com/bianbu-skill) · [Capability management tool](https://github.com/spacemit-com/agent-power-manager) |
| Manage multiple Agents through a web interface | [AgentForce guide](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/agentforce.md) (the installation source listed in the guide is currently for internal use) |

## Install a local application or build a reference design

| What do you want to do? | Guide | Source or access |
| --- | --- | --- |
| Record, transcribe, translate and summarize a meeting | [Yumeet](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/yumeet.md) | K3 Bianbu application. Configure the source repository, then use `apt source yumeet` to get the source package. |
| Build a local question-answering knowledge base from your documents | [Zenow](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/zenow.md) | K3 Bianbu desktop application, package name `zenow`. |
| Convert PDFs, Office documents or images to Markdown | [File2MD](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/file2md.md) | Desktop application package `file2md`. Reuse the [document conversion component](https://github.com/spacemit-com/model-zoo-file2md) in your own program. |
| Find video clips with a natural-language query | [Seewise](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/seewise.md) | K3 Bianbu application for local video and RTSP sources. |
| Build a NAS with local inference on a development board | [AI NAS reference design](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/ainas.md) | A build guide using K1/K3 system images, storage services and AI components. |
| Try models or evaluate inference on K3 | [SpacemiT AI Lab](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/ailab.md) | The guide explains how to request cloud K3 access and install locally. See [ai-gateway](https://github.com/spacemit-com/ai-gateway) for the model service source. |
| Analyze multiple video streams in parallel | [Multi-stream video analysis (YOLO demo)](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/multi_stream_vision.md) | [Video analysis example source](https://github.com/spacemit-com/multi-stream-vision) |
| Transcribe multiple audio streams concurrently | [Multi-stream ASR](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/multi_stream_asr.md) | The guide introduces the `multi-stream-asr` package and its web and command-line usage. |

## Deploy a third-party Agent on Bianbu

| Tool | Use | Deployment and source |
| --- | --- | --- |
| OpenClaw | Configure and use OpenClaw on a RISC-V board | [Board setup guide](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/openclaw.md) · [Community RISC-V port](https://github.com/Astra20230303/openclaw-riscv64) |
| Hermes Agent | Run a tool-using Agent from a terminal | [Bianbu installation guide](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/hermes.md) · [Upstream repository](https://github.com/NousResearch/hermes-agent) |
| Claude Code | Connect a cloud coding assistant from a terminal | [Bianbu setup guide](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/claude.md) |
| DeepSeek Harness | Use a coding Agent through a web interface | [K3 Bianbu LXQt deployment guide](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/ds_harness.md) |

## Reuse AI capabilities in your application

For avatar lip-sync, get the component source from [model-zoo-avatar](https://github.com/spacemit-com/model-zoo-avatar). Find vision, speech and model service components through the [AI SDK](https://github.com/spacemit-com/ai-sdk) component manifest. To add voice interaction to a robot, see [Omni Agent](https://github.com/spacemit-robotics/omni-agent).

[All AI Computer solutions](https://github.com/spacemit-com/docs-ai/blob/main/en/solutions/aicomputer_solution/index.md) · [AI model examples and inference tools](ai-development.md) · [Robot examples and ROS 2 packages](robot-development.md) · [Back to the homepage](../README.md)
