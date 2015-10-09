A common computer setup to use with the Rosbee consists of multiple machines; One machine is mounted on top of the mobile Rosbee platform (for interfacing with the hardware); another machine is used for interfacing with the user (manual control, visualizing data etc.). These machines communicate using a wireless local network.

**ROS Wiki Tutorials and background information:**
* [ROS Wiki NetworkSetup](http://wiki.ros.org/ROS/NetworkSetup)
* [ROS Wiki MultipleMachines Tutorial](http://wiki.ros.org/ROS/Tutorials/MultipleMachines)

////////
### Network Setup
1. Setup a local wireless network
2. Make sure both Machines (Rosbee & workstation) are connected to same network
3. From both machine perform a ping test based on their hostnames
   * From the workstation:
     `ping {ROSBEE_HOST_NAME}`
   * From Rosbee:
     `ping {WORKSTATION_HOST_NAME}`
4. The responds might look similar to this:
```console 
   PING robot (192.168.178.117) 56(84) bytes of data.
   64 bytes from robot (192.168.178.117): icmp_seq=1 ttl=64 time=7.36 ms
   64 bytes from robot (192.168.178.117): icmp_seq=2 ttl=64 time=2.68 ms
   64 bytes from robot (192.168.178.117): icmp_seq=3 ttl=64 time=1.67 ms
```
....................


