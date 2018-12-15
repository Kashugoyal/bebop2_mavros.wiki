
The Bebop 2 comes pre-loaded with a Linux distribution running Parrot's flight stack. Along with this there are a bunch of scripts for different functions such as what to do when the power button is pressed. The Parrot's flight stack is provided as binaries and any development will require setting up the Parrot SDK.

We intended to use ROS for the project which was easy using [MAVROS](http://wiki.ros.org/mavros), a ROS package which communicates with [APM](http://ardupilot.org) and [PX4](https://px4.io/) autopilot softwares using [Mavlink](https://en.wikipedia.org/wiki/MAVLink) protocol.


For the project we used [Ardupilot](http://ardupilot.org) as the autopilot software. The pre-built binaries are available for the Bebop 2 and for several other ready-to-fly and almost ready-to-fly quadrotor kits. The benefits of choosing Ardupilot were:

* THe autopilot software is compatible with different hardware kits and can be even compiled for custom CPU boards.
* It comes with [SITL simulator](http://ardupilot.org/dev/docs/sitl-simulator-software-in-the-loop.html) which allows easy testing and development.
* It has pre-defined modes of operation, each defining a specific behavior of the drone.
* Extensive documentation and community support is available.
* Option to send manual motion commands as well as have automated flight and switch between the two with ease.

The Ardupilot program runs on the bebop and communicates with the control station (our PC) using WiFi network over Mavlink protocol. This part is taken care of by the ROS package Mavros as discussed earlier. Mavros also receives state information from the autopilot and publishes them as ROS topics.

Our package implements a `drone` class that listens to the relevant topics and stores information as class variables which are used for drone functionality. The class also creates a new topic called `/obstacle_disctance` which advertises the distance of the nearest sighted obstacle. This can be either from the sonar sensor or from the camera, depending on the hardware. 

The work flow is as follows:
- Specify a GPS bounding box using two diagonal vertices
- Mark the area that the drone need not cover by drawing a rectangle covering the area - can include static obstructions
- Now a trajectory will be generated.
- Launch the demo.launch file. This will make the drone to go to the staring point, follow the trajectory avoiding obstacles and come back to home position

The two ROS parameters `/dodge_obstacle` and `/enable_sonar` determine the behavior of the drone when an obstacle is seen and choose between sonar or camera respectively. 