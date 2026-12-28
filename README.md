# ROS 2 Assignment — Differential Drive Mobile Robot (`mobilebot_description`)

A ROS 2 Humble robot modeling and simulation workspace implementing a modular differential-drive mobile robot (`mobilebot`) from scratch using Xacro, visualized in RViz2, and simulated in Gazebo Fortress (`ign gazebo`) with differential-drive teleoperation and odometry feedback.

---

## Overview

### Task 01 — Differential Drive Robot Model (URDF / Xacro + RViz2)
- Created the `mobilebot_description` ROS 2 (`ament_cmake`) package.
- Defined robot parameters in `urdf/properties.xacro` (`wheel_radius = 0.05 m`, `wheel_separation = 0.30 m`, chassis, wheel, and caster dimensions/masses/colors).
- Implemented reusable Xacro link macros (`box_link`, `wheel_link`, `caster_link`) with full visual, collision, and inertial definitions in `urdf/macros.xacro`.
- Assembled the full robot kinematic tree in `urdf/mobilebot.urdf.xacro` and verified frames and wheel joints in RViz2 via `launch/display.launch.xml`.

### Task 02 — Gazebo Fortress Simulation, Teleop & Odometry
- Added Gazebo Fortress plugins and low-friction front caster properties in `urdf/gz_properties.xacro`:
  - `JointStatePublisher` (`/joint_states`)
  - `DiffDrive` (`/cmd_vel` → `base_to_left_wheel` & `base_to_right_wheel`)
  - `OdometryPublisher` (`/odom` and `odom` → `base_footprint` TF at 50 Hz)
- Configured bidirectional ROS 2 ↔ Gazebo topic bridging in `config/ros_gz_bridge.yaml`.
- Added `launch/bringup.launch.xml` to start Gazebo Fortress, spawn `mobilebot`, run `robot_state_publisher`, bridge topics, and launch RViz2 with simulated time (`use_sim_time: true`).
- Verified keyboard teleoperation (`teleop_twist_keyboard`) and real-time `/odom` visualization in RViz2.

---

## Repository Structure

```text
ROS2_Assignment/
├── photos/                                       # Task 01 & Task 02 verification screenshots
│   ├── task01_rviz2_mobilebot.png
│   ├── task01_rviz2_mobilebot_with_sliders.png
│   ├── task01_rviz2_side_view.png
│   ├── task01_rviz2_side_view2.png
│   ├── task01_rviz2_under_side.png
│   ├── task2_gazebo.png
│   └── task02_rviz2.png
└── src/
    └── mobilebot_description/
        ├── CMakeLists.txt
        ├── package.xml
        ├── config/
        │   ├── ros_gz_bridge.yaml                # ROS 2 <-> Gazebo topic bridge configuration
        │   └── rviz_config.rviz                  # Saved RViz2 display layout
        ├── launch/
        │   ├── display.launch.xml                # Task 01: RViz2 + joint_state_publisher_gui
        │   └── bringup.launch.xml                # Task 02: Gazebo Fortress + RViz2 + bridge
        └── urdf/
            ├── properties.xacro                  # Dimensions, masses, and colors
            ├── macros.xacro                      # Reusable box, wheel, and caster macros
            ├── gz_properties.xacro               # Gazebo plugins and caster friction
            └── mobilebot.urdf.xacro              # Top-level robot URDF assembly
```

---

## Robot Specifications

| Component | Parameter | Value |
| :--- | :--- | :--- |
| **Drive Geometry** | Wheel Radius (`wheel_radius`) | `0.05 m` |
| | Wheel Separation (`wheel_separation`) | `0.30 m` |
| **Chassis (`base_link`)** | Dimensions (`L × W × H`) | `0.36 m × 0.24 m × 0.10 m` |
| | Mass | `2.0 kg` |
| **Drive Wheels (`left_wheel_link`, `right_wheel_link`)** | Width × Radius | `0.04 m × 0.05 m` |
| | Mass (each) | `0.2 kg` |
| | Joint Type & Axis | `continuous`, axis `(0, 1, 0)` |
| **Front Caster (`caster_wheel_link`)** | Radius | `0.025 m` |
| | Mass | `0.1 kg` |
| | Friction (`mu1`, `mu2`) | `0.001`, `0.001` |

**TF Tree:** `odom` *(Gazebo)* → `base_footprint` → `base_link` → `{left_wheel_link, right_wheel_link, caster_wheel_link}`

---

## ROS 2 ↔ Gazebo Topic Bridge

Configured in [`src/mobilebot_description/config/ros_gz_bridge.yaml`](src/mobilebot_description/config/ros_gz_bridge.yaml):

| Topic | ROS 2 Message Type | Gazebo Message Type | Direction |
| :--- | :--- | :--- | :--- |
| `/clock` | `rosgraph_msgs/msg/Clock` | `ignition.msgs.Clock` | `GZ_TO_ROS` |
| `/joint_states` | `sensor_msgs/msg/JointState` | `ignition.msgs.Model` | `GZ_TO_ROS` |
| `/cmd_vel` | `geometry_msgs/msg/Twist` | `ignition.msgs.Twist` | `ROS_TO_GZ` |
| `/odom` | `nav_msgs/msg/Odometry` | `ignition.msgs.Odometry` | `GZ_TO_ROS` |
| `/tf` | `tf2_msgs/msg/TFMessage` | `ignition.msgs.Pose_V` | `GZ_TO_ROS` |

---

## Prerequisites

Tested on **Ubuntu 22.04** with **ROS 2 Humble** and **Gazebo Fortress (`ign gazebo`)**.

Install the required packages:

```bash
sudo apt update
sudo apt install -y \
  python3-colcon-common-extensions \
  ros-humble-xacro \
  ros-humble-robot-state-publisher \
  ros-humble-joint-state-publisher-gui \
  ros-humble-rviz2 \
  ros-humble-ros-gz \
  ros-humble-teleop-twist-keyboard
```

---

## Clone & Build

```bash
git clone https://github.com/KLP-codebase/ROS2_Assignment.git
cd ROS2_Assignment
source /opt/ros/humble/setup.bash
colcon build --symlink-install
source install/setup.bash
```

All paths in Xacro and launch files use `$(find mobilebot_description)` and `$(find-pkg-share mobilebot_description)` so the workspace builds and runs portably from any directory.

---

## Usage

### 1. Task 01 — Visualize Robot Model in RViz2

```bash
source /opt/ros/humble/setup.bash
source install/setup.bash
ros2 launch mobilebot_description display.launch.xml
```

This launches `robot_state_publisher`, `joint_state_publisher_gui`, and `rviz2` with `config/rviz_config.rviz`. Use the sliders in the Joint State Publisher GUI to rotate `base_to_left_wheel` and `base_to_right_wheel`.

### 2. Task 02 — Spawn in Gazebo Fortress & Drive via Keyboard

**Terminal 1 — Launch Gazebo, ROS–Gazebo bridge, and RViz2:**

```bash
source /opt/ros/humble/setup.bash
source install/setup.bash
ros2 launch mobilebot_description bringup.launch.xml
```

**Terminal 2 — Drive with `teleop_twist_keyboard`:**

```bash
source /opt/ros/humble/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args --remap cmd_vel:=/cmd_vel
```

**Visualizing Odometry in RViz2:**
1. Under **Global Options**, change **Fixed Frame** from `base_footprint` to `odom`.
2. Click **Add → By display type → Odometry**, then set **Topic** to `/odom`.
3. Drive the robot using the keyboard teleop terminal (`i`, `j`, `l`, `,`, `k`) to observe real-time motion in Gazebo and odometry arrows in RViz2.

---

## Screenshots

### Task 01 — RViz2 Model & Joint Verification

| Robot Model & TF Frames | Joint State Sliders |
| :---: | :---: |
| ![RViz2 Mobilebot](photos/task01_rviz2_mobilebot.png) | ![RViz2 Mobilebot with Sliders](photos/task01_rviz2_mobilebot_with_sliders.png) |

| Side View | Underside View (Caster & Drive Wheels) |
| :---: | :---: |
| ![RViz2 Side View](photos/task01_rviz2_side_view.png) | ![RViz2 Underside View](photos/task01_rviz2_under_side.png) |

### Task 02 — Gazebo Fortress Simulation & RViz2 Odometry

| Gazebo Fortress (`empty.sdf`) | RViz2 `/odom` Trajectory Visualization |
| :---: | :---: |
| ![Gazebo Fortress Simulation](photos/task2_gazebo.png) | ![RViz2 Odometry Display](photos/task02_rviz2.png) |
