A common computer setup to use with the Rosbee consists of multiple machines; One machine is mounted on top of the mobile Rosbee platform (for interfacing with the hardware); Another machine is used for interfacing with the user (manual control, visualizing data etc.). These machines communicate using a wireless local network. It is advised to run the [roscore](http://wiki.ros.org/roscore) and most nodes launched (by the launchfiles included in the Rosbee packages) on the Rosbee machine. This makes the platform less dependable on a network connection to function well.

The following links will be helpful in setting up a network, testing your network setup and getting started in using multiple machines with ROS:

* [ROS Wiki NetworkSetup](http://wiki.ros.org/ROS/NetworkSetup)
* [ROS Wiki MultipleMachines Tutorial](http://wiki.ros.org/ROS/Tutorials/MultipleMachines)

**Remarks:**
* The tutorial uses ssh for remote login, make sure to install openssh-server as explained [here](./Rosbee-ROS-Setup).
* When opening a terminal the line `export ROS_MASTER_URI=http://{HOSTNAME_OF_MACHINE_RUNNING_ROSCORE}:11311` needs to be executed, once, when you plan on using that terminal for ROS commands that require communication with the remote machine running the roscore.
* The line `export ROS_MASTER_URI=http://{HOSTNAME_OF_MACHINE_RUNNING_ROSCORE}:11311` can be added to your 'bashrc'. This will ensure you _don't_ have to enter that line each time you open a terminal.
```console
$ echo 'export ROS_MASTER_URI=http://{HOSTNAME_OF_MACHINE_RUNNING_ROSCORE}:11311' >> ~./bashrc
```
* Keep in mind that by adding this line to your .bashrc file a roscore should be running on the machine with hostname {HOSTNAME_OF_MACHINE_RUNNING_ROSCORE} **and** both machines should be able to communicate with each other.
* To run a local roscore the line needs to be commented or removed from your bashrc file, **or** the setting can be overridden (for the terminal that you are in) by executing `export ROS_MASTER_URI=http://localhost:11311`.
