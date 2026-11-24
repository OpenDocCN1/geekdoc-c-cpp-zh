This is really only useful if, for example, you were driving the motor in another thread. You can think of a thread as another program running at the same time as your main program. This is a sophisticated programming technique that has some huge benefits to writing robot code.

# Servo functions

This group of functions control the three servos on the robot: head-turning, head-tilting, and front wheels.

# headTurnLeft()

This function turns the robot head all the way to the left:

```
headTurnLeft()
```

“All the way to the left” is defined in the calValues.py file. Refer to Chapter 2 in this minibook for information on the calibration values and how to set them using the calibrateServos.py program.

# headTurnRight()

This function turns the robot head all the way to the right:

```
headTurnRight()
```

“All the way to the right” is defined in the calValues.py file. Refer to Chapter 2 in this minibook for information on the calibration values and how to set them using the calibrateServos.py program.

# headTurnMiddle()

This function turns the robot head towards the front:

```
headTurnMiddle()
```

“The middle” is defined in the calValues.py file. Refer to Chapter 2 in this minibook for information on the calibration values and how to set them using the calibrateServos.py program.