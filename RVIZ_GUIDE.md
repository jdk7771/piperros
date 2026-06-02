# Piper 机械臂 RViz 启动指南

## 原理

Docker 容器默认没有图形界面。要让容器里的 RViz 显示在宿主机桌面上，需要把宿主机的 X11 socket 和认证信息传给容器。

```
宿主机 (DISPLAY=:1)                     Docker 容器
┌─────────────────────┐                ┌──────────────────┐
│  X Server (Xorg)    │◄───X11 协议────│  RViz            │
│  /tmp/.X11-unix/X1  │   通过 socket   │  (Qt/OpenGL)     │
│  桌面环境 (GNOME)   │                │                  │
└─────────────────────┘                └──────────────────┘
```

## 1. 配置容器 X11 转发

### 1.1 确保宿主机允许本地连接

```bash
xhost +local:
```

### 1.2 创建带 X11 转发的容器

```bash
sudo docker run -d --name ros1_piper \
  --network host \
  --privileged \
  -e DISPLAY=:1 \
  -e QT_X11_NO_MITSHM=1 \
  -e XAUTHORITY=/home/jiang/.Xauthority \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -v /home/jiang/.Xauthority:/home/jiang/.Xauthority:ro \
  -v /home/jiang/my_ws/piperros:/workspace/piper_ros \
  ros:noetic \
  tail -f /dev/null
```

关键参数说明：

| 参数 | 作用 |
|------|------|
| `-e DISPLAY=:1` | 告诉容器用宿主机的显示器编号 |
| `-e QT_X11_NO_MITSHM=1` | 避免 Qt 程序（RViz）共享内存问题 |
| `-v /tmp/.X11-unix:/tmp/.X11-unix` | 挂载 X11 通信 socket，这是核心 |
| `-v /home/jiang/.Xauthority:...:ro` | 挂载 X11 认证文件（只读） |
| `--network host` | 使用宿主机网络（ROS 节点通信需要） |

### 1.3 如果容器已存在但没配 X11

需要先保存、删除、重建（保留已安装的依赖）：

```bash
# 保存当前容器状态为新镜像
sudo docker commit ros1_piper ros:noetic-piperros

# 停掉并删除旧容器
sudo docker stop ros1_piper
sudo docker rm ros1_piper

# 用新镜像创建容器（加上 X11 参数）
sudo docker run -d --name ros1_piper \
  --network host \
  --privileged \
  -e DISPLAY=:1 \
  -e QT_X11_NO_MITSHM=1 \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -v /home/jiang/my_ws/piperros:/workspace/piper_ros \
  ros:noetic-piperros \
  tail -f /dev/null
```

### 1.4 验证 X11 是否通

```bash
sudo docker exec ros1_piper bash -c 'apt-get install -y -qq mesa-utils && glxgears'
```

如果弹出齿轮动画窗口，说明 X11 转发成功。

---

## 2. 安装依赖

```bash
# 进入容器
sudo docker exec -it ros1_piper bash

# 安装 RViz 和 MoveIt
apt-get update
apt-get install -y ros-noetic-rviz ros-noetic-moveit ros-noetic-moveit-ros-visualization

# 安装 Python 依赖（真实硬件需要）
pip3 install python-can piper_sdk

# 退出容器
exit
```

---

## 3. 编译项目

```bash
sudo docker exec ros1_piper bash -c '
source /opt/ros/noetic/setup.bash
cd /workspace/piper_ros
catkin_make
'
```

---

## 4. 启动 RViz

### 4.1 方式一：MoveIt Demo（运动规划 + RViz）

启动 MoveIt + RViz 全套环境：

```bash
sudo docker exec ros1_piper bash -c '
source /opt/ros/noetic/setup.bash
source /workspace/piper_ros/devel/setup.bash
roslaunch piper_no_gripper_moveit demo.launch
'
```

这会自动启动 5 个节点：

| 节点 | 作用 |
|------|------|
| `rviz` | 3D 可视化界面 |
| `move_group` | MoveIt 运动规划核心 |
| `robot_state_publisher` | 发布机器人 TF 和状态 |
| `joint_state_publisher` | 发布虚拟关节角度 |
| `joint_moveit_ctrl_server` | 运动控制服务 |

RViz 窗口会在你的桌面上弹出，显示 Piper 机械臂的 3D 模型。

### 4.2 方式二：仅显示 URDF 模型（不含 MoveIt）

```bash
sudo docker exec ros1_piper bash -c '
source /opt/ros/noetic/setup.bash
source /workspace/piper_ros/devel/setup.bash
roslaunch piper_description piper_with_gripper/display_xacro.launch model:=piper_description.xacro
'
```

### 4.3 方式三：手动启动

分步启动，便于调试：

```bash
# 终端 1：启动 roscore
sudo docker exec ros1_piper bash -c '
source /opt/ros/noetic/setup.bash
source /workspace/piper_ros/devel/setup.bash
roscore
'

# 终端 2：启动 MoveIt move_group
sudo docker exec ros1_piper bash -c '
source /opt/ros/noetic/setup.bash
source /workspace/piper_ros/devel/setup.bash
roslaunch piper_no_gripper_moveit move_group.launch
'

# 终端 3：启动 RViz
sudo docker exec ros1_piper bash -c '
source /opt/ros/noetic/setup.bash
source /workspace/piper_ros/devel/setup.bash
roslaunch piper_no_gripper_moveit moveit_rviz.launch
'
```

---

## 5. 在 RViz 中控制机械臂

### 5.1 拖动示教

RViz 窗口左侧 → **MotionPlanning** 面板 → **Planning** 选项卡：

1. 勾选 **Allow Approximate IK Solutions**
2. 在 3D 视图中拖动机械臂末端球体到目标位姿
3. 点击 **Plan** 查看规划的轨迹
4. 点击 **Plan & Execute** 执行运动

### 5.2 命令行控制

```bash
# 关节弧度控制
rosservice call /joint_moveit_ctrl_arm "joint_states: [0.2, 0.2, -0.2, 0.3, -0.2, 0.5]
max_velocity: 0.5
max_acceleration: 0.5"

# 末端位姿控制
rosservice call /joint_moveit_ctrl_endpose "joint_endpose: [0.099, 0.008, 0.246, -0.09, 0.766, -0.022, 0.636]
max_velocity: 0.5
max_acceleration: 0.5"

# 夹爪控制
rosservice call /joint_moveit_ctrl_gripper "gripper: 0.035
max_velocity: 0.5
max_acceleration: 0.5"
```

---

## 6. RViz 界面说明

```
┌──────────────────────────────────────────────────────┐
│ File  Panels  Help                                     │
├────────────────────────┬─────────────────────────────┤
│ Displays               │                             │
│  ├─ Global Options     │                             │
│  ├─ Grid               │     3D 视图                  │
│  ├─ RobotModel         │    (Piper 机械臂模型)        │
│  ├─ MotionPlanning     │                             │
│  │   ├─ Planned Path   │                             │
│  │   └─ Start State    │                             │
│  └─ TF                 │                             │
├────────────────────────┤                             │
│ MotionPlanning 面板     │                             │
│  ├─ Context 选项卡      │                             │
│  ├─ Planning 选项卡     │                             │
│  └─ Scene Objects      │                             │
└────────────────────────┴─────────────────────────────┘
```

---

## 7. 常见问题

### Q: Authorization required, but no authorization protocol specified

```bash
# 在宿主机执行
xhost +local:
```

### Q: libGL error: failed to load driver

这是 GPU 驱动相关警告，不影响 RViz 使用，可以忽略。

### Q: RViz 窗口打开但全是灰色 / 内容不刷新

```bash
# 检查 DISPLAY 环境变量
echo $DISPLAY
# 应该输出 :1（或宿主机的显示器编号）

# 检查 X11 socket 是否挂载
ls /tmp/.X11-unix/
```

### Q: 想在容器内直接运行 rviz 命令（不通过 roslaunch）

```bash
source /opt/ros/noetic/setup.bash
source /workspace/piper_ros/devel/setup.bash
rosrun rviz rviz
```

然后手动加载配置文件：`File → Open Config → /workspace/piper_ros/src/piper_no_gripper_moveit/launch/moveit.rviz`

---

## 8. 快速参考

```bash
# 进入容器
sudo docker exec -it ros1_piper bash

# 在容器内初始化环境
source /opt/ros/noetic/setup.bash
source /workspace/piper_ros/devel/setup.bash

# 无夹爪 MoveIt + RViz
roslaunch piper_no_gripper_moveit demo.launch

# 有夹爪 MoveIt + RViz
roslaunch piper_with_gripper_moveit demo.launch

# 仅显示 URDF 模型
roslaunch piper_description piper_with_gripper/display_xacro.launch model:=piper_description.xacro

# 仅显示无夹爪 URDF 模型
roslaunch piper_description piper_no_gripper/display_no_gripper_xacro.launch model:=piper_no_gripper_description.xacro
```
