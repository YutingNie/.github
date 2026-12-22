# AI Robot 示例与 ROS 2 软件包

按机型查找可参考的机器人方案，或按功能查找 ROS 2 软件包和 Robot SDK 组件。安装前，请先确认目标板型、Bianbu 版本和 ROS 2 版本。

[K1 ROS 2 安装指南](https://github.com/spacemit-com/docs-ros/blob/main/zh/k1/06_Robot_development/6.1_OS_Preparation/6.1.2_ROS2_Installation.md) · [K3 ROS 2 安装指南](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/06-%E7%B3%BB%E7%BB%9F%E4%B8%8E%E5%B9%B3%E5%8F%B0/6.6-ROS2/6.6.1-ROS2-INSTALL.md) · [Robot SDK 清单](https://github.com/spacemit-robotics/manifest)

## 按机型找示例

| 机型 | 适用场景 | 文档和仓库 |
| --- | --- | --- |
| Reachy Mini | K3 CoM260 桌面机器人，视觉跟随和语音交互 | [方案](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/3.1-%E6%A1%8C%E9%9D%A2%E6%9C%BA%E5%99%A8%E4%BA%BAReachy-mini.md) · [源码](https://github.com/spacemit-robotics/reachy_mini) |
| Linksee | K3 ROS 2 轮式机器人，底盘集成、建图和深度视觉抓取 | [方案](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/3.2-%E8%BD%AE%E5%BC%8F%E6%9C%BA%E5%99%A8%E4%BA%BALinksee.md) · [源码](https://github.com/spacemit-robotics/linksee) |
| Unitree Go2 | K3 四足机器人应用，含板型配置和部署文档 | [方案](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/3.6-%E5%9B%9B%E8%B6%B3%E6%9C%BA%E5%99%A8%E4%BA%BAUnitree-Go2.md) · [源码](https://github.com/spacemit-robotics/unitree-go2) |
| Unitree G1 | K3 人形机器人仿真与实机部署，具体策略的适用范围以仓库说明为准 | [实机部署](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/3.4-%E4%BA%BA%E5%BD%A2%E6%9C%BA%E5%99%A8%E4%BA%BA/3.4.10-G1%E5%AE%9E%E6%9C%BA%E9%83%A8%E7%BD%B2.md) · [源码](https://github.com/spacemit-robotics/humanoid_unitree_g1) |
| 灵龙 L1 | K3 人形机器人，提供 MuJoCo 仿真与实机后端 | [实机部署](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/3.4-%E4%BA%BA%E5%BD%A2%E6%9C%BA%E5%99%A8%E4%BA%BA/3.4.9-%E7%81%B5%E9%BE%99%E5%AE%9E%E6%9C%BA%E9%83%A8%E7%BD%B2.md) · [源码](https://github.com/spacemit-robotics/humanoid_linglong) |
| LeRobot | K3 机械臂训练、推理、ONNX 部署与任务示例 | [方案](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/3.3-%E6%9C%BA%E6%A2%B0%E8%87%82/index.md) · [lerobot_app](https://github.com/spacemit-robotics/lerobot_app) · [leisaac](https://github.com/spacemit-robotics/leisaac) |
| WHEELTEC 轮式机器人 | K1 适配案例 | [方案](https://github.com/spacemit-com/docs-ros/blob/main/zh/k1/06_Robot_development/6.5_Robot_Application_Cases/6.5.4_WHEELTEC-robot-adaptation/1_adaptation-for-WHEELTEC-robot.md) |

**其他 MuJoCo 仿真示例**

[Unitree R1](https://github.com/spacemit-robotics/humanoid_unitree_r1) · [Unitree H1-2](https://github.com/spacemit-robotics/humanoid_unitree_h1_2) · [Unitree Go1](https://github.com/spacemit-robotics/humanoid_unitree_go1) · [青龙](https://github.com/spacemit-robotics/humanoid_qinglong) · [天工](https://github.com/spacemit-robotics/humanoid_tiangong)

共享人形控制层和机型配套清单请参阅 [humanoid_common](https://github.com/spacemit-robotics/humanoid_common) · [机型清单](https://github.com/spacemit-robotics/manifest/blob/main/application/humanoid.xml)。

## 按任务找参考应用

| 项目 | 适用场景 | 文档和仓库 |
| --- | --- | --- |
| AI Cubpet | K1 本地语音交互和动作控制示例 | [ai-cubpet](https://github.com/spacemit-robotics/ai-cubpet) |
| Dice Arena | K3 机械臂抓取、骰子识别和语音播报示例 | [方案](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/3.3-%E6%9C%BA%E6%A2%B0%E8%87%82/3.3.4-%E6%91%87%E9%AA%B0%E5%AD%90%E5%BA%94%E7%94%A8.md) · [dice_arena](https://github.com/spacemit-robotics/dice_arena) |
| Omni Agent | 机器人语音对话示例，串联 VAD、ASR、LLM 和 TTS | [omni-agent](https://github.com/spacemit-robotics/omni-agent) |
| RiVision | K3 边缘视频流推理与分析参考方案 | [方案](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/3.5-%E6%99%BA%E8%83%BD%E8%A7%86%E9%A2%91%E5%88%86%E6%9E%90Rivision.md) · [rivision](https://github.com/spacemit-robotics/rivision) |

## 按功能找 ROS 2 软件包与 SDK 组件

| 功能 | 清单 | 常用源码 |
| --- | --- | --- |
| 视觉感知 | [完整感知清单](https://github.com/spacemit-robotics/manifest/blob/main/ros2/perception.xml) | [目标检测](https://github.com/spacemit-robotics/ros2_object_detection) · [人体姿态](https://github.com/spacemit-robotics/ros2_body_pose) · [手势识别](https://github.com/spacemit-robotics/ros2_gesture_recognition) · [实例分割](https://github.com/spacemit-robotics/ros2_instance_seg) · [人员跟随](https://github.com/spacemit-robotics/ros2_person_follow) |
| 定位与建图 | [完整 SLAM 清单](https://github.com/spacemit-robotics/manifest/blob/main/ros2/slam.xml) | [SpacemiT VSLAM](https://github.com/spacemit-robotics/ros2_spacemit_vslam) · [Cartographer](https://github.com/spacemit-robotics/ros2_cartographer_run) · [SLAM Toolbox](https://github.com/spacemit-robotics/ros2_slam_toolbox_run) · [RTAB-Map](https://github.com/spacemit-robotics/ros2_rtabmap_run) · [ORB-SLAM3](https://github.com/spacemit-robotics/ros2_orbslam3_run) |
| 导航与运动规划 | [规划清单](https://github.com/spacemit-robotics/manifest/blob/main/ros2/planning.xml) | [Nav2](https://github.com/spacemit-robotics/ros2_nav2) · [MoveIt 2](https://github.com/spacemit-robotics/ros2_moveit2) |
| 机器人控制 | [ROS 2 控制清单](https://github.com/spacemit-robotics/manifest/blob/main/ros2/control.xml) · [SDK 控制组件](https://github.com/spacemit-robotics/manifest/blob/main/component/control.xml) | [底盘](https://github.com/spacemit-robotics/ros2_base) · [云台](https://github.com/spacemit-robotics/ros2_gimbal) · [机械臂](https://github.com/spacemit-robotics/ros2_arm) · [manipulation](https://github.com/spacemit-robotics/manipulation) |
| 传感器与外设 | [ROS 2 外设清单](https://github.com/spacemit-robotics/manifest/blob/main/ros2/peripherals.xml) · [SDK 外设清单](https://github.com/spacemit-robotics/manifest/blob/main/component/peripherals.xml) | [IMU](https://github.com/spacemit-robotics/peripherals-imu) · [雷达](https://github.com/spacemit-robotics/peripherals-lidar) · [电机](https://github.com/spacemit-robotics/peripherals-motor) |
| 仿真与可视化 | [仿真清单](https://github.com/spacemit-robotics/manifest/blob/main/ros2/simulation.xml) · [工具清单](https://github.com/spacemit-robotics/manifest/blob/main/ros2/tools.xml) | [MuJoCo](https://github.com/spacemit-robotics/simulation_mujoco) · [ROS 2 可视化](https://github.com/spacemit-robotics/ros2_visualization) |
| 媒体与图传 | [媒体组件清单](https://github.com/spacemit-robotics/manifest/blob/main/component/multimedia.xml) | [实时图传 SDK](https://github.com/spacemit-robotics/realtime-link) · [MPP](https://github.com/spacemit-com/mpp) |
| 语音、模型与 Agent 集成 | [模型组件清单](https://github.com/spacemit-robotics/manifest/blob/main/component/model_zoo.xml) · [Agent 工具清单](https://github.com/spacemit-robotics/manifest/blob/main/component/agent_tools.xml) | [MCP 客户端 SDK](https://github.com/spacemit-robotics/agent-tools-mcp) · [Robot SDK 开发技能](https://github.com/spacemit-robotics/robot-skills) · [AI Gateway](https://github.com/spacemit-com/ai-gateway) |

## 查看完整文档和仓库

[K1 机器人应用案例](https://github.com/spacemit-com/docs-ros/blob/main/zh/k1/06_Robot_development/6.5_Robot_Application_Cases/index.md) · [K3 参考方案目录](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/index.md) · [K3 机器人开发指南](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/05-%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%BC%80%E5%8F%91/index.md)

[进迭时空文档中心](https://www.spacemit.com/community/document) · [浏览 spacemit-robotics 公开仓库](https://github.com/orgs/spacemit-robotics/repositories)

[返回进迭时空首页](../../README_zh.md)

