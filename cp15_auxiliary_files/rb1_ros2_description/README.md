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
  ```
  
  command interfaces
        rb1_base_controller/angular/velocity [available] [unclaimed]
        rb1_base_controller/linear/velocity [available] [unclaimed]
        robot_elevator_platform_joint/effort [available] [claimed]
        robot_left_wheel_joint/velocity [available] [claimed]
        robot_right_wheel_joint/velocity [available] [claimed]
  state interfaces
        robot_elevator_platform_joint/position
        robot_elevator_platform_joint/velocity
        robot_left_wheel_joint/position
        robot_left_wheel_joint/velocity
        robot_right_wheel_joint/position
        robot_right_wheel_joint/velocity
  
  ```
- ros2 control list_controllers
  ```
  
  joint_state_broadcaster joint_state_broadcaster/JointStateBroadcaster          active
  rb1_base_controller     diff_drive_controller/DiffDriveController              active
  elevator_controller     joint_trajectory_controller/JointTrajectoryController  active
  
  ```

# Moving Robots around

The following commands can be used to move the robots around in loop. It will apply velocity in z axis
```
ros2 topic pub --rate 10 /rb1_base_controller/cmd_vel geometry_msgs/msg/TwistStamped "header:
  stamp:
    sec: 0
    nanosec: 0
  frame_id: ''
twist:
  linear:
    x: 0.0
    y: 0.0
    z: 0.0
  angular:
    x: 0.0
    y: 0.0
    z: 0.2
"
```

The following output will be observed after the execution of the above commend
```
publishing #438: geometry_msgs.msg.TwistStamped(header=std_msgs.msg.Header(stamp=builtin_interfaces.msg.Time(sec=0, nanosec=0), frame_id=''), twist=geometry_msgs.msg.Twist(linear=geometry_msgs.msg.Vector3(x=0.0, y=0.0, z=0.0), angular=geometry_msgs.msg.Vector3(x=0.0, y=0.0, z=0.4)))
...
...
...
```
