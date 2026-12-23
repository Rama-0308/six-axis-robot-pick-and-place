# Six-Axis Robot Pick and Place

Pick and place with a 6-DOF arm using ROS 2 and MoveIt 2.

![Demo](media/demo.gif)

## Packages
- six_axis_robot_description: URDF/Xacro model of the arm and gripper
- six_axis_robot_moveit_config: MoveIt 2 configuration
- six_axis_robot_bringup: launch and controller files

## Build and run
```bash
mkdir -p ~/ros2_ws && cd ~/ros2_ws
git clone https://github.com/Rama-0308/six-axis-robot-pick-and-place.git .
rosdep install --from-paths src --ignore-src -r -y
colcon build
source install/setup.bash
ros2 launch six_axis_robot_bringup six_axis_robot.launch.xml
```

## Next steps
- C++ MoveIt API commander node
- Conveyor and object picking
