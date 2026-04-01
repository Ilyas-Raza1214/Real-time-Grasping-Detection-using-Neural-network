#  Objects Arrangement Robot

__Objects Arrangement Robot Demo Video - [[YouTube]](https://youtu.be/xkUNAQp0_Gk)__
## Environment
# Real-Time Grasp Detection and Robotic Sorting using ROS, YOLO, and MoveIt

A robotics and computer vision project for **real-time object detection, grasp planning, and sorting** in simulation using **ROS**, **Gazebo**, **MoveIt**, and a **YOLO-based detection pipeline**.

## Overview

This repository combines perception and robotic manipulation in a simulated workcell environment.

The system follows a practical pipeline:

1. A simulated environment is launched in **Gazebo**
2. A **YOLO-based detector** identifies target objects
3. Detection results are sent through **ROS**
4. **MoveIt** is used for motion planning
5. A robot control script performs grasping and sorting actions

This project is useful for demonstrating how computer vision can be integrated with robotic manipulation for automated sorting and grasping tasks.

## Demo

Add your demo video link here:

- **YouTube Demo:** [[YouTube]](https://youtu.be/xkUNAQp0_Gk)__

You can also add screenshots or GIFs below.

## Preview

<p align="center">
  <img src="/assets/gazebo_scene.png" alt="Gazebo Environment" width="30%">
  <img src="/assets/detection_view.png" alt="YOLO Detection" width="30%">
  <img src="/assets/grasp_execution.png" alt="Robot Grasp Execution" width="30%">
</p>

> Replace these images with your own screenshots.  
> Create an `assets/` folder in the repo root and place your images there.

## Key Features

- Real-time object detection using a YOLO-based ROS package
- Robotic grasping and sorting workflow
- Motion planning with MoveIt
- Gazebo-based simulation environment
- Integrated ROS nodes for perception and manipulation
- End-to-end robotic sorting pipeline

## Repository Structure

- `cai_env/` — environment-related resources
- `gazebo_ros_link_attacher/` — Gazebo link attachment support for grasping interactions
- `gripper_ur5/` — robot control, environment launch, and task execution
- `gripper_ur5_moveit_config/` — MoveIt configuration and planning setup
- `workcell/` — workcell assets, textures, and simulation resources
- `yolov3_pytorch_ros/` — YOLO-based object detection package for ROS
- `README.md` — project documentation

## Main Components

### 1. Perception
The object detection pipeline is located in:

- `yolov3_pytorch_ros/src/`

This package is responsible for detecting target objects and publishing detection results through ROS topics.

### 2. Manipulation Logic
The main robot task execution script is:

- `gripper_ur5/src/robot_sorting_yolo.py`

This script receives detection information and performs the robot motion and sorting sequence.

### 3. Motion Planning
MoveIt configuration is provided in:

- `gripper_ur5_moveit_config/`

This package handles planning and execution for robot movement.

### 4. Simulation
The Gazebo simulation environment and related scene setup are launched from:

- `gripper_ur5/launch/`
- `workcell/`

## System Pipeline

The overall workflow is:

1. Launch the Gazebo simulation environment
2. Start MoveIt planning
3. Run the object detector
4. Start the robot sorting script
5. Detect, grasp, and place objects in the correct location

## Environment

This project is designed for:

- **Ubuntu 18.04**
- **ROS Melodic**
- **Python 2.7**

> Because this is a ROS Melodic + Python 2.7 project, it is best run in a matching Ubuntu 18.04 environment.

## Installation

### 1. Install ROS Melodic

Follow the official ROS Melodic installation instructions:

- http://wiki.ros.org/melodic/Installation/Ubuntu

You can install either the full desktop version or the base version, depending on your setup.

### 2. Create a catkin workspace

```bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws
catkin_make
```

### 3. Clone this repository

```bash
cd ~/catkin_ws/src
git clone https://github.com/Ilyas-Raza1214/Real-time-Grasping-Detection-using-Neural-network.git
```

### 4. Install Python dependencies

If your repository contains a `requirements.txt`, run:

```bash
cd ~/catkin_ws/src/Real-time-Grasping-Detection-using-Neural-network
pip install -r requirements.txt
```

If there is no `requirements.txt`, install the required Python packages manually based on the scripts you use.

### 5. Install ROS dependencies

```bash
cd ~/catkin_ws
rosdep install --from-paths src -i --rosdistro melodic -y
sudo apt-get install ros-melodic-rosbash ros-melodic-ros-comm
```

### 6. Build the workspace

```bash
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

## Quick Start

Run the following commands in separate terminals.

### 1. Launch the Gazebo environment

```bash
roslaunch gripper_ur5 gazebo_env_setting.launch
```

### 2. Start MoveIt planning

```bash
roslaunch gripper_ur5_moveit_config moveit_planning_execution.launch
```

### 3. Start the YOLO detector

```bash
roslaunch yolov3_pytorch_ros detector.launch
```

### 4. Run the robot sorting node

```bash
rosrun gripper_ur5 robot_sorting_yolo.py
```

## Detailed Run Sequence

For better clarity, here is the intended startup sequence:

### Terminal 1 — Simulation
```bash
cd ~/catkin_ws
source devel/setup.bash
roslaunch gripper_ur5 gazebo_env_setting.launch
```

### Terminal 2 — MoveIt
```bash
cd ~/catkin_ws
source devel/setup.bash
roslaunch gripper_ur5_moveit_config moveit_planning_execution.launch
```

### Terminal 3 — Detection
```bash
cd ~/catkin_ws
source devel/setup.bash
roslaunch yolov3_pytorch_ros detector.launch
```

### Terminal 4 — Sorting Execution
```bash
cd ~/catkin_ws
source devel/setup.bash
rosrun gripper_ur5 robot_sorting_yolo.py
```

## What This Project Demonstrates

This repository demonstrates:

- integration of computer vision with robotics
- real-time object detection in a ROS workflow
- motion planning for manipulation tasks
- simulated grasping and object sorting
- practical use of Gazebo + MoveIt + YOLO in one robotic pipeline

## Applications

Projects like this can be extended toward:

- automated part sorting
- pick-and-place systems
- warehouse robotics
- industrial inspection and handling
- robotic assembly assistance
- simulation-based robotics research

## Suggested Improvements

Future improvements for this repository could include:

- migration to **Python 3**
- migration to **ROS Noetic** or **ROS 2**
- adding a proper `requirements.txt`
- adding trained model details and detector configuration notes
- adding screenshots, GIFs, and a workflow diagram
- adding evaluation metrics for detection accuracy
- improving launch documentation for easier reproducibility
- adding a simulation architecture diagram
- documenting ROS topics and message flow

## Recommended Visual Improvements

To make the repository more attractive for visitors, add:

- a short demo GIF near the top
- one screenshot of the Gazebo scene
- one screenshot of the detection results
- one screenshot of the robot grasping or sorting output
- a simple block diagram showing:
  `Camera -> YOLO Detector -> ROS Topics -> MoveIt -> Robot Action`

## Troubleshooting

### ROS packages not found
Make sure you sourced your workspace:

```bash
source ~/catkin_ws/devel/setup.bash
```

### Build errors
Try rebuilding after dependency installation:

```bash
cd ~/catkin_ws
catkin_make
```

### Python dependency issues
If a Python package is missing, install it manually with `pip`:

```bash
pip install PACKAGE_NAME
```

### Gazebo / MoveIt launch issues
Make sure:
- the workspace builds successfully
- all required ROS packages are installed
- the correct ROS distribution is used
- the terminal has sourced the workspace

## Notes

- This project appears to be intended for a ROS Melodic simulation workflow.
- Some naming in the original repository and README may refer to “arrangement” or “sorting,” but the core functionality is best presented as **real-time grasp detection and robotic sorting**.
- You can make the project much stronger by adding your own explanation, screenshots, and demo results.

## Acknowledgment

If parts of this project are based on or adapted from prior public work, it is good practice to keep attribution and clearly describe what you modified, improved, or integrated.

## Reference

Original reference currently mentioned in the repository:

- https://github.com/Kminseo/Parts-Arrangement-Robot.git

## Author

**Muhammad Ilyas Raza**  
Machine Learning Engineer | Computer Vision | Robotics | Applied AI

- GitHub: https://github.com/Ilyas-Raza1214
- LinkedIn: `ADD_YOUR_LINKEDIN_LINK`
- Email: `ADD_YOUR_EMAIL_IF_YOU_WANT`

## License

Add your license information here.

If you already have a license file in the repository, you can write:

```text
This project is distributed under the license included in this repository.
```
