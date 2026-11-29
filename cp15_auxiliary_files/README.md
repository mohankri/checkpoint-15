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

# Controller activation

The following instructions will check the state/status of controller

- ros2 control list_hardware_interfaces
- ros2 control list_controllers
