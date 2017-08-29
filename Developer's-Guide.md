This is the Developer's Guide. It contains the technical details of the implementation. The guide assumes that you have read the [User's Guide](Users_Guide) and have advanced programming skills. If you are not familiar with [ROS (Robot Operating System)](http://www.ros.org) please read the [ROS Documentation](http://wiki.ros.org).

# Building the Robot
## Hardware
The robot used for this project is a Kobuki [Turtlebot 2](http://www.turtlebot.com/turtlebot2/). It can receive commands from
other devices using the [Robot Operating System (ROS)](http://www.ros.org). The robot itself is shaped like a disk
(see two figures below) and on top a platform can be attached to mount the computing unit and sensors.

### Kobuki Turtlebot 2 front view
![Kobuki Turtlebot 2 front view](Developer's-Guide/Robot-front.jpg)

### Kobuki Turtlebot 2 back view
![Kobuki Turtlebot 2 back view](Developer's-Guide/Robot-back.jpg)

### Computing Unit
The computing unit used in the project is a Intel NUC with a Celeron Processor. To avoid tilting
of the robot, when it accelerates, the robot was build as small as possible with only one
platform attached. To make this working, some 3D-printed parts had to be added. One
is a base plate to attach the NUC to the robot:

#### Front view
![NUC front view](Developer's-Guide/NUC2.jpg)

#### Bottom view
![NUC bottom view](Developer's-Guide/NUC1.jpg)

#### Back view (attached)
![NUC back view (attached)](Developer's-Guide/NUCattached1.jpg)

### Adapter for the Astra
Another 3D-printed part is an adapter to attach a Kinect-like system called Astra. This adapter fits
into the slot, which is normally for cable management, but by reversing the orientation
of the platform, it can be used to attach the Astra this way:

![NUC back view (attached)](Developer's-Guide/AstraAdapter.jpg)

### Power and Wiring
The NUC is powered by the battery of the Turtlebot and is connected to the 12V
output. For the data connection between the robot and the NUC, a USB-B cable is
used. The Astra and the RPLIDAR are connected via USB to the NUC. The
RPLIDAR is attached to a so called ”charging capable” USB-port, which is able to
deliver the necessary current.

## Initial Setup
The initial setup was already done by Kuboki. The robot only has to be connected
to the same Wifi. To facilitate the startup, a `.launch`-file has been written, 
which contains the following:

```xml
TODO
```
It starts up the robot, after that the `RPLIDAR` and than creates a `tf` for the laser
sensor, which is about 3cm above the ground.

# Simulator
For the simulator the stage ros package has been used. For the robot model, a predefined
Turtlebot model was used. Only the laser sensor parameters were changed to match the
`RPLIDAR`. This is done in the `turtlebot_model.inc` at top in the ranger-section.
The field of view (`fov`) is changed to `360`, as well as the samples. The map in the
simulator shows the 3rd floor of the SA building at the University of Duisburg-Essen,
which is the place where the real robot was tested. The localization in the simulator is done by the
fake amcl-package which provides a pseudo Monte Carlo localization.

![Simulator](Developer's-Guide/Simulator.png)

# Localisation
For the localization of the real robot adaptive Monte Carlo localization is used (amcl).
The corresponding ROS package can be used out of the box with the following parameters:

* `use_map_topic = false` to get the map over the global frame
* `scan_topic = scan` to set the correct topic for the laser scanner
* `initial_pose_(x,y,z) = 0.0`
* `odom_frame_id = odom` to set the odometry frame identifier
* `base_frame_id = base_link` to set the base frame identifier
* `global_frame_id = map` to set the global frame identifier

# SLAM

# Coverage

# Navigation

## Zone Generation

## Planner
The planner node in `scripts/planner.py` performs high level task planning with a [SMACH state machine](http://wiki.ros.org/smach).

With the [smach_viewer](http://wiki.ros.org/smach_viewer) you can view the current state of the planning node:
 
![WilsonROS SMACH State Machine](Developer's-Guide/WilsonROS_smach_graph.png)