
```python
import time

RI = RobotInterface.RobotInterface()

print ("Robot Interface Test")

print ("LED tests")
RI.set_Front_LED_On(RI.left_R)
time.sleep(0.1)
RI.set_Front_LED_On(RI.left_G)
time.sleep(0.1)
RI.set_Front_LED_On(RI.left_B)
time.sleep(0.1)
RI.set_Front_LED_On(RI.right_R)
time.sleep(0.1)
RI.set_Front_LED_On(RI.right_G)
time.sleep(0.1)
RI.set_Front_LED_On(RI.right_B)
time.sleep(1.0)

RI.set_Front_LED_Off(RI.left_R)
time.sleep(0.1)
RI.set_Front_LED_Off(RI.left_G)
time.sleep(0.1)
RI.set_Front_LED_Off(RI.left_B)
time.sleep(1.0)
RI.set_Front_LED_Off(RI.right_R)
time.sleep(0.1)
RI.set_Front_LED_Off(RI.right_G)
time.sleep(0.1)
RI.set_Front_LED_Off(RI.right_B)
time.sleep(1.0)

RI.rainbowCycle(20, 1)
time.sleep(0.5)

# Runs for 40 seconds
#RI.TheaterChaseRainbow(50)
time.sleep(0.5)

print ("RI.Color(0,0,0):=", RI.Color(0,0,0))
RI.colorWipe(RI.Color(0,0,0))
time.sleep(1.0)

for pixel in range (0,12):
    RI.setPixelColor(pixel,RI.Color(100,200,50),50)
    time.sleep(0.5)

print ("Servo Tests")
RI.headTurnLeft()
time.sleep(1.0)
RI.headTurnRight()
RI.headTurnMiddle()
RI.headTurnMiddle()
time.sleep(1.0)

RI.headTiltDown()
time.sleep(1.0)
RI.headTiltUp()
time.sleep(1.0)
RI.headTiltMiddle()
time.sleep(1.0)

RI.wheelsLeft()
time.sleep(1.0)
RI.wheelsRight()
time.sleep(1.0)
RI.wheelsMiddle()
time.sleep(1.0)

print("servo scan tests")
for percent in range(0,100):
    RI.headTurnPercent(percent)
for percent in range(0,100):
    RI.headTurnPercent(percent)
for percent in range(0,100):
    RI.wheelsPercent(percent)

print("motor test")
RI.motorForward(100,1.0)
time.sleep(1.0)
RI.motorBackward(100,1.0)

print("ultrasonic test")
print ("distance in cm:", RI.fetchUltraDistance())

print("general function test")
RI.allLedsOff()
RI.allLedsOffServos()
```

Note: We have commented out the test code for RI.theaterChaseRainbow()
because it runs for 40 seconds.

## ROS: THE ROBOT OPERATING SYSTEM

We have written a fairly simple interface class for the PiCar-B robot. This allows us to control the robot from a Python program. If we had more room in this book (actually another whole book could be written about the use of ROS for a robot like ours), we would connect up our robot to the ROS (Robot Operating System). ROS is a system specifically designed for controlling robots in a distributed system. Even though it is called the Robot Operating System, it really isn't an operating system.

ROS is what is called _middleware_. Middleware is software that is designed to manage the complexity of writing software in a complex and heterogeneous (meaning lots of different types of robots and sensors) environment. ROS allows us to treat very different robots in a very similar manner.

ROS operates using what is called a publish-subscribe system. It works like a newspaper. A newspaper publishes stories, but only the people that subscribe to the newspaper see those stories. You might have a subscriber that only wants a subscription to the comics. Or the front page.

ROS works like that. A robot like ours may publish the current value of the ultrasonic sensor or the current camera image (or even a video stream) and other computers or robots on the network could subscribe to the video stream and see what your robot is seeing. And your robot could subscribe to other sensors (such as a temperature sensor located in the middle of the room) or even look at what the other robots are seeing. The power of this technique is that now you can make your robot part of an ecosystem consisting of computers, sensors, and even people making use of your data and contributing information to your robot.

We could build a ROS interface on our robot and then we could control it remotely and feed sensor data to other computers.

In many ways, ROS really rocks. Find out more about ROS at http://www.ros.org/.

Run the program by typing `sudo python3 RITest.py` into a terminal window. Note that you have to use `sudo` because the Pixel LEDs require root permission (granted by sudo) to correctly run.

```
Robot Interface Test
LED tests
RI.Color(0, 0, 0) = 0
Servo Tests
servo scan tests
motor test
ultrasonic test
distance in cm: 16.87312126159668
general function test
```

Here's a link to the video of the RobotInterface class test: https://youtu.be/1vi-U6ao0I

## Coordinating Motor Movements with Sensors

The ability to modify and coordinate motor movements with sensor movements is key to movement in the environment. Sensors give information to be acted upon as well as feedback from our motions. Think of the act of catching a baseball with a glove. Your sensors? Eyes and the sense of touch. Your eyes see the ball and then move your hand and arm to intercept the ball. That's coordinating your movement with a sensor. The feedback? Knowing you have caught the ball in your mitt by the feeling of it hitting your gloved hands. Of course, you are also updating your internal learning system to become better at catching the ball.

PiCar-B has two sensors that read information from the outside world. The ultrasonic sensor can detect what is in front of the robot while the camera can photograph the world, and then the robot can analyze what it is seeing. The first thing to remember, however, is that robot vision is hard. Very hard. We touch upon using the camera images for analysis in the next chapter of this book. Chapter 4 talks about using artificial intelligence in robots, and we will be building an example of how to do this using machine learning.

For our example, we will focus on the simpler sensor, the ultrasonic distance sensor.

Here is an example of code that will move the robot forward or backwards depending on the distance from the object in front of the robot. Here is the Python code for simple_feedback.py:

```python
#!/usr/bin/python3
# Robot Interface Test

import RobotInterface
import time

DEBUG = True

RI = RobotInterface.RobotInterface()

print('Simple Feedback Test')

RI.centerAllServos()
RI.allLEDsOff()

# Ignore distances greater than one meter
DISTANCE_TO_IGNORE = 1000.0
# Close to 10cm with short moves
DISTANCE_TO_MOVE_TO = 10.0
# How many times before the robot gives up
REPEAT_MOVE = 10

def bothFrontLEDsOn(color):
    RI.allLEDsOFF()
    if (color == "RED"):
        RI.set_Front_LED_On(RI.right_R)
        RI.set_Front_LED_On(RI.left_R)
        return
    if (color == "GREEN"):
        RI.set_Front_LED_On(RI.right_G)
        RI.set_Front_LED_On(RI.left_G)
        return
    if (color == "BLUE"):
        RI.set_Front_LED_On(RI.right_B)
        RI.set_Front_LED_On(RI.left_B)
        return

try:
    Quit = False
    moveCount = 0
    bothFrontLEDsOn("BLUE")
    while (Quit == False):
        current_distance = RI.fetchUltraDistance()
        if (current_distance > DISTANCE_TO_IGNORE):
            bothFrontLEDsOn("BLUE")
            if (DEBUG):
                print("distance too far = [%6.2f]cm" %
                      format(current_distance))
        else:
            if (current_distance < 10.0):
                # reset moveCount
                # the Robot is close enough
                bothFrontLEDsOn("GREEN")
                moveCount = 0
                if (DEBUG):
                    print("distance close enough ={:6.2f}cm"
                          .format(current_distance))

                time.sleep(5.0)
                # back up and do it again
                RI.motorBackward(100,1.0)
            else:
                if (DEBUG):
                    print("moving forward ={:6.2f}cm"
                          .format(current_distance))
                # Short step forward
                bothFrontLEDsOn("RED")
                RI.motorForward(96,0.56)
                moveCount = moveCount + 1

        # Now check for stopping our program
        time.sleep(1.0)
        if (moveCount > REPEAT_MOVE):
            Quit = True

except KeyboardInterrupt:
    print("program interrupted")

print ("program finished")
```

This is a great example of the use of feedback in robotics. The robot first checks to see if it is less than one meter (1000cm) from the wall. If it is, it slowly starts to advance towards the wall in short little steps. When it is closer than 10cm to the wall, it stops, then waits five seconds and backs up to do it again.

It also gives up if it takes more than 10 moves to get to the wall, if somehow we have moved further than 1000cm away from the wall, or if the user has hit Ctrl-C to interrupt the program.

Note how we use the LEDs to give feedback to surrounding people as to what the robot is doing. This sort of visual feedback is an important part of making human-robot interaction more efficient, understandable, and safer.

The main structure of the program is contained within a Python while loop. As long as we haven't interrupted the program (or one of the other quit criteria hasn't been satisfied) our little robot will keep working until the battery goes dead.
