# Piper 机械臂 ROS1 Noetic Docker 环境配置指南

## 1. 项目概述

**piperros** 是 AgileX Piper 机械臂的 ROS1 Noetic 驱动与控制项目，支持仿真和真实硬件两种模式。

| 项目信息 | 详情 |
|----------|------|
| 仓库地址 | `git@github.com:jdk7771/piperros.git` |
| ROS 版本 | Noetic (ROS1) |
| 系统要求 | Ubuntu 20.04 / Docker |
| 机械臂 | AgileX Piper 6 轴机械臂 |

### 包含的功能包（11 个）

| 包名 | 说明 |
|------|------|
| `piper` | 单机械臂控制节点 |
| `piper_ctrl` | 机械臂底层控制器（MIT 模式/基础模式/重力补偿） |
| `piper_msgs` | 自定义 ROS 消息与服务定义 |
| `piper_description` | 机械臂 URDF/XACRO 模型描述 |
| `piper_moveit_config` | MoveIt 运动规划配置 |
| `piper_no_gripper_moveit` | 无夹爪版本 MoveIt 配置 |
| `piper_with_gripper_moveit` | 有夹爪版本 MoveIt 配置 |
| `moveit_ctrl` | MoveIt 运动规划控制服务 |
| `piper_gazebo` | Gazebo 物理仿真 |
| `piper_mujoco` | MuJoCo 物理仿真 |
| `piper_noetic` | Noetic 专用配置文件 |

---

## 2. 环境配置

### 2.1 宿主机环境

- **操作系统**: Ubuntu 22.04
- **源码路径**: `/home/jiang/my_ws/piperros`
- **Docker 镜像**: `ros:noetic` (2.94 GB)
- **容器名称**: `ros1_piper`

### 2.2 Docker 配置

#### 创建容器

```bash
sudo docker run -d --name ros1_piper \
  --network host \
  --privileged \
  -v /home/jiang/my_ws/piperros:/workspace/piper_ros \
  ros:noetic \
  tail -f /dev/null
```

| 参数 | 说明 |
|------|------|
| `--name ros1_piper` | 固定容器名称 |
| `--network host` | 使用宿主机网络（ROS 节点通信） |
| `--privileged` | 允许访问 CAN/USB 等硬件设备 |
| `-v` | 挂载源码目录到容器内 `/workspace/piper_ros` |

#### 进入容器

```bash
# 容器运行中
sudo docker exec -it ros1_piper bash

# 容器已停止
sudo docker start ros1_piper
sudo docker exec -it ros1_piper bash
```

### 2.3 依赖安装

#### 系统与 ROS 依赖

```bash
apt-get update
apt-get install -y \
  python3-pip python3-rosdep python3-catkin-tools \
  ros-noetic-moveit \
  ros-noetic-joint-state-publisher \
  ros-noetic-joint-state-publisher-gui \
  ros-noetic-robot-state-publisher \
  ros-noetic-xacro \
  ros-noetic-control-msgs \
  ros-noetic-ros-control \
  ros-noetic-ros-controllers \
  ros-noetic-gazebo-ros \
  ros-noetic-gazebo-ros-control \
  ros-noetic-effort-controllers \
  ros-noetic-joint-trajectory-controller \
  ros-noetic-moveit-ros-visualization \
  ros-noetic-ruckig \
  ros-noetic-warehouse-ros \
  ros-noetic-rosparam-shortcuts \
  ros-noetic-srdfdom
```

#### Python 依赖

```bash
pip3 install python-can piper_sdk
```

### 2.4 编译

```bash
source /opt/ros/noetic/setup.bash
cd /workspace/piper_ros
catkin_make
source devel/setup.bash
```

---

## 3. 环境初始化（每次进入容器）

```bash
source /opt/ros/noetic/setup.bash
source /workspace/piper_ros/devel/setup.bash
```

---

## 4. 使用方式

### 4.1 仿真模式（无硬件，已通过验证 ✅）

无需连接真实机械臂，使用 fake controller 进行运动规划仿真。

#### 启动 MoveIt Demo（无夹爪）

```bash
roslaunch piper_no_gripper_moveit demo.launch use_rviz:=false
```

#### 启动 MoveIt Demo（有夹爪）

```bash
roslaunch piper_with_gripper_moveit demo.launch use_rviz:=false
```

#### 关节弧度控制

```bash
rosservice call /joint_moveit_ctrl_arm "joint_states: [0.2, 0.2, -0.2, 0.3, -0.2, 0.5]
max_velocity: 0.5
max_acceleration: 0.5"
```

#### 末端位姿控制

```bash
rosservice call /joint_moveit_ctrl_endpose "joint_endpose: [0.099, 0.008, 0.246, -0.09, 0.766, -0.022, 0.636]
max_velocity: 0.5
max_acceleration: 0.5"
```

#### 夹爪控制

```bash
rosservice call /joint_moveit_ctrl_gripper "gripper: 0.035
max_velocity: 0.5
max_acceleration: 0.5"
```

### 4.2 真实硬件模式

#### Step 1: 激活 CAN 模块

```bash
# 单 USB-CAN 模块
bash can_activate.sh can0 1000000

# 多 USB-CAN 模块
sudo ethtool -i can0 | grep bus        # 记录 bus-info
bash can_activate.sh can_piper 1000000 "1-2:1.0"
```

#### Step 2: 启动控制节点

```bash
# 方式 1: 命令行
rosrun piper piper_ctrl_single_node.py _can_port:=can0 _auto_enable:=true

# 方式 2: launch 文件
roslaunch piper start_single_piper.launch can_port:=can0 auto_enable:=true

# 方式 3: launch + RViz
roslaunch piper start_single_piper_rviz.launch
```

#### Step 3: 使能机械臂

```bash
# 通过服务调用
rosservice call /enable_srv "enable_request: true"

# 通过话题发布
rostopic pub /enable_flag std_msgs/Bool "data: true"
```

#### Step 4: 关节控制

```bash
rostopic pub /joint_states sensor_msgs/JointState "header:
  seq: 0
  stamp: {secs: 0, nsecs: 0}
  frame_id: ''
name: ['']
position: [0.2, 0.2, -0.2, 0.3, -0.2, 0.5, 0.01]
velocity: [0, 0, 0, 0, 0, 0, 10]
effort: [0, 0, 0, 0, 0, 0, 0.5]"
```

#### 其他控制服务

```bash
rosservice call /go_zero_srv "is_mit_mode: false"    # 归零
rosservice call /stop_srv                              # 停止（阻尼下落）
rosservice call /reset_srv                             # 重置（立刻掉电）
rosservice call /gripper_srv "..."                     # 夹爪控制
```

---

## 5. ROS 接口说明

### 5.1 话题列表

| 话题 | 类型 | 说明 |
|------|------|------|
| `/joint_states` | `sensor_msgs/JointState` | 关节控制命令（7 关节：J1-J6 + 夹爪） |
| `/arm_status` | `piper_msgs/PiperStatusMsg` | 机械臂状态反馈 |
| `/enable_flag` | `std_msgs/Bool` | 使能标志位 |
| `/end_pose` | `geometry_msgs/Pose` | 末端位姿（四元数） |
| `/end_pose_euler` | `piper_msgs/PiperEulerPose` | 末端位姿（欧拉角） |
| `/joint_states_single` | `sensor_msgs/JointState` | 关节状态反馈 |
| `/pos_cmd` | `piper_msgs/PosCmd` | 末端位置控制 |

### 5.2 服务列表

| 服务 | 类型 | 说明 |
|------|------|------|
| `/enable_srv` | `piper_msgs/Enable` | 使能/失能 |
| `/go_zero_srv` | `piper_msgs/GoZero` | 归零 |
| `/gripper_srv` | `piper_msgs/Gripper` | 夹爪控制 |
| `/reset_srv` | `std_srvs/Empty` | 重置 |
| `/stop_srv` | `std_srvs/Empty` | 停止 |
| `/joint_moveit_ctrl_arm` | `moveit_ctrl/JointMoveitCtrl` | MoveIt 关节控制 |
| `/joint_moveit_ctrl_endpose` | `moveit_ctrl/JointMoveitCtrl` | MoveIt 末端控制 |
| `/joint_moveit_ctrl_gripper` | `moveit_ctrl/JointMoveitCtrl` | MoveIt 夹爪控制 |
| `/joint_moveit_ctrl_piper` | `moveit_ctrl/JointMoveitCtrl` | MoveIt 联合控制 |

### 5.3 关节限位

| 关节 | 弧度范围 | 角度范围 | 最大速度 (rad/s) |
|------|----------|----------|-------------------|
| joint1 | [-2.618, 2.618] | [-150°, 150°] | 3.0 |
| joint2 | [0, 3.14] | [0°, 180°] | 3.0 |
| joint3 | [-2.967, 0] | [-170°, 0°] | 3.0 |
| joint4 | [-1.745, 1.745] | [-100°, 100°] | 3.0 |
| joint5 | [-1.22, 1.22] | [-70°, 70°] | 3.0 |
| joint6 | [-2.094, 2.094] | [-120°, 120°] | 3.0 |

---

## 6. 仿真环境

### 6.1 Gazebo 仿真

```bash
# 有夹爪
roslaunch piper_gazebo piper_gazebo.launch

# 无夹爪
roslaunch piper_gazebo piper_no_gripper_gazebo.launch
```

### 6.2 MuJoCo 仿真

```bash
# 有夹爪
roslaunch piper_mujoco piper_mujoco.launch

# 无夹爪
roslaunch piper_mujoco piper_no_gripper_mujoco.launch
```

---

## 7. 验证结果记录

| # | 验证项 | 结果 |
|---|--------|------|
| 1 | URDF 模型解析 (9 个文件) | ✅ 全部通过 |
| 2 | XACRO 模型生成 | ✅ piper / gazebo / piper_camera |
| 3 | Python 脚本编译 (9 个) | ✅ 全部通过 |
| 4 | 自定义消息 `PiperStatusMsg` `PiperEulerPose` `PosCmd` | ✅ 正常注册 |
| 5 | 自定义服务 `Enable` `GoZero` `Gripper` | ✅ 正常注册 |
| 6 | MoveIt 消息与服务 | ✅ `JointMoveitCtrl` 正常注册 |
| 7 | Launch 文件语法 | ✅ 全部通过 |
| 8 | roscore 启动 | ✅ 正常 |
| 9 | MoveIt Demo (fake controller) | ✅ move_group 初始化成功 |
| 10 | 运动规划管道 (OMPL + CHOMP + Pilz) | ✅ 加载成功 |
| 11 | 关节空间运动规划 | ✅ 规划+执行成功 |

---

## 8. 常见问题

### Q: 容器启动失败

```bash
sudo docker start ros1_piper
sudo docker exec -it ros1_piper bash
```

### Q: CAN 通信异常

```
使能状态: False
<class 'can.exceptions.CanError'> Message NOT sent
```

解决方法：
1. 检查绿色端子是否紧连
2. 重新拔插 CAN 模块 USB
3. 机械臂重新上电
4. 重新激活 CAN 模块

### Q: MoveIt 编译报错

可直接安装官方 moveit：
```bash
sudo apt install ros-$ROS_DISTRO-moveit
```
然后在 `src/piper_moveit/moveit-1.1.11` 目录下创建 `CATKIN_IGNORE` 文件，删除 `build/` 和 `devel/` 后重新编译。

### Q: URDF 版本选择

| 固件版本 | URDF 文件 |
|----------|-----------|
| < S-V1.6-3 | `piper_description_old.urdf` |
| >= S-V1.6-3 | `piper_description.urdf`（默认） |

---

## 9. 参考链接

- [项目原始仓库](https://github.com/agilexrobotics/piper_ros)
- [MoveIt 官方文档](https://moveit.ros.org/)
- [ROS Noetic Wiki](https://wiki.ros.org/noetic)
