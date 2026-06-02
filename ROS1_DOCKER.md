sudo docker start ros1_piper
  sudo docker exec -it ros1_piper bash
  source /opt/ros/noetic/setup.bash
  cd /workspace/piper_ros


# ROS1 Noetic Docker Usage

This project is intended to run ROS1 Noetic inside Docker on an Ubuntu 22.04 host.
The host keeps the source code, while the container provides the Ubuntu 20.04 +
ROS1 Noetic runtime.

## 1. Pull the ROS1 Image

```bash
sudo docker pull osrf/ros:noetic-desktop-full
```

## 2. Start the Container

Run this once to create and enter the container:

```bash
sudo docker run -it --name ros1_piper \
  --network host \
  --privileged \
  -v /home/zeno/my_wk:/workspace \
  osrf/ros:noetic-desktop-full \
  bash
```

What the options mean:

- `--name ros1_piper`: gives the container a fixed name.
- `--network host`: lets ROS1 use the host network directly.
- `--privileged`: allows access to devices such as CAN/USB interfaces.
- `-v /home/zeno/my_wk:/workspace`: maps the host workspace into the container.

Inside the container:

```bash
source /opt/ros/noetic/setup.bash
cd /workspace/piper_ros
```

## 3. Re-enter the Existing Container

If the container already exists and is running:

```bash
sudo docker exec -it ros1_piper bash
```

If the container exists but is stopped:

```bash
sudo docker start ros1_piper
sudo docker exec -it ros1_piper bash
```

## 4. Test ROS1

Inside the container:

```bash
source /opt/ros/noetic/setup.bash
roscore
```

Open another terminal and enter the same container:

```bash
sudo docker exec -it ros1_piper bash
source /opt/ros/noetic/setup.bash
rostopic list
```

## 5. Build the Workspace

After `piper_ctrl` is prepared under `piper_ros/src`:

```bash
source /opt/ros/noetic/setup.bash
cd /workspace/piper_ros
catkin_make
source devel/setup.bash
```

## 6. Notes

The source code is stored on the host:

```text
/home/zeno/my_wk/piper_ros
```

The same files appear inside Docker at:

```text
/workspace/piper_ros
```

Changes made on the host are visible immediately inside the container.
