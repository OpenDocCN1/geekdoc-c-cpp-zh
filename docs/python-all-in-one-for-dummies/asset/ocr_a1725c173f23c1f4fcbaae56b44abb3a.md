# fetchUltraDistance()

The fetchUltraDistance() function performs a measurement from the ultrasonic distance sensor in the head of the robot and returns the distance in centimeters (cm):

```
fetchUltraDistance()
```

# Main motor functions

The main motor on our robot drives the back wheels and moves the robot. The motor functions are used to tell how fast and how long to run the main motor.

# motorForward()

The motorForward() function drives the robot forward at speed for the delay number of seconds before shutting off the motors:

```
motorForward(speed, delay)
```

The speed parameter sets the duty cycle of the PWM GPIO pin driving the interface for the motor. It goes from 0 (off) to 100 (fast).

The delay parameter tells the driver how long to run the motor, in seconds.

# motorBackward()

The motorBackward() function drives the robot backward at speed for the delay number of seconds before shutting off the motors:

```
motorBackward(speed, delay)
```

The speed parameter sets the duty cycle of the PWM GPIO pin driving the interface for the motor. It goes from 0 (off) to 100 (fast).

The delay parameter tells the driver how long to run the motor, in seconds.

# stopMotor()

The stopMotor() function stops the main motor immediately:

```
stopMotor()
```