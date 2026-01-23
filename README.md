# 🤖 UGV-Beast

[![ROS2](https://img.shields.io/badge/ROS2-Humble-blue.svg)](https://docs.ros.org/en/humble/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-orange.svg)](https://ubuntu.com/)

**UGV-Beast** is an autonomous unmanned ground vehicle (UGV) platform built on ROS 2 Humble. It supports multiple robot configurations, advanced SLAM and navigation, web-based control, AI integration, and computer vision capabilities.

## 📋 Table of Contents

- [Features](#-features)
- [Supported Models](#-supported-models)
- [Architecture](#-architecture)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
  - [Part 1: PC Setup](#part-1-pc-setup-simulation--control)
  - [Part 2: Robot Setup](#part-2-robot-setup-ugv-hardware)
- [Quick Start](#-quick-start)
- [Usage Guide](#-usage-guide)
- [Troubleshooting](#-troubleshooting)
- [Project Structure](#-project-structure)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

- **🗺️ SLAM (Simultaneous Localization and Mapping)**
  - Gmapping (2D laser-based)
  - Cartographer (2D/3D)
  - RTAB-Map (Visual SLAM)
  
- **🧭 Autonomous Navigation**
  - Nav2 stack integration
  - TEB local planner
  - Dynamic obstacle avoidance
  - Multi-goal waypoint navigation

- **🌐 Web-Based Control Interface**
  - Flask-based web dashboard
  - Real-time telemetry visualization
  - Remote robot control via browser
  - Accessible at `http://<ROBOT_IP>:5000`

- **🤖 AI Integration**
  - AI chat assistant for robot commands
  - Natural language control interface
  - Voice interaction support

- **👁️ Computer Vision**
  - AprilTag detection and tracking
  - MediaPipe integration
  - USB camera support
  - Intel RealSense depth camera support

- **🎮 Simulation**
  - Full Gazebo integration
  - Multiple world environments
  - Sensor simulation (LiDAR, IMU, camera)

- **🔧 Hardware Support**
  - LDLiDAR integration
  - IMU (Inertial Measurement Unit)
  - Serial communication for motor controllers
  - Multiple robot form factors

---

## 🚙 Supported Models

The workspace supports three UGV configurations:

| Model | Description | Typical Use Case |
|-------|-------------|------------------|
| `ugv_beast` | Full-featured UGV with complete sensor suite | Advanced navigation, research |
| `ugv_rover` | Standard rover configuration | General purpose exploration |
| `rasp_rover` | Raspberry Pi-based lightweight rover | Educational, resource-constrained |

Set your model using: `export UGV_MODEL=ugv_beast`

---

## 🏗️ Architecture

The workspace is organized into two main categories:

### `src/ugv_main/` - Core UGV Packages

| Package | Description |
|---------|-------------|
| `ugv_bringup` | Launch files for robot startup, sensors, and hardware drivers |
| `ugv_description` | URDF models, meshes, and robot descriptions |
| `ugv_gazebo` | Gazebo simulation worlds and configurations |
| `ugv_nav` | Navigation stack configuration and launch files |
| `ugv_slam` | SLAM algorithms and mapping configurations |
| `ugv_tools` | Utility tools (keyboard control, diagnostics) |
| `ugv_vision` | Computer vision nodes (AprilTag, camera processing) |
| `ugv_web_app` | Flask web interface for remote control |
| `ugv_chat_ai` | AI chat integration for natural language control |
| `ugv_base_node` | Low-level hardware interface and motor control |
| `ugv_interface` | Custom ROS2 message and service definitions |

### `src/ugv_else/` - Third-Party & Supporting Packages

- **apriltag_ros**: Visual fiducial marker detection
- **cartographer**: Google's SLAM solution
- **costmap_converter**: Dynamic obstacle representation
- **emcl2_ros2**: Extended Monte Carlo Localization
- **explore_lite**: Autonomous exploration
- **gmapping**: OpenSLAM Gmapping implementation
- **ldlidar**: LDLiDAR driver
- **rf2o_laser_odometry**: Range flow odometry
- **robot_pose_publisher**: Pose estimation utilities
- **teb_local_planner**: Trajectory planning
- **vizanti**: Web-based ROS visualization

---

## 📦 Prerequisites

- **Operating System**: Ubuntu 22.04 (Jammy Jellyfish)
- **ROS Version**: ROS 2 Humble Hawksbill
- **Python**: 3.10+
- **Hardware** (for physical robot):
  - Raspberry Pi 4 / Jetson Nano / equivalent SBC
  - LiDAR sensor (LD19 or compatible)
  - IMU (optional but recommended)
  - Motor controller with serial interface
  - USB camera (optional)

---

## 🚀 Installation

### Part 1: PC Setup (Simulation & Control)

Perform these steps on your development computer for simulation, visualization, and coding.

#### Step 1: Install System Dependencies

```bash
sudo apt-get update 
sudo apt-get upgrade -y

# Install Python tools
sudo apt install -y python3-pip alsa-utils python3-colcon-argcomplete

# Install ROS 2 Packages
sudo apt install -y \
    ros-humble-desktop-* \
    ros-humble-cartographer-* \
    ros-humble-nav2-* \
    ros-humble-joint-state-publisher-* \
    ros-humble-rosbridge-* \
    ros-humble-rqt-* \
    ros-humble-rtabmap-* \
    ros-humble-usb-cam \
    ros-humble-depthai-*

# Install Simulation Tools (Gazebo)
sudo apt install -y gazebo ros-humble-gazebo-*
```

#### Step 2: Clone the Workspace

Download the repository to your desired workspace location.

```bash
# Create workspace directory (adjust path as needed)
mkdir -p ~/ugv_ws
cd ~/ugv_ws

# Clone the repository
git clone https://github.com/TakMashhido/UGV-Beast.git .
```

> **Note**: You can use any directory name instead of `~/ugv_ws`. Just remember to adjust paths in subsequent steps.

#### Step 3: Install Python Dependencies

```bash
cd ~/ugv_ws
python3 -m pip install -r requirements.txt
```

**Python packages installed:**
- `pyserial` - Serial communication
- `flask` - Web interface
- `mediapipe` - Computer vision
- `requests` - HTTP client

#### Step 4: Build the Workspace

**⚠️ IMPORTANT**: Before building, edit the build scripts to use your workspace path:

```bash
# Open build_first.sh and replace /home/ws/ugv_ws with your workspace path
sed -i "s|/home/ws/ugv_ws|$HOME/ugv_ws|g" build_first.sh
sed -i "s|/home/ws/ugv_ws|$HOME/ugv_ws|g" build_common.sh
sed -i "s|/home/ws/ugv_ws|$HOME/ugv_ws|g" build_apriltag.sh
```

Now build the workspace:

```bash
cd ~/ugv_ws
source /opt/ros/humble/setup.bash
./build_first.sh
```

This script will:
1. Build third-party dependencies first
2. Build UGV-specific packages with symlink-install
3. Add ROS2 sourcing commands to your `~/.bashrc`

#### Step 5: Build AprilTag Library

Compile the visual tag detection library:

```bash
cd ~/ugv_ws
./build_apriltag.sh
```

#### Step 6: Source Your Workspace

```bash
source ~/.bashrc
# Or manually:
source ~/ugv_ws/install/setup.bash
```

---

### Part 2: Robot Setup (UGV Hardware)

Perform these steps on the robot's onboard computer (Raspberry Pi, Jetson, etc.) via SSH or direct terminal access.

#### Step 1: Clone the Repository

```bash
# Adjust the path based on your robot's filesystem
mkdir -p ~/ugv_robot_ws
cd ~/ugv_robot_ws
git clone https://github.com/TakMashhido/UGV-Beast.git .
```

#### Step 2: Install Robot Dependencies

The robot needs navigation libraries and hardware communication tools.

```bash
sudo apt update
sudo apt install -y \
    ros-humble-nav2-* \
    ros-humble-rosbridge-suite \
    ros-humble-libg2o \
    python3-pip
    
python3 -m pip install -r requirements.txt
```

#### Step 3: Configure Device Permissions

Grant access to serial devices (motor controllers, sensors):

```bash
# Add your user to dialout group
sudo usermod -aG dialout $USER

# For LiDAR USB device
sudo chmod 666 /dev/ttyUSB*
```

Log out and back in for group changes to take effect.

#### Step 4: Build on Robot

**⚠️ Update paths in build scripts first!**

```bash
# Update paths to match robot workspace
sed -i "s|/home/ws/ugv_ws|$HOME/ugv_robot_ws|g" build_first.sh
sed -i "s|/home/ws/ugv_ws|$HOME/ugv_robot_ws|g" build_common.sh
sed -i "s|/home/ws/ugv_ws|$HOME/ugv_robot_ws|g" build_apriltag.sh
```

**Option A: First-Time Build**

```bash
cd ~/ugv_robot_ws
source /opt/ros/humble/setup.bash
./build_first.sh
```

**Option B: Incremental Rebuild** (after code changes)

```bash
cd ~/ugv_robot_ws
./build_common.sh
```

**Option C: Build AprilTag**

```bash
cd ~/ugv_robot_ws
./build_apriltag.sh
```

---

## 🎯 Quick Start

### 1. Launch Robot Hardware (On Robot)

Start all hardware drivers and sensors:

```bash
# Set your robot model
export UGV_MODEL=ugv_beast

# Launch complete bringup (LiDAR, motors, IMU)
ros2 launch ugv_bringup bringup_lidar.launch.py use_rviz:=false
```

**Alternative launch files:**
- `bringup_imu_ekf.launch.py` - With EKF sensor fusion
- `bringup_imu_origin.launch.py` - IMU without filtering

### 2. Visualize on PC (Remote Visualization)

On your PC, visualize the robot's sensor data and model:

```bash
export UGV_MODEL=ugv_beast
ros2 launch ugv_description display.launch.py use_rviz:=true
```

### 3. Run Gazebo Simulation (PC Only)

Test in simulation before deploying to hardware:

```bash
export UGV_MODEL=ugv_beast
ros2 launch ugv_gazebo gazebo.launch.py
```

### 4. Control the Robot

**Keyboard Control:**
```bash
ros2 run ugv_tools keyboard_ctrl
```

**Web Interface:**
1. Ensure web app is running on robot
2. Open browser: `http://<ROBOT_IP>:5000`
3. Use dashboard for teleoperation

---

## 📖 Usage Guide

### SLAM (Mapping)

**Gmapping (2D Laser SLAM):**
```bash
ros2 launch ugv_slam gmapping.launch.py
```

**Cartographer:**
```bash
ros2 launch ugv_slam cartographer.launch.py
```

**Save the map:**
```bash
# For Gmapping
./save_2d_gmapping_map.sh

# For Cartographer
./save_2d_cartographer_map.sh

# Gazebo versions also available
./save_2d_gmapping_map_gazebo.sh
./save_2d_cartographer_map_gazebo.sh
```

Maps are saved to the workspace root with timestamp.

### Autonomous Navigation

```bash
# Launch Nav2 with previously saved map
ros2 launch ugv_nav navigation.launch.py map:=/path/to/your/map.yaml
```

Send navigation goals via:
- **RViz**: Use "2D Nav Goal" tool
- **Web Interface**: Click on map visualization
- **Command Line**: Publish to `/goal_pose` topic

### Web Application

Start the web server (usually auto-launched with bringup):

```bash
ros2 run ugv_web_app web_server
```

Access at `http://<ROBOT_IP>:5000`

**Features:**
- Live camera feed
- Robot telemetry (battery, speed, sensor status)
- Manual control (virtual joystick)
- Autonomous mode toggle
- Map visualization

### AI Chat Control

```bash
ros2 run ugv_chat_ai chat_node
```

Send natural language commands to control the robot via voice or text interface.

### Computer Vision

**AprilTag Detection:**
```bash
ros2 launch ugv_vision apriltag.launch.py
```

**Camera Preview:**
```bash
ros2 run ugv_vision camera_node
```

---

## 🔧 Troubleshooting

### Build Issues

**Problem**: `colcon build` fails with dependency errors

**Solution**:
```bash
# Update rosdep database
rosdep update

# Install missing dependencies
rosdep install --from-paths src --ignore-src -r -y

# Clean and rebuild
rm -rf build/ install/ log/
./build_first.sh
```

---

**Problem**: Path errors in build scripts

**Solution**: Ensure you've updated hardcoded paths in all `.sh` files:
```bash
# Check current paths
grep -r "/home/ws/ugv_ws" *.sh

# Replace with your path
find . -name "*.sh" -exec sed -i "s|/home/ws/ugv_ws|YOUR_PATH|g" {} +
```

---

### ROS2 Sourcing Issues

**Problem**: Commands not found (`ros2: command not found`)

**Solution**:
```bash
# Source ROS2
source /opt/ros/humble/setup.bash

# Source workspace
source ~/ugv_ws/install/setup.bash

# Make permanent by adding to ~/.bashrc
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
echo "source $HOME/ugv_ws/install/setup.bash" >> ~/.bashrc
```

---

### Hardware Connection Issues

**Problem**: Cannot access `/dev/ttyUSB0` or LiDAR

**Solution**:
```bash
# Check device permissions
ls -l /dev/ttyUSB*

# Add user to dialout group
sudo usermod -aG dialout $USER

# Set permissions (temporary)
sudo chmod 666 /dev/ttyUSB0

# Create udev rule (permanent)
echo 'KERNEL=="ttyUSB*", MODE="0666"' | sudo tee /etc/udev/rules.d/99-usb-serial.rules
sudo udevadm control --reload-rules
```

Log out and back in after group changes.

---

### Gazebo Crashes

**Problem**: Gazebo freezes or crashes on launch

**Solution**:
```bash
# Reset Gazebo configuration
rm -rf ~/.gazebo/

# Ensure graphics drivers are updated
sudo ubuntu-drivers autoinstall

# Launch with verbose output
ros2 launch ugv_gazebo gazebo.launch.py --verbose
```

---

### Web Interface Not Loading

**Problem**: Cannot access web app at port 5000

**Solution**:
```bash
# Check if Flask is running
ps aux | grep flask

# Check firewall
sudo ufw allow 5000

# Manually start web app
ros2 run ugv_web_app web_server

# Check for port conflicts
sudo netstat -tulpn | grep 5000
```

---

## 📁 Project Structure

```
UGV-Beast/
├── src/
│   ├── ugv_main/              # Core UGV packages
│   │   ├── ugv_bringup/       # Launch files
│   │   ├── ugv_description/   # Robot models (URDF/meshes)
│   │   ├── ugv_gazebo/        # Simulation
│   │   ├── ugv_nav/           # Navigation
│   │   ├── ugv_slam/          # SLAM
│   │   ├── ugv_tools/         # Utilities
│   │   ├── ugv_vision/        # Computer vision
│   │   ├── ugv_web_app/       # Web dashboard
│   │   ├── ugv_chat_ai/       # AI integration
│   │   ├── ugv_base_node/     # Hardware drivers
│   │   └── ugv_interface/     # Custom messages
│   └── ugv_else/              # Third-party packages
│       ├── apriltag_ros/
│       ├── cartographer/
│       ├── gmapping/
│       ├── ldlidar/
│       ├── nav2/
│       └── ...
├── build_first.sh             # Initial workspace build
├── build_common.sh            # Incremental rebuild
├── build_apriltag.sh          # AprilTag library build
├── requirements.txt           # Python dependencies
├── map_points.txt             # Waypoint definitions
├── save_*_map*.sh             # Map saving scripts
└── LICENSE                    # MIT License

```

---

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. **Fork** the repository
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Commit changes**: `git commit -m 'Add amazing feature'`
4. **Push to branch**: `git push origin feature/amazing-feature`
5. **Open a Pull Request**

### Code Standards
- Follow ROS2 naming conventions
- Add comments for complex logic
- Test with both simulation and hardware before submitting
- Update documentation for new features

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

**Copyright © 2026 Koustav Kumar Mondal**

---

## 🙏 Acknowledgments

- ROS2 Humble community
- Third-party package maintainers
- Contributors and testers

---

## 📞 Support

For issues, questions, or contributions:
- **GitHub Issues**: [https://github.com/TakMashhido/UGV-Beast/issues](https://github.com/TakMashhido/UGV-Beast/issues)
- **Author**: Koustav Kumar Mondal

---

**Happy Roboting! 🤖🚀**
