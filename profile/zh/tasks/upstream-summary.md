# 进迭时空上游支持与开源项目总览

[English](../../tasks/upstream-summary.md) · [返回中文首页](../../README_zh.md)

本页汇总了各上游项目对 K1 和 K3 的支持进展，以及进迭时空维护的开源项目。通过表格中的“详情”链接，可以查阅各项目支持的组件、补丁记录、版本信息和部署说明。

## 目录

- [上游支持进展](#上游支持进展)
- [开源项目概况](#开源项目概况)
- [资源下载与文档](#资源下载与文档)
- [社区交流与联系](#社区交流与联系)

## 上游支持进展

<!-- 维护说明
本页概述各项目的进展，具体版本和补丁清单在各项目的详情页维护。
更新核查日期前，请对照项目的一手资料逐项核实。
请先确认项目当前的主线分支名称，再核实补丁是否已合入该分支。
-->

表中记录的是各项目在最近一次核查时的支持情况。已合入的补丁可能只覆盖部分组件。具体支持范围、待完成的工作和相关版本的发布情况见各项目详情页。

| 软件 | 最近核查日期 | K1 支持进展 | K3 支持进展 | 详情 |
| --- | --- | --- | --- | --- |
| Linux 内核 | 2026-11-03 | 主线已支持部分组件 | 主线已支持部分组件 | [Linux 内核模块支持情况](https://github.com/spacemit-com/linux/wiki) |
| OpenSBI | 2026-11-03 | 上游已提供平台支持 | 平台支持已合入上游 | [OpenSBI 模块支持情况](https://github.com/spacemit-com/opensbi-upstream/wiki) |
| U-Boot | 2026-11-03 | 主线已支持部分组件 | 主线已支持部分组件 | [U-Boot 模块支持情况](https://github.com/spacemit-com/u-boot/wiki) |
| llama.cpp | 2026-11-03 | CPU 和 IME 支持已合入 | CPU 和 IME2 支持已合入 | [llama.cpp 模块支持情况](https://github.com/spacemit-com/llama.cpp/wiki) |
| FlagGems | 2026-11-03 | 后端及部分算子已合入 | 后端及部分算子已合入 | [FlagGems 模块支持情况](https://github.com/spacemit-com/spine-FlagGems/wiki) |
| LLVM | 2026-11-03 | 处理器及指令集扩展支持已合入 | 处理器及指令集扩展支持已合入 | [LLVM 上游进展](../../upstream-status/toolchain.md) |
| GCC | 2026-11-03 | 处理器及指令集扩展支持已合入 | 处理器及指令集扩展支持已合入 | [GCC 上游进展](../../upstream-status/toolchain.md) |
| Binutils | 2026-11-03 | 厂商自定义指令集扩展支持已合入 | 厂商自定义指令集扩展支持已合入 | [Binutils 上游进展](../../upstream-status/toolchain.md) |

## 开源项目概况

“公开情况”列出了各项目已对外提供的内容。支持的软硬件配置、安装要求和版本信息可在对应仓库中查阅。

| 项目 | 类别 | 适用平台 | 主要功能与技术 | 公开情况 | 详情 |
| --- | --- | --- | --- | --- | --- |
| spine-triton | AI 基础软件 | K1/K3 | Triton CPU 后端、MLIR、RVV、IME 和 AME | 已发布 | [项目仓库与发布版本](https://github.com/spacemit-com/spine-triton) |
| ONNX Runtime | AI 基础软件 | K1/K3 | ONNX 模型推理、SpacemiT 执行提供程序（EP） | 进迭时空维护的派生仓库（Fork） | [项目仓库与发布版本](https://github.com/spacemit-com/onnxruntime) |
| AI Gateway | AI 服务 | K3 | 通过 HTTP 和 WebSocket 提供模型服务 | 源码已公开 | [项目仓库](https://github.com/spacemit-com/ai-gateway) |
| Vision Model Zoo | 视觉模型 | K1/K3 | 目标检测、图像分割、场所识别 | SDK 已公开 | [项目仓库](https://github.com/spacemit-com/model-zoo-vision) |
| Reachy Mini | 机器人 | K3 | 桌面机器人的视觉与语音交互 | 演示项目已公开 | [项目仓库](https://github.com/spacemit-robotics/reachy_mini) |
| Linksee | 机器人 | K3 | 轮式机器人的定位与建图（SLAM）、导航和抓取 | 演示项目已公开 | [项目仓库](https://github.com/spacemit-robotics/linksee) |
| LeRobot App | 机器人 | K3 | 机械臂任务执行与 MCP 集成 | 演示项目已公开 | [项目仓库](https://github.com/spacemit-robotics/lerobot_app) |
| 灵龙（LingLong）人形机器人 | 机器人 | K3 | 28 自由度运动控制、MuJoCo 仿真 | 应用已公开 | [项目仓库](https://github.com/spacemit-robotics/humanoid_linglong) |
| Unitree G1 | 机器人 | K3 | 人形机器人仿真、强化学习策略推理 | 仿真示例已公开 | [项目仓库](https://github.com/spacemit-robotics/humanoid_unitree_g1) |
| Unitree Go2 | 机器人 | K3 | 四足机器人控制、ONNX 格式的运动控制策略 | 演示项目已公开 | [项目仓库](https://github.com/spacemit-robotics/unitree-go2) |
| Perception | 机器人 SDK | K3 | 图像拼接、立体匹配 | SDK 已公开 | [项目仓库](https://github.com/spacemit-robotics/perception) |

## 资源下载与文档

- [进迭时空镜像站](https://archive.spacemit.com/)
- [进迭时空文档中心](https://www.spacemit.com/community/document)
- [进迭时空 GitHub 组织](https://github.com/spacemit-com)
- [进迭时空机器人 GitHub 组织](https://github.com/spacemit-robotics)

## 社区交流与联系

- [开发者论坛](https://forum.spacemit.com)
- [X（原 Twitter）](https://x.com/spacemit_riscv)
- [Reddit 社区](https://www.reddit.com/r/spacemit_riscv/)
- 技术咨询 [developer@spacemit.com](mailto:developer@spacemit.com)
- 商务合作 [business@spacemit.com](mailto:business@spacemit.com)
- [微信交流群加入方式](https://forum.spacemit.com/t/topic/942/5)
