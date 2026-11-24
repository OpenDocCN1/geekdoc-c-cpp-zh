```
print("Stop")
m.MotorSpeedSetAB(0,0)

except IOError:
    print("Unable to find the I2C motor drive")
    print("Hit Reset Button on I2C Motor Drive and Try Again")
```

This program runs both motors forward at full speed (100), then backwards at full speed, stops the motors, and then runs them backward at a slow speed ramping up to full speed, and then stops the motors entirely.

The key aspects of this software are calls to the SDL_Pi_GroveI2CMotorDrive library. The library supports the following functions:

+   >> MotorSpeedSetAB( MotorSpeedA, MotorSpeedB): Motor speed for the A motor (M1) and the B motor (M2), Range 0-100.
+   >> MotorDirectionSet(Direction): Forward or backward —constants set in the program. MOTOR_FORWARD = 0b01010, MOTOR_BACKWARD = 0b0101

One interesting piece of the SDL_Pi_GroveI2CMotorDrive library is that it uses one of the many I2C libraries available, smbus. In the library, you send the command to the I2C board as a block write consisting of the I2C address, a command byte, and then the arguments. Here is the call for setting the motor direction:

```
#Set motor direction
def MotorDirectionSet(self,Direction):
    bus.write_i2c_block_data(self.I2CMotorDriveAddr, self.DirectionSet,
    [Direction,0])
    time.sleep(.02)
```

Time to run the DC motors now. Type this into your terminal window:

```
sudo python3 testMotor.py
```

You will be rewarded by seeing the LEDs change and seeing your motors go through a sequence that you have programmed in Python. You should be able to make your own sequences very easily from this example. Now on to a Servo motor.

> All these motors take power from the Raspberry Pi when running, so disconnect the DC motors when you are ready to move to the next section. Shut down the Pi first!