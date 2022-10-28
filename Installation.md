# MAVS-ROS2 Installation

## System Requirements
Any computer that will work with ROS-2 will work with the MAVS-ROS2 package. However, note that the MAVS simulator is optimized to work on multi-core CPU systems. If your system has a low thread-count and clock speed, MAVS may not run in real time.


## Installation
To install the MAVS-ROS2 package, you will need to 
1. Install [MAVS](https://www.cavs.msstate.edu/capabilities/mavs_request.php) 
2. Install [ROS2](https://docs.ros.org/en/rolling/Installation.html) 
3. Have a working [ROS2 workspace](https://docs.ros.org/en/rolling/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html).

After this, assuming your ROS-2 workspace is located in *~/ros2_ws/*, the MAVS-ROS2 package can be installed with the following steps:
```bash
$cd ~/ros2_ws/src
$git clone https://github.com/CGoodin/mavs-ros2.git
$cd ../
$colcon build
```
Once the build is complete, you will need to source the ROS2 setup file.
```bash
$source ~/ros2_ws/install/setup.bash
```

Finally, you can check the build by launching the driving example.
```bash
$ros2 launch mavs-ros2 launch_vehicle.py
```

A display window will appear with a vehicle in a simple scene. It can be driven with the W-A-S-D keys.