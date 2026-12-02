<div align="center">

<!-- SpacemiT Official Logo -->
<a href="https://www.spacemit.com">
  <img src="https://github.com/spacemit-git-demo/.github/blob/main/profile/assets/SpacemiT.png" alt="进迭时空标志" width="260" />
</a>

# RISC-V 面向智能未来

<p align="center">
  <b>专注于研发基于 RISC-V 架构的高性能人工智能处理器，提供软硬件协同优化的计算方案。</b>
</p>

<p align="center">
  <a href="https://riscv.org/"><img src="https://img.shields.io/badge/ISA-RISC--V%20(RVA23%20%2B%20Vector%201.0)-blue?style=flat-square&logo=riscv&logoColor=white" alt="RISC-V"></a>
  <a href="https://www.kernel.org/"><img src="https://img.shields.io/badge/Linux%20Kernel-Mainline%20Supported-success?style=flat-square&logo=linux&logoColor=white" alt="Linux"></a>
  <img src="https://img.shields.io/badge/Toolchain-GCC%20%7C%20LLVM%20Upstream-orange?style=flat-square" alt="工具链">
  <img src="https://img.shields.io/badge/Silicon-K1%20%7C%20K3%20SoCs-blueviolet?style=flat-square" alt="芯片">
  <a href="https://discord.gg/spacemit"><img src="https://img.shields.io/badge/Community-Discord-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord"></a>
</p>

<p align="center">
  <a href="https://www.spacemit.com/community/document">产品文档</a> ·
  <a href="https://forum.spacemit.com">开发者社区</a> ·
  <strong>语言：</strong><a href="README.md">English</a> | <a href="README_zh.md">中文</a>
</p>

</div>

---

### 关于进迭时空

进迭时空成立于 2021 年 11 月，是一家基于 RISC-V 架构研发人工智能处理器的公司。我们自主研发全栈核心技术，提供终端 AI CPU、云端 AI CPU 和云端推理系统等芯片产品与计算系统，致力于推动 RISC-V 与人工智能计算生态发展，促进 AI 计算机和 AI 机器人等应用创新。

> **上游优先**
> 我们积极参与基础开源项目。K1 和 K3 均已获得主线 Linux、标准 GCC、LLVM 和 Binutils 支持。Debian、Ubuntu 和 Fedora 的标准发行版软件包可直接使用。

查看 K1/K3 上游支持和开源项目状态，请参阅[进迭时空开源上游项目总览](https://github.com/spacemit-com/.github/blob/main/profile/tasks/upstream-summary.md)。

---

### 目标应用

<table>
<tr>
<td width="50%" valign="top">

### 🚀 Agent Computer（AI 智能体计算机）

Agent Computer 是面向边缘设备的开放式 AI 计算平台，为开发者提供统一软件栈，使 AI 智能体能够理解语言、视觉、音频及周围环境，并在本地设备上运行。

**当前可用资源：**
- **端侧 AI 基础**：[使用 AI SDK 构建和部署边缘 AI 应用](https://github.com/spacemit-com/ai-sdk)
- **会议与翻译助手**：[构建注重隐私的会议和实时翻译助手](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/yumeet.md)
- **文档转 Markdown**：[将复杂文档转换为结构清晰的 Markdown](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/file2md.md)
- **多通道语音识别**：[使用端侧模型处理和转写多个并发音频流](https://github.com/spacemit-com/docs-ai/blob/main/zh/solutions/aicomputer_solution/multi_stream_asr.md)

👉 **[浏览 AI Agent 项目仓库](https://github.com/spacemit-com)**

</td>
<td width="50%" valign="top">

### 🦾 AI Robot（AI 机器人）

面向 RISC-V 机器人的可复用软件基础。SpacemiT Robot SDK 提供完整机器人软件栈，涵盖系统服务、外设驱动、多媒体加速、端侧 AI，以及用于感知、SLAM、导航、规划和控制的 ROS 2 软件包。

**开箱能力：**
- **模仿学习与操作**：直接运行 ACT、SmolVLA 等行为克隆策略。
- **人形与四足机器人控制**：低延迟强化学习全身控制策略。
- **空间自主能力**：实时视觉惯性 SLAM、点云处理和端侧路径规划。
- **仿真到实机**：支持从 MuJoCo 物理仿真过渡到 K3 裸机运行。

👉 **[浏览机器人演示与 SDK](https://github.com/spacemit-robotics)**

</td>
</tr>
</table>

---

### 按任务查找软件与源码

| 入口 | 可以在这里找到 |
| --- | --- |
| [AI Agent 应用（会议助手、AI NAS）](zh/tasks/ai-applications.md) | 在 K3 Bianbu 上安装「与会」、查看 AI NAS 参考方案，或查找数字人口型组件。 |
| [AI Robot 开发（Go2 示例、ROS 2）](zh/tasks/robot-development.md) | 查找 Go2 和无人机示例、机械臂参考方案，以及 Robot SDK 中的 ROS 2 软件包。 |
| [AI 模型推理与开发工具](zh/tasks/ai-development.md) | 查找视觉与语言模型示例、AI SDK 指南、ONNX Runtime、llama.cpp 和 Triton。 |
| [K1/K3 开发板系统与内核](zh/tasks/platform-integration.md) | 查找 Bianbu、Buildroot 指南、BSP 配套清单和开发板对应的内核源码。 |
| [K1/K3 上游支持进展](zh/tasks/upstream-source.md) | 查看 Linux、U-Boot、OpenSBI 和编译器项目对 K1/K3 的合入与评审进展。 |

[浏览 spacemit-com 全部公开仓库](https://github.com/orgs/spacemit-com/repositories) · [浏览 spacemit-robotics 项目仓库](https://github.com/orgs/spacemit-robotics/repositories)

---

<a href="https://www.spacemit.com">
  <img src="https://github.com/spacemit-git-demo/.github/blob/main/profile/assets/ai-infra-image2.png" alt="进迭时空计算平台" />
</a>

### RISC-V 人工智能处理器

| 处理器 | 设备与应用 | 架构特点 | 主要软件入口 |
| --- | --- | --- | --- |
| **[进迭 K1](https://www.spacemit.com/community/document/info?lang=zh&nodepath=hardware/key_stone/k1/k1_docs/root_overview.md)** | 单板计算机、边缘 AI 网关、智能显示设备 | 八核 RISC-V（RVA22），2.0 TOPS NPU，支持 RISC-V Vector 1.0 | [开发板系统与内核](zh/tasks/platform-integration.md) |
| **[进迭 K3](https://www.spacemit.com/community/document/info?lang=zh&nodepath=hardware/key_stone/k3/k3_docs/root_overview.md)** | 具身智能、人形机器人、四足机器人、机械臂 | 高性能 RISC-V 人工智能处理器，可运行 300 亿参数规模模型 | [开发板系统与内核](zh/tasks/platform-integration.md) · [AI Robot 开发](zh/tasks/robot-development.md) |

---

<div align="center">

### 🤝 加入生态社区

无论你是在适配新开发板、构建操作系统，还是开发自主机器人，都欢迎反馈问题、分享使用体验并贡献代码。

[官方网站](https://www.spacemit.com) · [产品文档](https://www.spacemit.com/community/document) · [选购硬件](https://shop.spacemit.com) · [开发者社区](https://forum.spacemit.com)

</div>

