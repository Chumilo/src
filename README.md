# mecanumbot_controller

![ROS2](https://img.shields.io/badge/ROS2-Humble-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Build](https://img.shields.io/badge/build-colcon-orange)

Control package for a **four-wheel mobile robot** using **ROS 2** and **ros2_control**.

This package implements a simple ROS 2 node that converts velocity commands (`cmd_vel`) into wheel velocity commands and sends them to a **JointGroupVelocityController**.

The project is designed to be integrated with a robot described using **URDF/Xacro + ros2_control**.

---

# Features

- ROS 2 node for converting velocity commands → wheel velocities
- Integration with **ros2_control**
- Controller configuration using **YAML**
- Compatible with **4-wheel differential-style robots**
- Modular design compatible with **simulation or real hardware**

---

# Architecture

The controller operates with the following data flow:

```
cmd_vel (TwistStamped)
        │
        ▼
simple_controller node
        │
        ▼
Float64MultiArray
        │
        ▼
JointGroupVelocityController
        │
        ▼
wheel joints
```

### Control Flow

1. A velocity command is received through `cmd_vel`
2. The controller computes left/right wheel velocities
3. Wheel commands are published to `ros2_control`
4. `ros2_control` applies the commands to the robot joints

---

# Repository Structure

```
mecanumbot_controller
│
├── config
│   └── mecanumbot_controllers.yaml
│
├── launch
│   └── controller.launch.py
│
├── mecanumbot_controller
│   └── simple_controller.py
│
├── CMakeLists.txt
├── package.xml
└── README.md
```

---

# Package Description

## config/

Contains configuration for **ros2_control controllers**.

Defined controllers include:

- `joint_state_broadcaster`
- `JointGroupVelocityController`

These controllers expose joint states and apply velocity commands to the robot wheels.

---

## launch/

Launch files used to **spawn ros2_control controllers**.

Example launch file:

```
controller.launch.py
```

This launch file starts:

- `joint_state_broadcaster`
- `simple_velocity_controller`

---

## mecanumbot_controller/

Contains the main ROS 2 node.

```
simple_controller.py
```

Responsibilities:

- Subscribes to velocity commands
- Computes wheel velocities
- Publishes wheel commands to the controller

---

# Requirements

## Operating System

Ubuntu 22.04

## ROS 2

ROS 2 **Humble Hawksbill** (recommended)

---

# Dependencies

Install the required ROS packages:

```bash
sudo apt install ros-humble-ros2-control
sudo apt install ros-humble-ros2-controllers
sudo apt install ros-humble-controller-manager
```

---

# Installation

Clone the repository into your ROS 2 workspace.

```bash
cd ~/ros2_ws/src
git clone https://github.com/Chumilo/src.git
```

Build the workspace:

```bash
cd ~/ros2_ws
colcon build
```

Source the workspace:

```bash
source install/setup.bash
```

---

# Usage

## 1 Launch controllers

Start the ros2_control controllers:

```bash
ros2 launch mecanumbot_controller controller.launch.py
```

---

## 2 Run the control node

```bash
ros2 run mecanumbot_controller simple_controller.py
```

The node will start listening for velocity commands.

---

## 3 Send a velocity command

Example command:

```bash
ros2 topic pub /mecanumbot_controller/cmd_vel geometry_msgs/msg/TwistStamped "
twist:
  linear:
    x: 0.5
  angular:
    z: 0.3
"
```

This command will move the robot forward while rotating.

---

# Topics

## Subscribed Topics

| Topic | Type | Description |
|------|------|-------------|
| `/mecanumbot_controller/cmd_vel` | `geometry_msgs/TwistStamped` | Robot velocity command |

---

## Published Topics

| Topic | Type | Description |
|------|------|-------------|
| `/simple_velocity_controller/commands` | `std_msgs/Float64MultiArray` | Wheel velocity commands |

---

# Controller Configuration

Controller configuration is defined in:

```
config/mecanumbot_controllers.yaml
```

Example controllers:

```
joint_state_broadcaster
simple_velocity_controller
```

The `JointGroupVelocityController` applies velocity commands to multiple joints simultaneously.

---

# Integration Requirements

This package requires a robot description that includes **ros2_control hardware interfaces**.

Your URDF/Xacro must contain:

- `<ros2_control>` tag
- velocity command interfaces
- wheel joints matching the controller configuration

Example wheel joints:

```
wheel_front_left_joint
wheel_front_right_joint
wheel_rear_left_joint
wheel_rear_right_joint
```

---

# Testing

Check if controllers are running:

```bash
ros2 control list_controllers
```

You should see controllers in the **active** state.

To inspect commands:

```bash
ros2 topic echo /simple_velocity_controller/commands
```

---

# Future Improvements

Possible enhancements include:

- Proper **Mecanum kinematics**
- Integration with **Gazebo simulation**
- Hardware interface support
- Parameterized wheel geometry
- Support for **holonomic motion**

---

# Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch
3. Submit a Pull Request

Please ensure:

- Code follows ROS 2 conventions
- Documentation is updated
- Tests are included where applicable

---

# License

MIT License

---

# Author

Chumilo
