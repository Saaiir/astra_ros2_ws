# astra_ros2_ws

ROS 2 workspace for the **original Orbbec Astra Pro** using `ros2_astra_camera`, patched to build and run cleanly on ROS 2 Jazzy.

> **Note:** Official `OrbbecSDK_ROS2` (including `v2-main`) did not provide suitable support for the legacy OpenNI-based Astra Pro, so this workspace uses the community `ros2_astra_camera` driver (with its bundled OpenNI2 libraries in `openni2_redist/x64`).

## Before You Start: Check Your Setup

Run these commands to confirm your system and camera match the tested environment:

| Check               | Command         | Expected Output |
|       ---           |         ---     |       ---       |
| **Ubuntu version** | `lsb_release -a` | Ubuntu 24.04.4 LTS |
| **Architecture** | `uname -m` | `x86_64` |
| **ROS 2 distribution** | `echo $ROS_DISTRO` | `jazzy` |
| **Camera USB devices** | `lsusb` | Both `2bc5:0403` (depth) and `2bc5:0501` (RGB/UVC) |


## 1. Prerequisites

Install the required system library before building:

```bash
sudo apt update
sudo apt install -y libuvc-dev
```

## 2. Clone & Build

```bash
git clone https://github.com/saaiir/astra_ros2_ws.git
cd astra_ros2_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build
source install/setup.bash
```

## 3. USB Permissions (`udev` Rule for RGB/UVC)

The Astra Pro exposes separate USB interfaces for depth (`0403`) and RGB/UVC (`0501`). If the RGB interface reports `Permission denied`, add the rule to `/etc/udev/rules.d/56-orbbec-usb.rules` by running this command in your terminal:

```bash
echo 'SUBSYSTEM=="usb", ATTR{idProduct}=="0501", ATTR{idVendor}=="2bc5", MODE:="0666", OWNER:="root", GROUP:="video", SYMLINK+="astrauvc"' | sudo tee -a /etc/udev/rules.d/56-orbbec-usb.rules
```

Reload the `udev` rules:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Unplug and replug the camera, then verify `/dev/astrauvc` exists with `crw-rw-rw-` permissions:

```bash
ls -la /dev/astrauvc
```

## 4. Verify & Run

Confirm the workspace executables and detect the camera:

```bash
source ~/astra_ros2_ws/install/setup.bash
ros2 pkg executables astra_camera
ros2 run astra_camera list_devices_node
```

Start the camera node with depth, color, and UVC enabled:

```bash
ros2 run astra_camera astra_camera_node \
  --ros-args \
  -p enable_depth:=true \
  -p enable_color:=true \
  -p use_uvc_camera:=true
```