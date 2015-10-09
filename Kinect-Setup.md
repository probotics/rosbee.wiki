### Modifying the position of the Kinect Sensor
Currently a Kinect is part of the Rosbee model described by the [URDF](http://wiki.ros.org/urdf) files found in [rosbee_description](../tree/master/rosbee_ros/rosbee_description). When mounting a Kinect sensor to Rosbee certain parameters **should** be changed to match the new position of the Kinect sensor. The position of the Kinect sensor is defined in the file [rosbee.urdf.xacro](../blob/master/rosbee_ros/rosbee_description/robots/rosbee.urdf.xacro) by the following code:
```xml
<!--  kinect sensor -->
<xacro:sensor_kinect parent="top_plate_link">
  <origin xyz="-0.100 0.0000 0.126" rpy="0 0 0"/> 
</xacro:sensor_kinect> 
```
[REP 0103 dictates the ROS standards for axis-orientation in relation to a **body**](http://www.ros.org/reps/rep-0103.html#axis-orientation):
* x Forward
* y Left
* z Up

In this case `xyz="-0.100 0.0000 0.126"` describes the translation in X, Y and Z directions in **meters**, `rpy="0 0 0"` describes the orientation (rotation) in Roll(x), Pitch(y) and Yaw(z) in **radians**. `parent="top_plate_link"` describes the name of the **body** to which the translation and orientation relate to. _top_plate_link_ in the model is the name of the square plate on top of the Rosbee.
 
**So in short the center of the Kinect in the Rosbee model is positioned**:
* -0.100 meter back of the center of the _top plate_
* 0.000 meter to the left of the _top plate_
* 0.126 above the center of the _top plate_
* has no change in orientation meaning the Kinect filed of view is pointed forwards in relation to the robot

When mounting a Kinect sensor the parameters described above **should** be changed to match the new position of the Kinect sensor.

For a visual  overview of the Rosbee model in RViZ (with naming for it's different parts) run:
```console
   $ roslaunch rosbee_description test.launch
```