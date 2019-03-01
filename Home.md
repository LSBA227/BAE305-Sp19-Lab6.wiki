# Lab 6 - Simple Robot Sensing Movement
# By: Lukas Banhidy and AJ Smith
# Summary
The goal of this lab was to utilize the robot previously built in Lab 2 in conjunction with Arduino program in order to have the robot complete simple maneuvering tasks by following code for specified motions through timing as well as using the line follower boards attached to the front of the robot to control motion depending on the output they gave.
# Materials
Several materials were used in this lab. One was the completely assembled robot, which consisted of the chassis assembly, two line followers, two motors and wheels, two bread boards, and an Arduino Uno board. Additionally, Arduino programing software was used to code the robot and a flashlight and digital multimeter were used to find voltages from each line follower in several light conditions.
# Assembly Procedures
Coming into the lab, the robot was already assembled according to the instructions from Lab 2. From there, the only "assembly" was typing codes and uploading it to the Arduino on board of the robot.
# Test Procedure
There were two types of testing for this lab; The '20/20 Vision' Test and the 'Move It, Move It' tests. For the 20/20 testing, the line followers were tested by applying a voltage meter across the output and ground ports on the sensors to find the output voltage from both the left and right sensors i ambient light on the counter, with a bright flashlight, completely covered, on the white floor tiles, and over the black electrical tape. We then wrote a code so that it would display an "X" or "O" before the sensor's voltage value depending if it detected it was over the black electrical tape or not. The second part of the testing involved writing various Arduino codes to control both motors for the speed, direction, and actions based on the environment it was driving in. These codes were first verified in Arduino and tested before the TA to ensure the robot followed the specified motion and speed for each step.
# Test Results
Seen in these results is the results from the line sensor checks as well as the coding for each part of the testing for the robot. The robot successfully passed each required step and functionality was approved by the TA. 

**Sensor Values:**

![](https://github.com/LSBA227/BAE305-Sp19-Lab6/blob/master/lab6data.png)
![](https://github.com/LSBA227/BAE305-Sp19-Lab6/blob/master/lab6part1.png)

**Slow, Medium, and Fast straight line speed control:**

![](https://github.com/LSBA227/BAE305-Sp19-Lab6/blob/master/lab6datapart6slow.png)
![](https://github.com/LSBA227/BAE305-Sp19-Lab6/blob/master/lab6datapart6medium.png)
![](https://github.com/LSBA227/BAE305-Sp19-Lab6/blob/master/lab6datapart6fast.png)

**10 Foot Speed/Time Tests:**

**Slow:** 28 seconds

**Medium:** 11 Seconds

**Fast:** 5 Seconds

**Directional Turning:**

![](https://github.com/LSBA227/BAE305-Sp19-Lab6/blob/master/lab6datapart8forward.png)
![](https://github.com/LSBA227/BAE305-Sp19-Lab6/blob/master/lab6datapart8reverse.png)
![](https://github.com/LSBA227/BAE305-Sp19-Lab6/blob/master/lab6datapart8left.png)
![](https://github.com/LSBA227/BAE305-Sp19-Lab6/blob/master/lab6datapart8right.png)

**Square Turning:**

https://github.com/LSBA227/BAE305-Sp19-Lab6/blob/master/lab6datapart9square.png

**10 Foot Forward, 10 Foot Reverse:**

![](https://github.com/LSBA227/BAE305-Sp19-Lab6/blob/master/lab6datapart10%2611.png)

**Forward Drive and Stop Over Tape:**

![](https://github.com/LSBA227/BAE305-Sp19-Lab6/blob/master/lab6datapart12%2613.png)

# Discussion
Testing went fairly smooth for this lab. We incurred some coding issues at first but were able to find and correct our mistakes as we went through each step. While completing our testing, we found several key pieces of information that allowed our code to be successful. One critical finding was that cutoff voltage for the line sensors to detect whether or not they were over the black electrical tape was 4.8V. Another finding was the minimum output for the PWM that would allow our robot to move forward continuously was 75. We were able to have it move at lower values, however it would stall due to friction with the floor and required a push to have it continue moving. Overall, this lab provided a very hands-on learning experience in coding as well as an understanding of the operation of our robot so we can better write coding for specified speeds and movements of the machine.