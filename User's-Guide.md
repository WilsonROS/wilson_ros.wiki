# Getting Started with WilsonROS
## Installing ROS kinetic
ROS kinetic can be installed as described [here](http://wiki.ros.org/kinetic/Installation).

A VM with an ubuntu with pre-installed ROS can be found here: [PC-Setup ROS-Kinetic](https://github.com/ros-industrial/industrial_training/wiki/PC-Setup---ROS-Kinetic)

## Requirements for WilsonROS
WilsonROS requires some packages which can be installed e.g. on ubuntu using this command:
```bash
sudo apt-get -y install ros-kinetic-openslam-gmapping ros-kinetic-smach-viewer
```

## Initialization and compiling WilsonROS
Create a directory and initialize a workspace for WilsonROS
```bash
mkdir -p wilsonros/src
cd wilsonros/src
catkin_init_workspace
```

Clone the repository into the `src` folder
```bash
git clone https://github.com/WilsonROS/wilson_ros
```

Go to the `wilsonros` folder and compile the project.
```bash
cd ..
catkin_make
```
It may appear that `catkin_make` fails at first, repeating this command can solve the issue.

### Preparing the environment
The environment variables for WilsonROS can be set persistently using this commands, assuming that the workspace folder was created in the home directory:
```bash
cat - >> ~/.bashrc <<EOF
export ROS_MASTER_URI=http://10.42.0.1:11311/
cd ~/wilsonros/
source ./devel/setup.bash
EOF

source ~/.bashrc
```

## Starting Nodes
TODO

### Simulator
TODO

### Turtlebot 2
TODO

### Start Each Node Separately
TODO

## Shutdown the Robot Gracefully
TODO

# Moving the Robot
TODO
# Using rviz
TODO

## Starting rviz
TODO

## Mapping Visualization
![Mapping Visualization](User's-Guide/rviz_vizualization_mapping.png)
To get this visualization in rviz during the mapping-part run the following command locally inside the workspace:
```bash
roslaunch wilson_ros visualization_mapping.launch
```

## Coverage Visualization
![Coverage Visualization](User's-Guide/rviz_vizualization_coverage.png)
To get this visualization in rviz during the coverage&navigation-part run the following command locally inside the workspace:
```bash
roslaunch wilson_ros visualization_coverage.launch
```

## Navigation Visualization
![Navigation Visualization](User's-Guide/rviz_vizualization_navigation.png)
To get this visualization in rviz during the coverage&navigation-part run the following command locally inside the workspace:
```bash
roslaunch wilson_ros visualization_navigation.launch
```

# Floor Mapping
To create a map run the following command via ssh on the robot:
```bash
roslaunch wilson_ros mapping.launch
```
TODO

# Floor Navigation
To start the coverage&navigation process you need 3 ssh connections to the robot.
In the first connection run the following command:
```bash
roslaunch wilson_ros coverage.launch
```
In the second connection run the following command:
```bash
roslaunch wilson_ros boot_minimal.launch
```
In the third connection run the following command:
```bash
roslaunch wilson_ros navigation_minimal.launch
```
If you want to visualize the coverage / navigation data you may use rviz as described above.

## Fixing the initial position of the robot
The initial position is used and published by AMCL. It can be configured by editing the `launch/amcl.launch` file.
But first one needs to know the new position. This can be achieved as follows
1. Booting up the robot (as explained above)
![commandline](User's-Guide/rviz_from commandline.png)
2. Starting RViz from the command line with `rviz` (with a configured command line, as explained above)
![Adding topics](User's-Guide/rviz_add_window.png)
3. Adding relevant topics to the visualization: /map, /amcl_pose
![Select pose](User's-Guide/rviz_select_pose.png)
4. Selecting "2D pose estimate" ant place it at the new position approximately. The AMCL position should move to the point previously selected
![Pose on command line](User's-Guide/rviz_pose_in_commandline.png)
5. The command line shows the newly selected pose
![Update launch file](User's-Guide/launch_file.png)
6. The launch file needs to be edited to match the position from the command line
