# AI Robot examples and ROS 2 packages

Find reference robot solutions by model, or find ROS 2 packages and Robot SDK components by function. Before setup, confirm the target board, Bianbu release and ROS 2 version.

[Install ROS 2 on K1](https://github.com/spacemit-com/docs-ros/blob/main/en/k1/06_Robot_development/6.1_OS_Preparation/6.1.2_ROS2_Installation.md) · [Install ROS 2 on K3](https://github.com/spacemit-com/docs-ros/blob/main/en/k3/06-%E7%B3%BB%E7%BB%9F%E4%B8%8E%E5%B9%B3%E5%8F%B0/6.6-ROS2/6.6.1-ROS2-INSTALL.md) · [Robot SDK manifest](https://github.com/spacemit-robotics/manifest)

## Find examples by robot model

| Robot | Scope | Docs and repositories |
| --- | --- | --- |
| Reachy Mini | K3 CoM260 desktop robot with visual tracking and voice interaction | [Guide (Chinese)](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/3.1-%E6%A1%8C%E9%9D%A2%E6%9C%BA%E5%99%A8%E4%BA%BAReachy-mini.md) · [Source](https://github.com/spacemit-robotics/reachy_mini) |
| Linksee | K3 ROS 2 wheeled robot with base integration, mapping and depth-based grasping | [Guide (Chinese)](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/3.2-%E8%BD%AE%E5%BC%8F%E6%9C%BA%E5%99%A8%E4%BA%BALinksee.md) · [Source](https://github.com/spacemit-robotics/linksee) |
| Unitree Go2 | K3 quadruped application with board configuration and deployment guide | [Guide (Chinese)](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/3.6-%E5%9B%9B%E8%B6%B3%E6%9C%BA%E5%99%A8%E4%BA%BAUnitree-Go2.md) · [Source](https://github.com/spacemit-robotics/unitree-go2) |
| Unitree G1 | K3 humanoid simulation and hardware deployment. Check the repository for the applicable support policy. | [Hardware deployment guide (Chinese)](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/3.4-%E4%BA%BA%E5%BD%A2%E6%9C%BA%E5%99%A8%E4%BA%BA/3.4.10-G1%E5%AE%9E%E6%9C%BA%E9%83%A8%E7%BD%B2.md) · [Source](https://github.com/spacemit-robotics/humanoid_unitree_g1) |
| LingLong L1 | K3 humanoid with MuJoCo simulation and a hardware backend | [Hardware deployment guide (Chinese)](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/3.4-%E4%BA%BA%E5%BD%A2%E6%9C%BA%E5%99%A8%E4%BA%BA/3.4.9-%E7%81%B5%E9%BE%99%E5%AE%9E%E6%9C%BA%E9%83%A8%E7%BD%B2.md) · [Source](https://github.com/spacemit-robotics/humanoid_linglong) |
| LeRobot | K3 robot-arm training, inference, ONNX deployment and task examples | [Guide (Chinese)](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/3.3-%E6%9C%BA%E6%A2%B0%E8%87%82/index.md) · [lerobot_app](https://github.com/spacemit-robotics/lerobot_app) · [leisaac](https://github.com/spacemit-robotics/leisaac) |
| WHEELTEC mobile robot | K1 integration case | [Guide](https://github.com/spacemit-com/docs-ros/blob/main/en/k1/06_Robot_development/6.5_Robot_Application_Cases/6.5.4_WHEELTEC-robot-adaptation/1_adaptation-for-WHEELTEC-robot.md) |

**More MuJoCo simulation examples**

[Unitree R1](https://github.com/spacemit-robotics/humanoid_unitree_r1) · [Unitree H1-2](https://github.com/spacemit-robotics/humanoid_unitree_h1_2) · [Unitree Go1](https://github.com/spacemit-robotics/humanoid_unitree_go1) · [QingLong](https://github.com/spacemit-robotics/humanoid_qinglong) · [TianGong](https://github.com/spacemit-robotics/humanoid_tiangong)

See the shared humanoid control layer and model manifest at [humanoid_common](https://github.com/spacemit-robotics/humanoid_common) · [Model manifest](https://github.com/spacemit-robotics/manifest/blob/main/application/humanoid.xml).

## Find reference applications by task

| Project | Scope | Docs and repositories |
| --- | --- | --- |
| AI Cubpet | K1 example for local voice interaction and motion control | [ai-cubpet](https://github.com/spacemit-robotics/ai-cubpet) |
| Dice Arena | K3 robot-arm grasping, dice recognition and voice output | [Guide (Chinese)](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/3.3-%E6%9C%BA%E6%A2%B0%E8%87%82/3.3.4-%E6%91%87%E9%AA%B0%E5%AD%90%E5%BA%94%E7%94%A8.md) · [dice_arena](https://github.com/spacemit-robotics/dice_arena) |
| Omni Agent | Robot voice interaction example combining VAD, ASR, LLM and TTS | [omni-agent](https://github.com/spacemit-robotics/omni-agent) |
| RiVision | K3 reference design for edge video streaming inference and analysis | [Guide (Chinese)](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/3.5-%E6%99%BA%E8%83%BD%E8%A7%86%E9%A2%91%E5%88%86%E6%9E%90Rivision.md) · [rivision](https://github.com/spacemit-robotics/rivision) |

## Find ROS 2 packages and SDK components by function

| Function | Manifest | Common repositories |
| --- | --- | --- |
| Perception | [Perception manifest](https://github.com/spacemit-robotics/manifest/blob/main/ros2/perception.xml) | [Object detection](https://github.com/spacemit-robotics/ros2_object_detection) · [Body pose](https://github.com/spacemit-robotics/ros2_body_pose) · [Gesture recognition](https://github.com/spacemit-robotics/ros2_gesture_recognition) · [Instance segmentation](https://github.com/spacemit-robotics/ros2_instance_seg) · [Person following](https://github.com/spacemit-robotics/ros2_person_follow) |
| Localization and mapping | [SLAM manifest](https://github.com/spacemit-robotics/manifest/blob/main/ros2/slam.xml) | [SpacemiT VSLAM](https://github.com/spacemit-robotics/ros2_spacemit_vslam) · [Cartographer](https://github.com/spacemit-robotics/ros2_cartographer_run) · [SLAM Toolbox](https://github.com/spacemit-robotics/ros2_slam_toolbox_run) · [RTAB-Map](https://github.com/spacemit-robotics/ros2_rtabmap_run) · [ORB-SLAM3](https://github.com/spacemit-robotics/ros2_orbslam3_run) |
| Navigation and motion planning | [Planning manifest](https://github.com/spacemit-robotics/manifest/blob/main/ros2/planning.xml) | [Nav2](https://github.com/spacemit-robotics/ros2_nav2) · [MoveIt 2](https://github.com/spacemit-robotics/ros2_moveit2) |
| Robot control | [ROS 2 control manifest](https://github.com/spacemit-robotics/manifest/blob/main/ros2/control.xml) · [SDK control components](https://github.com/spacemit-robotics/manifest/blob/main/component/control.xml) | [Base](https://github.com/spacemit-robotics/ros2_base) · [Gimbal](https://github.com/spacemit-robotics/ros2_gimbal) · [Arm](https://github.com/spacemit-robotics/ros2_arm) · [Manipulation](https://github.com/spacemit-robotics/manipulation) |
| Sensors and peripherals | [ROS 2 peripherals manifest](https://github.com/spacemit-robotics/manifest/blob/main/ros2/peripherals.xml) · [SDK peripherals manifest](https://github.com/spacemit-robotics/manifest/blob/main/component/peripherals.xml) | [IMU](https://github.com/spacemit-robotics/peripherals-imu) · [LiDAR](https://github.com/spacemit-robotics/peripherals-lidar) · [Motors](https://github.com/spacemit-robotics/peripherals-motor) |
| Simulation and visualization | [Simulation manifest](https://github.com/spacemit-robotics/manifest/blob/main/ros2/simulation.xml) · [Tools manifest](https://github.com/spacemit-robotics/manifest/blob/main/ros2/tools.xml) | [MuJoCo](https://github.com/spacemit-robotics/simulation_mujoco) · [ROS 2 visualization](https://github.com/spacemit-robotics/ros2_visualization) |
| Media and video streaming | [Multimedia manifest](https://github.com/spacemit-robotics/manifest/blob/main/component/multimedia.xml) | [Real-time video SDK](https://github.com/spacemit-robotics/realtime-link) · [MPP](https://github.com/spacemit-com/mpp) |
| Voice, models and Agent integration | [Model components](https://github.com/spacemit-robotics/manifest/blob/main/component/model_zoo.xml) · [Agent tools](https://github.com/spacemit-robotics/manifest/blob/main/component/agent_tools.xml) | [MCP client SDK](https://github.com/spacemit-robotics/agent-tools-mcp) · [Robot SDK development skills](https://github.com/spacemit-robotics/robot-skills) · [AI Gateway](https://github.com/spacemit-com/ai-gateway) |

## Browse complete documentation and repositories

[K1 robot application cases](https://github.com/spacemit-com/docs-ros/blob/main/en/k1/06_Robot_development/6.5_Robot_Application_Cases/index.md) · [K3 reference design index (Chinese)](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/03-%E5%8F%82%E8%80%83%E6%96%B9%E6%A1%88/index.md) · [K3 robot development guide (Chinese)](https://github.com/spacemit-com/docs-ros/blob/main/zh/k3/05-%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%BC%80%E5%8F%91/index.md)

[SpacemiT documentation center](https://www.spacemit.com/community/document) · [Browse public spacemit-robotics repositories](https://github.com/orgs/spacemit-robotics/repositories)

[Back to the SpacemiT homepage](../README.md)
