This is the Developer's Guide. It contains the technical details of the implementation. The guide assumes that you have read the [User's Guide](Users_Guide) and have advanced programming skills. If you are not familiar with ROS (Robot Operating System) please read the [ROS Documentation](http://wiki.ros.org).

# SLAM

# Coverage

# Navigation

## Zone Generation

## Planner
The planner node in `scripts/planner.py` performs high level task planning with a [SMACH state machine](http://wiki.ros.org/smach).

With the [smach_viewer](http://wiki.ros.org/smach_viewer) you can view the current state of the planning node:
 
![WilsonROS SMACH State Machine](https://raw.githubusercontent.com/wiki/WilsonROS/wilson_ros/Developer's-Guide/WilsonROS_smach_graph.png)