Three arrays are used in the program to specify the required number of revolutions, the direction of rotation, and the interstep gap;

Rev_Count: This array stores the required number of revolutions. A 0 entry specifies the end of the array. A negative value indicates that the motor is required to rotate continuously in the specified direction.

Rev_Direction: This array stores the corresponding motor rotation direction. 0 specifies clockwise and 1 specified anticlockwise rotation.

Inter_Delay: This array stores the required delay after each command.

For the example in this project, the arrays should have the following values:

```
Rev_Count[ ] = {200, 50, 100, 0}; // 0 is the terminator
Rev_Direction[ ] = {0, 1, 0}; // 0 = clockwise 1 = anticlockwise
Inter_Delay[ ] = {5000, 3000, 1000}; // Delay is in ms
```

At the beginning of the program, symbols STEP and DIRECTION are assigned to port pins RB0 and RB7, respectively. Then, the above arrays are initialized, the step count is found, and a loop is formed. Inside this loop, the motor is activated by calling function Stepper_Motor. This array has three arguments: revolution count, revolution direction, and the delay after each command. If the revolution count is negative, then the motor rotates continuously in the specified direction. The rotation stops when the revolution is specified as 0. The motor is rotated by setting the required direction and then sending pulses to the STEP input of the UCN5804N controller chip.

# Project 7.21—Stepper Motor Control Project—Simple Bipolar Motor Drive

The Bipolar Stepper motor is similar to the unipolar motor discussed in previous projects. The bipolar consists of two coils, but there is no center tap. As a result of this, the bipolar motor requires a controller where the current flow through the coils can be reversed. A bipolar motor is capable of a higher torque since entire coils may be energized, not just half of the coils. Bipolar stepper motors are usually controlled using H-bridge circuits where the current flow through the coils can easily be reversed.

# Project Description

In this project, a bipolar stepper motor is used. The motor is rotated 10 revolutions in one direction, then stopped for 5 s, and then rotated 10 revolutions in the other direction, and is then stopped.