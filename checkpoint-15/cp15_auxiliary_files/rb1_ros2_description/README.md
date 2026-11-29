# The rb1_ros2_description package

This package contains ROS2 robot model description for Robotnik's RB-1 mobile base and integrate various controller to ROS2 Control.
This package works with Gazebo Sim. 

# Installation instructions

Follow the following instruction to install and build rb1_ros2_description package

- cd ~/ros2_ws/src
- git clone https://github.com/mohankri/checkpoint-15.git
- cd ~/ros2_ws && colcon build && source install/setup.bash

# Getting Started

The following instruction will start the simulation and all relevant integrated controller.

- ros2 launch rb1_ros2_description rb1_ros2_xacro.launch.py

## Disclaimer:  
This package only modifies/adapts files from these repositories/packages:  
- [RobotnikAutomation/rb1_base_sim](https://github.com/RobotnikAutomation/rb1_base_sim) licensed under the BSD 2-Clause "Simplified" License
- [RobotnikAutomation/rb1_base_common/rb1_base_description](https://github.com/RobotnikAutomation/rb1_base_common/tree/melodic-devel/rb1_base_description), licensed under the BSD License
- [RobotnikAutomation/robotnik_sensors],(https://github.com/RobotnikAutomation/robotnik_sensors) licensed under the BSD License
