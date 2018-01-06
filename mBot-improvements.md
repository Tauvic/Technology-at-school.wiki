# Motor basics

## The theory
<img align="right" width="400" src="https://github.com/Tauvic/Technology-at-school/blob/master/Robots/Makeblock/images/differential_drive_1.png">
The robot has two wheels in a configuration called <a href="https://en.wikipedia.org/wiki/Differential_wheeled_robo">differential drive</a>. The speed of the motor is regulated by setting the power of the motor to a value ranging from -255 to 255. A negative value rotates the wheel backwards a positive moves it in a forward direction. The robot will move forward in a straight line when both motors receive equal power (L=R). It will make a left turn when the right motor receives more power then the left motor (L&lt;R). The robot rotates around its own axle (like a tank) when the motors are powered with opposite power settings (L=-R).

## In reality

So far the theory. In practice the robot will not move at all when there is not enough power applied to the motor, this because of friction and inertia. At least a setting in the range of 60-70 is required to get the robot into motion. Once the robot is moving this power can be reduced.

Now you want to turn left or right for 90 degrees. You have to drive one wheel for some time to make it turn. But when should you stop its turn? Driving it too short won't make a 90 degrees turn and driving to long will make it spin around. There are some methods to make a proper turn:

* Use a timer and determine its rotation experimental (depends on robot speed, cheap, inaccurate)
* Use a grid, a line sensor and detect when it has made a 90 degrees turn (independent of speed, cheap)
* Use a gyro sensor, sense its turn rate and calculate the turn (expensive, complex, no lines required)

In order to make the robot move as you wan't you have to find out how it works the best for you, your skills and your budget. Each robot has slightly different behavior because motors are not exactly equal and batteries loose power over time. You also like to keep your robot in good shape by minimizing the wear of motor and gearbox, by driving the robot with care and minimize abrupt speeds changes. To achieve all this you have to design your software with care and calibrate your robots sensors.

## Testing the robot

Speed tests
* Minimum-start-speed: Determine the minimal required power at which the robot starts moving.
* Minimum-rolling-speed: Determine the minimal required power at which the robot keeps moving.
* Power-speed-ratio Find out for each power setting (range 0-255) the actual speed in cm per second.
* Acceleration: Determine time to accelerate from zero to a certain speed

Results:
* Minimum-start-speed: 60 (reliable minimum speed)
* Minimum-rolling-speed: 30 (drive 60 for 0.5 seconds and then reduce speed to 30)
* Power-speed-ratio Find out for each power setting (range 0-255) the actual speed in cm per second.
* Acceleration: Determine time to accelerate from zero to a certain speed

# Line following

Out of the box the mBot robot has a 2 sensor line detector. This sensor can be used for basic line following but cannot detect line crossings because for that we need more sensors.
<img align="right" width="400" src="https://github.com/Tauvic/Technology-at-school/blob/master/Robots/Makeblock/images/line_crossing_1.jpg"/>

***

For this we need a line sensor with multiple sensors a so called sensor array.
<img align="right" width="400" src="https://github.com/Tauvic/Technology-at-school/blob/master/Robots/Makeblock/images/MeLineFollowerSensor.jpg"/>

> Me Line Follower Array is specially designed for professional users who need to make advanced line-following robots. It has 6 pairs of infrared sensors on which the high-precision comparators will compare the detected colors. Compared to Me Line Follower, it has higher precision. When a black line on the white background is detected by the comparators, the LED light will turn on and the robot will move along the black line. But when a white line on black background is detected, robot will follow the white line. You can also adjust the sensitivity with the potentiometer next to the sensors, so that the sensors will be adapted to different surroundings and detecting heights. This module utilizes unibus to transmit data. The MCU inside is used to send data to the main controller.

Although qualified as "professional" the Me Line Follower Array does not come with out of the box documentation, software and guidance. It takes quit a lot of work and frustration to get it working. But once it works it works quit well, but consumes a lot of energy and drains the batteries.

Standard line following use cases
* Follow a (more or less) straight line
* Curved line following

In order to follow the line the line detector provides the robot with a indication of its relative position to the line. The value varies from minus 30 (the line is to the left) to plus 30 (the measurement unit is millimeter). When the robot is exactly on the line it receives zero. If there is no line at all the position is 64.

A basic [PID controller](https://en.wikipedia.org/wiki/PID_controller) adjusts the motor power every 50mSec to keep the robot on the line (motor_speed = base + error * Kp). When driving slow (80) a Kp setting of 3.0 will do fine. Note that a PID controller can handle straight and curved lines but is not good for following sharp angles.

<img align="right" width="400" src="https://github.com/Tauvic/Technology-at-school/blob/master/Robots/Makeblock/images/line_follower_1.jpg"/>

Detecting crossings and making turns
* Detect X crossing
* Detect T-crossing
* Detect left / right turn
* Detect end of line
* Make left/right, u-turn, drive forward

The line detector detects the type of crossing and the live driver makes a decision which way to go. In order to handle crossings with sharp angles the robot must temporarily switch off line following with the PID controller. The robot makes a left or right turn, passes the crossing or makes a u-turn. When finished with this move it resumes PID driven line following.

Line sensor array in action: [Video](https://www.youtube.com/watch?v=7yglq2fK8Ms&t=6s)