jBot is a robotic platform using an arduino for low-level motor and sensor control, and a Raspberry Pi for the higher level brain functions.  Communication between the arduino and Pi happens over the serial interface, and the robot can be manually controlled by issuing commands through a local FIFO on the Pi.  A control program is included to send commands through the FIFO.  The robot has a pan/tilt mounted camera and can be controlled remotely over Wi-Fi while using the camera to navigate or observe.

This is in its very early stages, and the code is currently a mess, but the main architecture is in place and should be usable as a starting point.  The controller uses a subsumption architecture, whereby lower priority tasks are overridden (subsumed) by higher priority tasks.  The architecture supports the following tasks (in priority order:

* Manual control
* Avoid obstacles
* Steer to heading
* Steer to geographic (GPS) coordinates

Manual control is fully implemented and works well - you can control the robot remotely while viewing the camera via a web browser.  Full forward/reverse/speed/left/right is supported, as well as direct control of the pan/tilt servos for the camera, allowing you to drive the robot from a desktop browser while controlling the postion of the camera.

Obstacle avoidance has not been implemented yet, but there is placeholder code for it in the architecture

Steer to heading is implemented via magnetometer readings sent over the serial link from the arduino.  The magnetometer must be mounted in such a way as to be clear of magnetic/electrical interference from the motors.  Mine is mounted on a pedestal about 0.5m above the main platform.  The arduino sends the raw magnetometer readings to the Pi, along with accelerometer and gyro readings, where they are combined into a tilt-compensated heading.  The robot uses a PID controller to steer to the desired heading and maintain the selected course.  The selected course can be changed via the manual control program, or calculated using current location and target location for following a series of GPS coordinates.

Steer to geographic (GPS) coordinates.  This is not fully implemented, but the basic architecture is in place.  The Pi gets the robot's current location via a GPS attached to the arduino.  Using the current location, it calculates the required heading to reach the target location and then uses the "Steer to heading" functionality to maintain a course to the target location.  As the current location changes, the target heading is continuously updated, and the robot will continue on the calculated course until it reaches its destination.  Not implemented yet, but the idea is to supply an input file containing a series of waypoints.  The robot will drive to each waypoint while avoiding obstacles along the way, while the operator observes its progress remotely from a web browser via the onboard camera, and can override the autonomous control at any time in case the robot gets stuck.


NOTE: This project makes use of Brett Beauregard's excellent [Arduino PID library](http://playground.arduino.cc/Code/PIDLibrary) for the PID controllers.  This library was intended for use on the Arduino, but with very little modification I'm using it instead on the Raspberry Pi side to set the motor speeds (which then get sent over to the arduino to control the motors).  I just wanted to give him proper credit for his contribution since I'm using his library in a way not exactly as intended - in the spirit of open source, I don't think he'll mind.  Other Arduino libraries are also used on the Arduino, but they are used in their intended way.

