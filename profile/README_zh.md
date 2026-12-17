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

### 按任务查找软件与源码

| 入口 | 可以在这里找到 |
| --- | --- |
| [AI Agent 应用与参考方案](zh/tasks/ai-applications.md) | 从 BiBit 与 Bianbu Agentic 开始，查找本地 AI 应用、AI NAS、AI Lab、多路音视频方案和第三方 Agent 部署指南。 |
| [AI Robot 示例与 ROS 2 软件包](zh/tasks/robot-development.md) | 按机型找 Reachy Mini、Linksee、Go2、G1、灵龙和 LeRobot 方案；按功能查 ROS 2 软件包与 Robot SDK 组件。 |
| [AI 模型示例与推理工具](zh/tasks/ai-development.md) | 运行模型、在应用中集成模型服务，或进入推理引擎与算子开发。 |
| [K1/K3 开发板系统与内核](zh/tasks/platform-integration.md) | 查找 Bianbu、Buildroot、BSP 配套清单及开发板内核源码。 |
| [K1/K3 上游支持进展](zh/tasks/upstream-source.md) | 查看 Linux、U-Boot、OpenSBI 和编译器项目的 K1/K3 支持状态与详情。 |

[浏览 spacemit-com 全部公开仓库](https://github.com/orgs/spacemit-com/repositories) · [浏览 spacemit-robotics 项目仓库](https://github.com/orgs/spacemit-robotics/repositories)

---

### 关于进迭时空

进迭时空成立于 2021 年 11 月，是一家基于 RISC-V 架构研发人工智能处理器的公司。我们自主研发全栈核心技术，提供终端 AI CPU、云端 AI CPU 和云端推理系统等芯片产品与计算系统，致力于推动 RISC-V 与人工智能计算生态发展，促进 AI 计算机和 AI 机器人等应用创新。

> **上游优先**
> 我们积极参与 Linux、U-Boot、OpenSBI 和编译器等基础开源项目。K1/K3 的支持范围按项目和组件持续推进。

查看[K1/K3 上游支持进展](zh/tasks/upstream-source.md)，了解状态、补丁和项目详情。

---

### 目标应用

<table>
<tr>
<td width="50%" valign="top">

### 🚀 Agent Computer（AI 智能体计算机）

Agent Computer 面向本地运行 AI 智能体与 AI 应用，为开发者提供端侧计算平台和软件基础。

**从这里开始：**
- **开发 Agent OS 与桌面智能体**：Bianbu Agentic、BiBit。
- **使用本地 AI 应用**：与会、知了、见智、File2MD、AI NAS 和 AI Lab。
- **探索更多方案**：多路视频分析、多路语音识别及第三方 Agent 部署指南。

👉 **[查看 AI Agent 应用与参考方案 →](zh/tasks/ai-applications.md)**

</td>
<td width="50%" valign="top">

### 🦾 AI Robot（AI 机器人）

从具体机型的机器人应用和参考方案，到 ROS 2 软件包与 Robot SDK 组件，可按机型或开发功能查找入口。

**资源覆盖：**
- **机器人方案**：Reachy Mini、Linksee、Go2、G1、灵龙和 LeRobot 等。
- **AI 机器人应用**：AI Cubpet、Dice Arena、Omni Agent 和 RiVision。
- **软件组件**：视觉感知、SLAM、导航规划、控制、传感器、仿真、图传与语音集成。

👉 **[查看 AI Robot 示例与 ROS 2 软件包 →](zh/tasks/robot-development.md)**

</td>
</tr>
</table>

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
