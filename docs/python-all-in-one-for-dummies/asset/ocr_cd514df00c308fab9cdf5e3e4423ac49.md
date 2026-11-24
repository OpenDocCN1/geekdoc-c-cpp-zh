To control a servo motor, you just have to set the PWM value to the position to which you want the servo moved on the appropriate PWM line in the PCA9685:

```
print ("")
print ("Servo Test - Head Left")
print ("")
pwm.set_pwm(HEAD_TURN_SERVO, 0, calValues.look_left_max)
time.sleep(1.0)
```

The number passed to the servo motor for position (calValues.look_left_max) is empirically determined later in this chapter and is set by looking at the range of the servo motor as you command it to the left and right. See “Calibrating your servos,” later in this chapter.

# Drive motor

The main drive motor is a DC motor with two wires: power and ground. (See Figure 2-4.) When you supply power (by putting 5V on the power line, for example), the motor will start spinning. Reverse the power and ground wires, and the motor spins in the opposite direction.

![](bbox=[0.25, 0.47, 0.61, 0.76])

FIGURE 2-4: The main drive motor.

You control the speed of a DC motor by using pulse-width modulation (PWM), a technique that can be used also to control the brightness of an LED (refer to Book 6, Chapter 1) and servo motors. If the power is cycled at 50 percent (half on/half off), the motor will spin at one-half of the maximum speed. Sometimes you will put an encoder on the motor shaft, which allows you to read into a computer how far the shaft has turned, giving the computer some feedback that can be useful.