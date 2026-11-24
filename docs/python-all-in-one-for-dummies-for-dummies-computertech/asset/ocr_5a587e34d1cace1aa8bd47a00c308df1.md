Now, let's power the Raspberry Pi up and start writing some Python! After power-up, you should see all five LEDs shining on the Grove I2C motor drive board. If not, shut the Pi down again and check your wiring.

# Python DC motor software

DC motors are often used for robot wheels, and so the words forward and backward should start to give you some ideas for later in the book when we are building a robot car.

The software we are going to use for the Python DC motor experiment should have a familiar feel because it is very similar to the I2C software we dealt with in Chapters 2 and 3.

The use of Python libraries are key to being productive in writing Python applications. We will be using the SDL_P1_HDC1080_Python3 available on Github.com.

To set up the software, follow these steps:

+   1. Create a directory in your main directory by entering:

```
cd
mkdir dcMotor
cd dcMotor
```

Now you are in the dcMotor directory.

+   2. Before looking at the Python code for running your motors, install the library on the Raspberry Pi. You do this by “cloning” the library located up at github.com by using the following command in your terminal window:

```
git clone https://github.com/switchdoclabs/SDL_Pi_GroveI2CMotorDrive.git
```

The git clone clones the git repository located at the address and copies it to your Raspberry Pi. If you enter ls in the terminal window, you will see the following output:

```
pi@RP13-06:~/dcMotor $ ls
SDL_Pi_GroveI2CMotorDrive
pi@RP13-06:~/2CTemperature $
```