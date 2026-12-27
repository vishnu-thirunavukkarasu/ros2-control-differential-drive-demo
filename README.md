# ROS 2 Control – Differential-Drive Mobile Robot

A ROS 2 Jazzy learning project that integrates a differential-drive mobile base with **`ros2_control`**. The project brings together a Xacro/URDF robot description, a mock hardware interface, controller configuration, keyboard teleoperation, joint-state feedback, odometry, and TF visualization.

> **Scope:** This repository currently uses `mock_components/GenericSystem`. It demonstrates the ROS 2 control software pipeline with mock hardware; it is not a test of a physical robot or a Gazebo physics simulation.

## Demo and reference video

### Project demonstration

The screen recording of this project will be added here once it has been uploaded. For now, see the `rqt_graph` screenshot below for the running ROS graph.

<!-- Replace this note with a link to your own project recording, for example:
[![Watch the project demo](YOUR_THUMBNAIL_URL)](YOUR_VIDEO_URL)
-->

### Learning reference

This implementation was developed as a hands-on learning exercise alongside the following tutorial. **This is the reference tutorial, not a recording of this repository's run.**

[![Robotics Back-End – ros2_control with ROS 2 (1h20 Crash Course)](https://img.youtube.com/vi/B9SbYjQSBY8/hqdefault.jpg)](https://www.youtube.com/watch?v=B9SbYjQSBY8)

Useful sections of the tutorial:

- [17:42 – ros2_control tags in the URDF](https://www.youtube.com/watch?v=B9SbYjQSBY8&t=1062s)
- [25:46 – Joint State Broadcaster](https://www.youtube.com/watch?v=B9SbYjQSBY8&t=1546s)
- [37:53 – Differential Drive Controller](https://www.youtube.com/watch?v=B9SbYjQSBY8&t=2273s)
- [55:02 – Starting the control setup from the terminal](https://www.youtube.com/watch?v=B9SbYjQSBY8&t=3302s)
- [1:07:38 – Creating a launch file](https://www.youtube.com/watch?v=B9SbYjQSBY8&t=4058s)

## ROS graph (`rqt_graph`)

The screenshot below was captured from the running ROS 2 system in this project.

![rqt_graph showing keyboard teleoperation, differential-drive control, joint states, robot state publisher, TF, and controller manager](docs/rqt_graph.png)

### Reading the graph

- **Velocity-command path:** `/teleop_twist_keyboard` publishes to `/diff_drive_controller/cmd_vel`, which is consumed by `/diff_drive_controller`.
- **Joint-state path:** `/joint_state_broadcaster` publishes `/joint_states`; `/robot_state_publisher` uses joint states and the robot description to publish the robot's transforms.
- **Odometry:** `/diff_drive_controller` publishes `/diff_drive_controller/odom`.
- **Transforms:** `/tf` and `/tf_static` provide coordinate-frame information used by RViz and TF listeners.
- **Robot description:** `/robot_description` carries the robot model description used by the control setup.
- **Controller management:** `/controller_manager` manages the configured hardware component and controllers. `rqt_graph` is primarily a topic-connection view, so not every service or lifecycle relationship appears as an edge.

## What this project demonstrates

- Defining a mobile robot with Xacro/URDF.
- Declaring a `ros2_control` system and its wheel command/state interfaces.
- Loading a mock hardware component through `mock_components/GenericSystem`.
- Configuring and activating `joint_state_broadcaster` and `diff_drive_controller`.
- Sending velocity commands using keyboard teleoperation.
- Publishing joint states, odometry, and TF for visualization and downstream robotics applications.

## Workspace structure

```text
ros2_ws/
├── simple_rrbot.urdf
└── src/
    ├── my_robot_bringup/
    │   ├── config/
    │   │   └── my_robot_controllers.yaml
    │   └── launch/
    │       └── my_robot.launch.xml
    ├── my_robot_description/
    │   ├── launch/
    │   ├── rviz/
    │   │   └── urdf_config.rviz
    │   └── urdf/
    │       ├── common_properties.xacro
    │       ├── mobile_base.ros2_control.xacro
    │       ├── mobile_base.xacro
    │       └── my_robot.urdf.xacro
    └── rrbot_description/
        ├── launch/
        ├── rviz/
        └── urdf/
```

`my_robot_description` contains the mobile-base model and its `ros2_control` hardware/interface declaration. `my_robot_bringup` contains the controller parameters and the launch file that starts the robot description, controller manager, controller spawners, and RViz. `rrbot_description` is also included as a separate robot-description example.

## Controller configuration

The differential-drive controller configuration used in the tested run:

| Parameter | Value |
|---|---:|
| Controller-manager update rate | 50 Hz |
| Left wheel joint | `base_left_wheel_joint` |
| Right wheel joint | `base_right_wheel_joint` |
| Wheel separation | 0.45 m |
| Wheel radius | 0.10 m |
| Odometry frame | `odom` |
| Base frame | `base_footprint` |
| Publish odometry TF | Enabled |
| Diff-drive publish rate | 50 Hz |
| Linear X limits | -1.0 to 1.0 m/s |
| Angular Z limits | -1.0 to 1.0 rad/s |

These dimensions and joint names are specific to this robot description. If you reuse the controller configuration with another robot, make sure the values match its wheel geometry and URDF joint names.

## Software environment

- Ubuntu 24.04 LTS
- ROS 2 Jazzy
- WSL 2 (development and visualization environment)
- `ros2_control` and `ros2_controllers`
- Xacro, `robot_state_publisher`, RViz2, and `rqt_graph`

### WSL note

During testing in WSL 2, the controller manager reported that it could not enable FIFO real-time scheduling and occasionally reported control-loop overruns at 50 Hz. The nodes and controllers still started, and both controllers were confirmed active. WSL is not a real-time control environment; these timing results should not be treated as real-hardware performance measurements.

## Build and run

Open a terminal in Ubuntu/WSL:

```bash
source /opt/ros/jazzy/setup.bash
cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

Launch the mobile robot control setup:

```bash
ros2 launch my_robot_bringup my_robot.launch.xml
```

The launch file starts `robot_state_publisher`, `ros2_control_node`, the two controller spawners, and RViz2.

In a second terminal, start keyboard teleoperation:

```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args \
  -r cmd_vel:=/diff_drive_controller/cmd_vel
```

Use the keys shown in the teleoperation terminal to send velocity commands. Keep the terminal focused while driving.

## Verify the running system

List nodes and topics:

```bash
ros2 node list
ros2 topic list
```

Check controller state:

```bash
ros2 control list_controllers
```

The tested run reported:

```text
joint_state_broadcaster  joint_state_broadcaster/JointStateBroadcaster  active
diff_drive_controller    diff_drive_controller/DiffDriveController     active
```

Topics observed in the running system included:

```text
/diff_drive_controller/cmd_vel
/diff_drive_controller/odom
/joint_states
/robot_description
/tf
/tf_static
```

## Next improvements

- Add a dedicated Gazebo Sim hardware/simulation integration and validate the robot in a physics simulation.
- Add LiDAR and sensor integration.
- Configure SLAM Toolbox and Nav2 for mapping and autonomous navigation.
- Test the control stack on a physical mobile base with a real hardware interface.

## Acknowledgement

Learning reference: [Robotics Back-End – ros2_control with ROS 2 (1h20 Crash Course)](https://www.youtube.com/watch?v=B9SbYjQSBY8). This repository is an independent learning project and is not affiliated with the tutorial creator or the ROS 2 project.
