We used [Parrot Bebop 2](https://www.parrot.com/us/drones/parrot-bebop-2) without the [Parrot SDK](https://developer.parrot.com/docs/SDK3/). The following benefits were associated with this decision:
* We saved time that would have been consumed in procuring and assembling the different components and sensors of a quadcopter.
* Integrated sensors that are well calibrated and a CPU running Linux distribution allowed flexibility to load different flight stacks without much hassle.
* The Bebop 2 uses WiFi network for communication against radio for most quadcopters. This allowed easy monitoring using telnet.
* Pre-built binaries of [Ardupilot](http://firmware.ardupilot.org/Copter/2018-04/2018-04-04-15:04/bebop/) are available for Bebop 2.
* We could easily benchmark performance of our flight software with original Parrot software (for the same hardware). 
* There is a provision on the Bebop 2 to get 4,8 and 12 V power supply. This allows us to add additional modules including a [Raspberry Pi Zero](https://www.raspberrypi.org/). 

Though Bebop 2 proved to be an excellent choice, there were some challenges:
* The Linux BusyBox distro on the Bebop 2 does not include some basic functions and features such as a package manager and need to be installed. This requires knowledge of Linux file system and there is always a possibility that you may end up bricking the Bebop 2.
* The flight stack on Bebop 2 is a giant monolithic program which does everything. This includes contolling actuators, reading sensors, video streaming, etc. This makes it extremely difficult to to just access or replace individual features without using Parrot SDK.
* Accessing the camera devices on Bebop 2 for video streaming is difficult. Without sufficient knowledge of the hardware, it is hard to find the necessary video drivers.
* The USB port on the Bebop 2 does not provide sufficient current to power up a Raspberry Pi Zero.

An alternative choice would have been to develop the quadcopter from scratch, adding the minimal set of sensors and components crucial for the objective. Some basic research in his area is documented [here](https://docs.google.com/document/d/1N9_OK_7H25TOzW9Ty6zV8YLTL-zVpi25r5qyjRxC_QM/edit?usp=sharing).