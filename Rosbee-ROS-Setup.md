Document version 0.1

## Prerequisites
* [Installation of Ubuntu 14.04 or above](http://www.ubuntu.com/download/desktop/)
* [Installation of ROS Indigo](http://wiki.ros.org/indigo/Installation/Ubuntu)
* [Setup a ROS Workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)
* Internet connection




## Optional settings
### Automatically sourcing your workspace
If you are only using one ROS workspace it might be useful to add the 'source .../../setup.bash' to your ~/.bashrc file. This way you no longer have manually enter the command when opening a new terminal. This can be done in the following way (replace {YOUR_WORKSPACE_LOCATION} with a valid address eg ~/catkin_ws):
```console
   $ echo 'source {YOUR_WORKSPACE_LOCATION}/devel/setup.bash' >> ~/.bashrc
```
To revert this addition to your bashrc file:

1  Open the file in a text editor:
```console
   $ gedit ~/.bashrc
```
2  Comment the added line by adding a '#' to the start of the line eg:
```console
   # source {YOUR_WORKSPACE_LOCATION}/devel/setup.bash
```
3  Save the file.
