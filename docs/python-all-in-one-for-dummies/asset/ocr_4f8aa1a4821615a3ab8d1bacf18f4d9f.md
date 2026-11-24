To set up the software, follow these steps:

+   1. Create a directory in your main directory by entering the following:

```
cd
mkdir dcMotor
cd dcMotor
```

Now you're in the dcMotor directory.

+   2. Install the SDL_Pi_GroveI2CMotorDrive Python3 library on the Raspberry Pi by using the following command in your Terminal pane to clone the library:

```
git clone https://github.com/switchdoclabs/SDL_Pi_
GroveI2CMotorDrive.git
```

The git `clone` command clones the git repository located at the address and copies it to your Raspberry Pi. If you enter `ls` in the terminal pane, you'll see the following output:

```
pi@RPi3-60:~ /dcMotor $ ls
SDL_Pi_GroveI2CMotorDrive
```

+   3. Using nano (or your favorite text editor), create a file called dcMotorTest.py and enter the following code:

```
import sys
sys.path.append("./SDL_Pi_GroveI2CMotorDrive")

import SDL_Pi_GroveI2CMotorDrive
import time

"#0b1010" defines the output polarity
"#10" means the M+ is "positive" while the M- is "negative"
MOTOR_FORWARD = 0b1010
MOTOR_BACKWARD = 0b0101

try:
    m = SDL_Pi_GroveI2CMotorDrive.motor_drive()

    #FORWARD
    print("Forward")
    #defines the speed of motor 1 and motor 2;
    m.MotorSpeedSetLAB(100,100)
```