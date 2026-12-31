# hex_ros_urdf_maver_x4

A dual ROS1/ROS2 URDF package with the Maver X4 four-wheeled mobile robot model.

## Structure

```
hex_ros_urdf_maver_x4/
├── CMakeLists.txt            # Auto-detect ROS version, install assets
├── package.xml               # Dual ROS1/ROS2 dependencies
├── config/
│   ├── ros1/
│   │   ├── display.rviz      # RViz1 configuration for display.launch
│   │   └── rviz.rviz         # RViz1 configuration for rviz.launch
│   └── ros2/
│       ├── display.rviz      # RViz2 configuration for display.launch.py
│       └── rviz.rviz         # RViz2 configuration for rviz.launch.py
├── launch/
│   ├── ros1/
│   │   ├── display.launch    # Visualize robot in RViz
│   │   └── rviz.launch       # Model display for chassis nodes (rviz:=true)
│   └── ros2/
│       ├── display.launch.py # Visualize robot in RViz2
│       └── rviz.launch.py    # Model display for chassis nodes (rviz:=true)
├── meshes/                   # Mesh assets (STL)
├── urdf/
│   └── model.urdf            # Maver X4 URDF description
└── README.md
```

## Usage

### ROS1

```bash
# Display in RViz
roslaunch hex_ros_urdf_maver_x4 display.launch
```

### ROS2

```bash
# Display in RViz2
ros2 launch hex_ros_urdf_maver_x4 display.launch.py
```

## Robot Model

The package models a four-wheeled mobile robot with 9 links:

| Link | Type | Description |
|------|------|-------------|
| base_link | fixed | Main chassis |
| link_yaw1 ~ link_yaw4 | actuated / fixed | Steering yaw assemblies |
| link_wheel1 ~ link_wheel4 | actuated | Drive wheels |

Joints consist of 4 yaw joints (Z-axis rotation for steering) and 4 wheel joints (Y-axis rotation for driving), providing independently steerable wheels.
