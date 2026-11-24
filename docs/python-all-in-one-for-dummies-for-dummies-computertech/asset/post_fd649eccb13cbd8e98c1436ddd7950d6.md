
If it returns:

```
-bash: i2cdetect: command not found
```

Then you have not enabled your I2C bus. Repeat the tutorial to fix this.

On the other hand, if it returns:

```
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

Then you have been successful! Note that all dashes mean there are no sensors on the I2C bus. In our next section, we are going to add a simple one.

Now, let's talk about how to communicate with I2C devices in Python.

## Talking to I2C devices with Python

In order to talk to an I2C device, you should have one on the bus. A good one to start with is the HDC1080 temperature and humidity sensor. (See Figure 3-2.) You can get one of these inexpensive sensors on store.switchdoc.com or on amazon.com.

![](img/dcee1ad8be3cf272156328b546ca6285_525_0.png)

FIGURE 3-2: HDC1080 temperature and humidity sensor.

## THE TEXAS INSTRUMENTS HDC1080 TEMPERATURE AND HUMIDITY SENSOR

This is a pretty amazing device considering how inexpensive it is. The HDC1080 is a HDC1000 compatible temperature and humidity sensor. It is located at I2C address 0x40.

The Grove temperature and humidity sensor (HDC1080) utilizes the HDC1080 sensor from Texas Instruments. It is a digital humidity sensor with integrated temperature sensor that provides excellent measurement accuracy at very low power. The device measures humidity based on a novel capacitive sensor. The humidity and temperature sensors are factory calibrated. The innovative WLCSP (wafer level chip scale package) simplifies board design with the use of an ultra-compact package. The HDC1080 is functional within the full -40°C to +125°C temperature range, and 0-100 percent RH range. The accuracy of the chip is +/- 3 percent relative humidity and +/- 0.2C for the temperature.

Note: If you buy one on Amazon, you will need a female-to-Grove patch cable, as discussed in Chapter 2 of this minibook. The SwitchDoc Labs HDC1080 already comes with a Grove connector. You will also need the Pi2Grover Raspberry Pi-to-Grove converter that was described in Chapters 1 and 2 of this minibook, which is also available on store.switchdoc.com or on amazon.com.

Now let's install the HDC1080 I2C sensor on your Raspberry Pi. Follow these steps:

- 1. Shut down your Raspberry Pi. When the yellow LED has stopped blinking, unplug the power from your Raspberry Pi.

Never plug anything into or pull anything out a Raspberry Pi without shutting the computer down. Exceptions to this are USB ports, audio cables, and Ethernet cables, which are designed to support “hot-plugging.” The rest of the Raspberry Pi is not.

- 2. Plug a Grove cable into the HDC1080. (See Figure 3-3.)

We are using the SwitchDoc Labs HDC1080; if you are using an Amazon device, refer to Chapter 2 of this minibook for the use of a Grove patch cable.

Always shut down your Raspberry Pi first typing sudo halt on the command line (or by selecting Shutdown from the GUI menu). Wait until the yellow LED on the Raspberry Pi stops blinking before removing the power cord. This ensures that the SDCard on the Raspberry Pi has been prepared for shutdown and you won’t corrupt it. Just unplugging your Raspberry Pi may not corrupt the card, but unplugging it without shutting it down increases the likelihood of corruption. Corrupting your SDCard may not be fatal, but repairing it is a long, technical, irritating process.

![](img/dcee1ad8be3cf272156328b546ca6285_527_0.png)

FIGURE 3-3 HDC1080 with the Grove cable plugged in.

- 3. Plug the other end of the Grove cable into one of the Grove connectors marked I2C on the Pi2Grover that plugged on top of your Raspberry Pi. (See Figure 3-4.)

Note: The I2C is a bus, which means you can use any of the four I2C connectors.

![](img/dcee1ad8be3cf272156328b546ca6285_527_1.png)

FIGURE 3-4 The HDC1080 hooked up to the Raspberry Pi.

- 4. Power up the Raspberry Pi and open a terminal window.

- 5. Type into the terminal `sudo i2cdetect -y 1` and you will be rewarded with this:

```
    0 1 2 3 4 5 6 7 8 9 a b c d e f
00: -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- --
40: 40 -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

Remember the 0x40 address of the HDC1080? There it is in the output above.

Now we are ready to proceed to use Python to read the temperature and humidity from this sensor.

## Reading temperature and humidity from an I2C device using Python

The use of Python libraries are key to being productive in writing Python applications. We will be using the SDL_Pi_HDC1080_Python3, available on github.com.

To read the temperature and humidity, follow these steps:

- 1. First, create a directory in your main directory:

```
cd
mkdir I2CTemperature
cd I2CTemperature
```

Now you are in the I2CTemperature directory.

- 2. Before looking at the Python code for reading your temperature, install the library on our Raspberry Pi. You do this by “cloning” the library located at github.com by using the following command in your terminal window:

```
git clone https://github.com/switchdoclabs/SDL_Pi_HDC1080_Python3.git
```

Here git clone clones the git repository located at the address and copies it to your Raspberry Pi. If you enter ls in the terminal window, you will see the following output:

```
pi@RP13-60:~/I2CTemperature $ ls
SDL_PI_HDC1080_Python3
pi@RP13-60:~/I2CTemperature $
```

- 3. Using nano (or your favorite text editor), open up a file called temperatureTest.py and enter the following code:

```
import sys

sys.path.append( '/SDL_PI_HDC1080_Python3' )

import time
import SDL_PI_HDC1080

# Main Program
print ("")
print ("")
print ("Read Temperature and Humidity from HDC1080 using I2C bus ")
print ("")

hdc1080 = SDL_PI_HDC1080.SDL_PI_HDC1080.SDL_PI_HDC1080()

while True:

    print ("-------------------")
    print ("Temperature = %.3f °F" % hdc1080.readTemperature())
    print ("Humidity = %.3f %%" % hdc1080.readHumidity())
    print ("-------------------")

    time.sleep(3.0)
```

## GITHUB, A REPOSITORY FOR GOOD THINGS

GitHub.com is a web-based hosting service for version control using Git, a well-known system for providing source control for software. It is mostly used for computer code. It provides access control and collaboration features such as bug tracking, feature requests, task management, and other services for every project.

As of June 2018, GitHub reports having over 28 million users and 57 million repositories making it the largest host of source code in the world.

In 2018, GitHub was acquired by Microsoft, Inc., which pledged to allow github.com to operate as an independent division. So far, so good.

- 4. Run the code by typing:

```
sudo python3 temperatureTest.py
```

You should see the following output, with new temperature and humidity readings every three seconds:

```
. Read Temperature and Humidity from HDC1000 using I2C bus
----------------------------------------------------------
Temperature = 24.2 C
Humidity = 32.9 %
----------------------------------------------------------
Temperature = 24.2 C
Humidity = 32.9 %
----------------------------------------------------------
Temperature = 24.2 C
Humidity = 32.9 %
```

You are now reading environmental data from an I2C device. Your Raspberry Pi is connected to the real world.

Try this experiment. Blow on the HDC1080 sensor board and watch the humidity go up! You will see something like this:

```
Temperature = 24.2 C
Humidity = 32.9 %
------------------
Temperature = 24.1 C
Humidity = 33.6 %
------------------
Temperature = 24.1 C
Humidity = 33.9 %
------------------
Temperature = 24.1 C
Humidity = 36.3 %
------------------
Temperature = 24.1 C
Humidity = 36.5 %
------------------
```

## Breaking down the program

The first line imports the Python sys library:

```
import sys
```

The next line tells Python to search the SDL_PI_HDC1080_Python3 directory below our current directory so it can find our library:

```
sys.path.append('./SDL_PI_HDC1080_Python3')
```

More imports:

```
import time
import SDL_PI_HDC1080
```

This statement instantiates the hdc1080 object and initializes it:

```
# Main Program
print
print ("**")
```
