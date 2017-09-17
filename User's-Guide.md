# Getting Started with WilsonROS
TODO

## Install ROS
TODO

### With VM (easy, only simulator)
TODO

### On Ubuntu 16.04 (recommended)
TODO

## Create catkin Workspace
TODO

## Clone Repository into catkin Workspace
TODO

## Build Project with catkin_make
TODO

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
TODO

## Coverage Visualization
TODO

## Navigation Visualization
TODO

# Floor Mapping
TODO

# Floor Navigation
TODO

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
