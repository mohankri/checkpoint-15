# The rb1_ros2_description package

This package contains ROS2 robot model description for Robotnik's RB-1 mobile base and integrate various controller to ROS2 Control.
This package works with Gazebo Sim. 

# Installation instructions

Follow the following instruction to install and build rb1_ros2_description package

Clean up default repo, if exists.
```
cd ~/ros2_ws/src
rm -rf cp15_auxiliary_files
```

```
cd ~/ros2_ws/src
git clone https://github.com/mohankri/checkpoint-15.git
cd ~/ros2_ws && rm -rf build install log && colcon build && source install/setup.bash
```

# Getting Started

The following instruction will start the simulation and all relevant integrated controller.
```
ros2 launch rb1_ros2_description rb1_ros2_xacro.launch.py
```

# Managing and Activating Controller

The following instructions will check the state/status of controller
```
- ros2 control list_hardware_interfaces
```
<pre>
Output:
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
</pre>

```
- ros2 control list_controllers
```

<pre>
Output:
  joint_state_broadcaster joint_state_broadcaster/JointStateBroadcaster          active
  rb1_base_controller     diff_drive_controller/DiffDriveController              inactive
  elevator_controller     joint_trajectory_controller/JointTrajectoryController  inactive
</pre>

<pre>
For the robot to operate rb1_base_controller or elevator_controller needs to be in active state.
To turn the controller active, use the following command:
</pre>

```
ros2 control set_controller_state rb1_base_controller active
ros2 control set_controller_state elevator_controller active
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

The following output will be observed after the execution of the above command

<pre>
publishing #438: geometry_msgs.msg.TwistStamped(header=std_msgs.msg.Header(stamp=builtin_interfaces.msg.Time(sec=0, nanosec=0), frame_id=''), twist=geometry_msgs.msg.Twist(linear=geometry_msgs.msg.Vector3(x=0.0, y=0.0, z=0.0), angular=geometry_msgs.msg.Vector3(x=0.0, y=0.0, z=0.4)))
...
...
...
</pre>

# Moving robot up and down

The following instruction will move the robot up to 0.034 m

```
ros2 topic pub --once /elevator_controller/joint_trajectory trajectory_msgs/msg/JointTrajectory "{
  joint_names: ['robot_elevator_platform_joint'],
  points: [{ positions: [0.034] }]
}"
```
The following instruction will move the robot down to 0.0 m

```
ros2 topic pub --once /elevator_controller/joint_trajectory trajectory_msgs/msg/JointTrajectory "{
  joint_names: ['robot_elevator_platform_joint'],
  points: [{ positions: [0.0] }]
}"

```
Verify the output before and after when robot is moved up or down, expect the position of robot_elevator_platform_joint
to change appropriately
```
ros2 topic echo /joint_states --once
```

<pre>
Output:
        
header:
  stamp:
    sec: 730
    nanosec: 700000000
  frame_id: base_link
name:
- robot_elevator_platform_joint
- robot_left_wheel_joint
- robot_right_wheel_joint
position:
- -9.801424987542486e-15
- -260.93648277813435
- 260.93648277794273
</pre>
