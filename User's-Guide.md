# Getting Started with WilsonROS

# Other
## Fixing the initial position of the robot
The initial position is used and published by AMCL. It can be configured by editing the `launch/amcl.launch` file.
But first one needs to know the new position. This can be achieved as follows
1. Booting up the robot (as explained above)
2. Starting RViz from the command line with `rviz` (with a configured command line, as explained above)
3. Adding relevant topics to the visualization: /map, /amcl_pose
4. Selecting "2D pose estimate" ant place it at the new position approximately. The AMCL position should move to the point previously selected
5. The command line shows the newly selected pose
6. The launch file needs to be edited to match the position from the command line