### Objective and Description
The project is aimed at developing software for autonomous farming drones. One of the primary applications in farming which we wanted to focus on is Crop Dusting. The software is currently developed for a quadrotor running [APM](http://ardupilot.org/) flight stack. The hardware used is [Parrot Bebop 2](https://www.parrot.com/us/drones/parrot-bebop-2). 

The software package takes as input a GPS bounding box, generates a trajectory for uniform coverage avoiding static pre-labeled obstacles. Then it makes the drone follow the trajectory while avoiding dynamic obstacles in the path. The dynamic obstacles can either be detected using a Sonar or a Camera ([AR TAGS](https://en.wikipedia.org/wiki/ARTag)).
 
The current project is a starting point for achieving the ultimate  goal of fully autonomous crop dusting and the development is still in progress.
 