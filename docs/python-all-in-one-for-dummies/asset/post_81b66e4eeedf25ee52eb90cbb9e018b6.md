
Then we convert the data bytes using the formula in the data sheet:

```
# Convert the data
temp = (buf[0] * 256) + buf[1]
cTemp = (temp / 65536.0 ) * 165.0 - 40
```

And send the temperature back to the calling program:

```
return cTemp
```

You can find many low-level drivers and programs that read from and write to I2C devices on the Raspberry Pi. This driver is one of the most common. Other drivers include Adafruit_I2C, SMBUS, PyComms, and Quick2Wire. You'll typically use the SMBUS library, but once in a while you'll run into a device that requires some non-SMBUS functionality.

## Measuring Oxygen and a Flame

The next experiment is more complex than previous ones in this chapter. You'll take a Grove oxygen sensor and place it under a partially sealed glass jar with a lit candle, and then measure the oxygen in the glass jar and watch the level go down as the candle consumes the oxygen. A quick web search reveals that the oxygen should drop about 30 percent before the flame is extinguished, from 21 percent oxygen to about 14.7 percent oxygen. You can watch the data on the browser window running on the Raspberry Pi.

We store the information in a CSV file (comma-delimited file), which we will graph later using Excel.

You need the following to do this experiment:

- Analog-to-digital converter: Converts the analog output of the oxygen sensor to digital data for the Raspberry Pi.
- Grove oxygen sensor: Measures the percentage of oxygen in the air and converts it to an analog value (0V-5V).
- Candle: Consumes the oxygen in the bowl. You can use any candle as long as it fits under the bowl.
- Large glass bowl: Covers and seals the candle so that you can measure the oxygen.

## Analog-to-digital converters (ADC)

An analog-to-digital converter takes an analog signal and converts it to a digital signal (16 bits, in this case) for a computer to read. (See the difference between analog and digital signals in Chapter 2 of this minibook.)

When you have the digital number in the computer, you can convert it back to volts by multiplying the digital number by 5.0/32768.0 to produce a floating-point number representing volts. 32768 is 2 raised to the 15th power, representing 15 bits, with the 16th bit representing the sign. These numbers come from the fact that we’re using a 16-bit ADC and it is operating at 5.0V, so 5.0V is broken up into 32768 tiny pieces.

The Grove analog-to-digital converter we use in this experiment, shown in Figure 3-5, is a Grove four-channel, 16-bit analog-to-digital converter available at https://tindie.com (www.tindie.com/products/31863/). Other Grove ADC modules are available, but we wanted to use a 16-bit ADC converter for greater accuracy.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_535_0.png)

FIGURE 3-5: The Grove four-channel, 16-bit ADC.

### The Grove oxygen sensor

The Grove gas sensor (O₂), shown in Figure 3-6, tests the oxygen concentration in the air. It detects the current oxygen concentration and outputs voltage values proportional to the concentration of oxygen. This would be a fun sensor to use in a greenhouse. What? Another project?

You can buy the Grove oxygen sensor for about $40 at www.seedstudio.com/Grove-Oxygen-Sensor-MIX8410-p-4697.html or on mouser.com (search for grove oxygen sensor).

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_536_0.png)

FIGURE 3-6: The Grove oxygen sensor.

The sensor value reflects only the approximate trend of oxygen gas concentration in a permissible error range. The Grove gas sensor requires about a 30-minute warm-up. Reading a more exact amount of oxygen would require a more precise and costly instrument.

## Hooking up the oxygen experiment

By now, you have quite a bit of experience hooking up Grove devices to the Raspberry Pi. Follow these steps to set up the oxygen sensor:

- 1. Shut down your Raspberry Pi by typing sudo halt on the command line (or by choosing Shutdown from the GUI menu). Then, when the yellow LED has stopped blinking, unplug the power from your Raspberry Pi.
- 2. Plug one end of a Grove cable into the Grove oxygen sensor, and plug the other end into the Grove connector marked A1 on the Grove four-channel, 16-bit ADC board.
- 3. Plug another Grove cable into the Grove connector marked I2C on the Grove four-channel, 16-bit ADC board. Plug the other end of the Grove cable into one of the connectors marked I2C on the Pi2Grover board plugged into the Raspberry Pi, as shown in Figure 3-7.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_537_0.png)

FIGURE 3-7: The complete Raspberry Pi / ADC/Oxygen sensor hookup.

- 4. Apply power to the Raspberry Pi.
- 5. Run the command i2cdetect –y 1 in a Terminal pane.

You should see this output:

```
     0 1 2 3 4 5 6 7 8 9 a b c d e f
00: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- 48 -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
```

Address 0x48 is the Grove four-channel, 16-bit ADC board. If you don’t see this output, go back and check your wiring.

Now you can test the setup by running a simple Python program. First make a new directory for the program:

```
cd
mkdir oxygenProject
```

```
cd oxygenProject
git clone https://github.com/switchdoclabs/SDL_Pi_Grove4Ch16BitADC
```

Then use nano to enter the following code into a file called senseOxygen.py in your Terminal pane:

```
import time, sys

sys.path.append('./SDL_Pi_Grove4Ch16BitADC/SDL_Adafruit_ADS1x15')

import SDL_ADS1x15.ADS1x15

ADS1115 = 0x01 # 16-bit ADC

# Select the gain
gain = 6144 # +/- 6.144V

# Select the sample rate
sps = 250 # 250 samples per second

# Initialize the ADC using the default mode (use default I2C address)
adc = SDL_ADS1x15.ADS1x15(0x1, ic=ADS1115)
dataFile = open("oxygenData.csv", "w")

totalSeconds = 0
while (1):
    # Read oxygen channel in single-ended mode using the settings above
    print ("__________")
    voltsCh1 = adc.readADCSingleEnded(1, gain, sps) / 1000
    rawCh1 = adc.readRaw(1, gain, sps)

    # O2 Sensor
    sensorVoltage = voltsCh1 * (5.0/6.144)
    AMP = 121
    K_O2 = 7.43
    sensorVoltage = sensorVoltage / AMP*10000.0
    Value_O2 = sensorVoltage / K_O2 - 1.05

    print ("Channel 1 =%.6fV raw=0x%X O2 Percent=%.2f %% (voltsCh1,
    rawCh1, Value_O2))
    print ("__________")

    dataFile.write("%d,%.2f\n" % (totalSeconds, Value_O2))
    totalSeconds = totalSeconds + 1
    dataFile.flush()
    time.sleep(1.0)
```

When you have finished using the oxygen sensor, make sure you put it back in the included capped container and seal the top. Otherwise, humidity will destroy the sensor over time. (We've destroyed these sensors in the past by leaving them unsealed.)

When we ran the program, we got the following results:

```
-------
Channel 1 = 2.436375V raw=0x32C2 O2 Percent: 22.05
-------
Channel 1 = 2.436375V raw=0x32C2 O2 Percent: 22.05
-------
Channel 1 = 2.436375V raw=0x32C2 O2 Percent: 22.05
-------
Channel 1 = 2.436375V raw=0x32C2 O2 Percent: 22.05
-------
Channel 1 = 2.436167V raw=0x32C1 O2 Percent: 22.05
```

## Breaking down the code

This section examines the code for the oxygen experiment in the previous section. In these statements, we set the parameters for the ADC module:

```
import time, sys
sys.path.append( './SDL_Pi_Grove4Ch16BitADC/SDL_Adafruit_ADS1x15' )
import SDL_Adafruit_ADS1x15
```

First we have the initial python library imports and the special import for the ADC library. Notice that the path goes to the subdirectory in your project directory.

```
ADS1115 = 0x01    # 16-bit ADC
# Select the gain
gain = 6144   # +/- 6.144V
# Select the sample rate
sps = 256   # 250 samples per second
```
