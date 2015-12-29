1 First prepare the network for Robot PC and control pc acoording: http://wiki.ros.org/turtlebot/Tutorials/indigo/Network%20Configuration

2 Prepare the right export variables: http://wiki.ros.org/turtlebot/Tutorials/indigo/Create%20Base

3 Rosbee can be used in three modes: joystick, joystick map building and auto navigating and map building

To run a launch file:
```console
   $ roslaunch {PACKAGE_NAME} {LAUNCHFILE_NAME}.launch
   #Example:
   $ roslaunch rosbee_bringup minimal.launch
```
## Multi Machine Setups
In multi machine setups launch the files listed for Rosbee **first**.
### Basic remote control
| **Package name**    | **Rosbee**    | **Workstation** |
|:-------------------:|:-------------:|:---------------:|
| rosbee_bringup      | minimal       | joystick        |
### Manual mapping using [gmapping](http://wiki.ros.org/gmapping)
| **Package name**    | **Rosbee**         | **Workstation** |
|:-------------------:|:------------------:|:---------------:|
| rosbee_bringup      | rosbee_with_kinect | joystick        |
| rosbee_navigation   | gmapping           | rviz_nav_desktop                |
##### Save map with: rosrun map_server map_saver -f ~/ros_maps/mymap
##### Make sure you previously created a directory: ~/ros_maps
##### Now you may start the mapserver with the new file.
### Autonomous Navigation using [gmapping](http://wiki.ros.org/gmapping) and [move_base](http://wiki.ros.org/move_base)
| **Package name**    | **Rosbee**                      | **Workstation** |
|:-------------------:|:-------------------------------:|:---------------:|
| rosbee_bringup      | rosbee_with_kinect              |                 |
| rosbee_navigation   | move_base_gmapping_demo.launch  |rviz_nav_desktop |
|                     | map_file:=~/ros_maps/my_map.yaml|                 |
##### Launch the map server with: move_base_gmapping_demo.launch map_file:=~/ros_maps/my_map.yaml