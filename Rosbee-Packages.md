## Setup Rosbee Packages
1  Clone the Rosbee repository to the src directory of your catkin workspace:
```console
   #Source your workspace eg:   
   $ source ~/catkin_ws/devel/setup.bash
   #Navigate to your workspace source folder and clone the Rosbee repository
   $ roscd
   $ cd ../src
   $ git clone https://github.com/KrisPiters/rosbee.git
```
2  Installing additional dependencies for the Rosbee packages:
```console
   #Source your workspace eg:   
   $ source ~/catkin_ws/devel/setup.bash
   $ roscd
   $ cd ..
   $ catkin_make
   $ source devel/setup.bash
   #Install additional packages required by the Rosbee packages using rosdep:
   $ rosdep install --from-paths ./src/rosbee/rosbee_ros --ignore-src --rosdistro indigo -y
```
3  Add your current user to the dialout group (needed for communication between rosbee_node and hardware over a serial connection):
```console
   $ sudo adduser {YOUR_USERNAME} dialout
```