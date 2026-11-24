```
m.MotorDirectionSet(MOTOR_FORWARD)
time.sleep(2)

#BACK
print("Back")
m.MotorSpeedSetAB(100, 100)
#0b101 Rotating in the opposite direction
m.MotorDirectionSet(MOTOR_BACKWARD)
time.sleep(2)

#STOP
print("Stop")
m.MotorSpeedSetAB(0, 0)
time.sleep(1)

#increase speed
for i in range(100):
    print("Speed:", i)
    m.MotorSpeedSetAB(i, i)
    time.sleep(.02)
print("Stop")
m.MotorSpeedSetAB(0, 0)

except IOError:
    print("Unable to find the I2C motor drive")
    print("Hit Reset Button on I2C Motor Drive and Try Again")
```

This program runs both motors forward at full speed (100), runs them backward at full speed, stops the motors, runs them backward at a slow speed ramping up to full speed, and then stops the motors.

The key aspects of this software are calls to the SDL_Pi_GroveI2CMotorDrive library. The library supports the following functions:

+   >> MotorSpeedSetAB(MotorSpeedA, MotorSpeedB): This function sets the motor speed for the A motor (M1) and the B motor (M2). The range for the motor speed is 0-100.
+   
+   >> MotorDirectionSet(Direction): This function controls whether the motors go forward or backward by using the constants set in the program, which are MOTOR_FORWARD = 0b1010 and MOTOR_BACKWARD = 0b0101.

The SDL_Pi_GroveI2CMotorDrive library uses the smbus library, one of many I2C Python libraries available. For example, in the smbus library, you send the