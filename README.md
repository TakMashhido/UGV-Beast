
# UGV Beast Workspace Setup Guide (ROS 2 Humble)

This guide covers the installation and setup for the UGV Beast/Rover robot. It is divided into two parts:
1.  **PC Setup:** For simulation (Gazebo), visualization (Rviz), and coding.
2.  **Robot Setup:** For the actual UGV hardware (Raspberry Pi/Jetson).

**Prerequisites:**
* **OS:** Ubuntu 22.04 (Jammy Jellyfish)
* **ROS Version:** ROS 2 Humble
* **Hardware:** UGV Beast

---

## Part 1: PC Setup (Simulation & Control)

Perform these steps on your computer (Host machine or Virtual Machine).

### Step 1: Install System Dependencies
Install ROS 2 Humble desktop tools and required libraries.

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

### Step 2: Clone the Workspace

Download the source code to your workspace directory.

```bash
# Create directory (optional, if starting fresh)
mkdir -p ~/ugv_ws
cd ~/ugv_ws

# Clone the repository (Branch: ros2-humble-develop)
git clone [https://github.com/TakMashhido/UGV-Beast.git](https://github.com/TakMashhido/UGV-Beast.git) .

```

### Step 3: Install Python Libraries

Install the necessary Python requirements for the web app and AI features.

```bash
cd ~/ugv_ws
python3 -m pip install -r requirements.txt

```

### Step 4: Build the Workspace

We use `colcon` to build the ROS packages. Run the provided build script to compile everything in the correct order.

```bash
cd ~/ugv_ws
. build_first.sh

```

> **Note:** This script builds base drivers first, then the UGV applications, and automatically adds the setup commands to your `~/.bashrc` file.

### Step 5: Build Apriltag (Visual Tags)

Compile the visual tag detection library separately.

```bash
. build_apriltag.sh

```

---

## Part 2: Robot Setup (UGV Hardware)

Perform these steps directly on the robot (via SSH or terminal).

### Step 1: Clone the Code

If the robot does not have the workspace yet, clone it exactly as you did on the PC.

```bash
mkdir -p /home/ws/ugv_ws
cd /home/ws/ugv_ws
git clone [https://github.com/TakMashhido/UGV-Beast.git](https://github.com/TakMashhido/UGV-Beast.git) .

```

### Step 2: Install Robot Dependencies

The robot needs the navigation and hardware communication libraries.

```bash
sudo apt update
sudo apt install -y \
    ros-humble-nav2-* \
    ros-humble-rosbridge-suite \
    ros-humble-libg2o \
    python3-pip
    
python3 -m pip install -r requirements.txt

```

### Step 3: Build for the Robot

On the robot (especially Raspberry Pi or Jetson), we build packages carefully to avoid overheating or running out of RAM.

**Option A: First Time Build**
Use this for the initial setup. It installs dependencies and configures your environment.

```bash
cd /home/ws/ugv_ws
. build_first.sh

```

**Option B: Daily Re-build**
Use this if you have modified code and need to re-compile quickly.

```bash
cd /home/ws/ugv_ws
. build_common.sh

```

**Option C: Build Apriltag**
Required for camera-based tracking.

```bash
. build_apriltag.sh

```

---

## Part 3: Quick Start Commands

### 1. Start the Robot (On Robot)

Launch the drivers for motors, LiDAR, and sensors.

```bash
# Set your model (ugv_rover, ugv_beast, or rasp_rover)
export UGV_MODEL=ugv_beast 

# Launch drivers
ros2 launch ugv_bringup bringup_lidar.launch.py use_rviz:=false

```

### 2. View in Simulation (On PC)

To see the robot model and sensor data on your PC.

```bash
export UGV_MODEL=ugv_beast
ros2 launch ugv_description display.launch.py use_rviz:=true

```

### 3. Control the Robot

* **Keyboard:** `ros2 run ugv_tools keyboard_ctrl`
* **Web App:** Open `http://<ROBOT_IP>:5000` in your browser.
