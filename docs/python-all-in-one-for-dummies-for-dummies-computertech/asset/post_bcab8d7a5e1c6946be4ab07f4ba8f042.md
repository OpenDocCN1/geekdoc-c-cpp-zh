
```
print ("Read Temperature and Humidity from HDC1080 using I2C bus ")
print ("**")
hdc1080 = SDL_PI_HDC1080.SDL_PI_HDC1080()
```

These statements read the temperature and humidity and print them out to the terminal window. Note: You see that all the complexity of using an I2C device is hidden by use of the HDC1080 library:

```
while True:
   print ("----------")
   print ("Temperature = %3.1f °C " % hdc1080.readTemperature())
   print ("Humidity = %3.1f %% " % hdc1080.readHumidity())
```

Sleep for three seconds and then repeat:

```
print ("----------")
time.sleep(3.0)
```

Now that you have this program, you could add all sorts of things to it, such as turning on a red LED if it gets too hot, or turning on a blue LED if it gets cold.

You could even tweet your temperature and humidity by using the https://python-twitter.readthedocs.io Python library.

## LOOKING AT AN I2C DRIVER

I2C devices have an address (like 0x40 the address of our HDC1080) and they also have registers. You can think of these as numbered pointers for which to write commands and read data. The HDC1080 has eight different registers with different hex addresses, as shown in the figure below.

| Pointer | Name | Reset value | Description |
|---|---|---|---|
| 0x00 | Temperature | 0x0000 | Temperature measurement output |
| 0x01 | Humidity | 0x0000 | Relative Humidity measurement output |
| 0x02 | Configuration | 0x1000 | Configuration of the device |
| 0xFF | Serial ID | device dependent | First 2 bytes of the serial ID of the part |
| 0xFC | Serial ID | device dependent | Mid 2 bytes of the serial ID of the part |
| 0xFD | Serial ID | device dependent | Last 2 bytes of the serial ID of the part |
| 0xFE | Manufacturer ID | 0x5449 | ID of Texas Instruments |
| 0xFF | Device ID | 0x1050 | ID of the device |

An I2C driver basically reads and writes from these addresses to control the HDC1080 and to read the temperature and humidity data. The figure below shows the format of the temperature register located at pointer address 0x000.

| Name | Bits | Description |
|---|---|---|
| TEMPERATURE | [15:0] | Temperature measurement (read only) |
| | [7:0] | Reserved, always 0 (read only) |

From the SDL_Pi_HDC1080 Python library, let’s take a look at the Python code to actually read that I2C register:

```
def readTemperature(self):
    s = (HDC1080_TEMPERATURE_REGISTER) << temp
    s2 = bytearray( s )
    HDC1080_fw.write( s2 )
    time.sleep(0.0625) # From the data sheet

    #read 2 byte temperature data
    data = HDC1080_fr.read(2)

    buf = array.array('B', data)

    # Convert the data
    temp = (buf[0] * 256) + buf[1]
    cTemp = ( temp / 65536.0 ) * 165.0 - 40
    return cTemp
```

This looks a lot more intimidating than it actually is. Breaking it down, we first define the function:

```
def readTemperature(self):
```

Then we format the pointer address (0x00 in this case) into a byte array:

```
s = (HDC1080_TEMPERATURE_REGISTER) << temp
s2 = bytearray( s )
```

We set up the read from the pointer register:

```
HDC1080_fw.write( s2 )
```

We delays 6.24ms, as required by the data sheet:

```
time.sleep(0.0625) # From the data sheet
```

We read two bytes:

```
read 2 byte temperature data
data = HDC1080_fr.read(2)
```

And place the two bytes into a byte array:

```
buf = array.array('B', data)
```

Then we convert the data bytes using the formula in the data sheet:

```
# Convert the data
temp = (buf[0] * 256) + buf[1]
cTemp = (temp / 65536.0) * 165.0 - 40
```

And send the temperature back to the calling program:

```
return cTemp
```

There are many different low-level drivers and programs out there to read and write from I2C devices on the Raspberry Pi. This is an example of one of the most common methods. Other methods include Adafruit_I2C, SMBUS, PyComms, Quick2Wire, and others. We typically use the SMBUS library, but once in a while you will run into a device that requires some non-SMBUS functionality to get it to work.

## A Fun Experiment for Measuring Oxygen and a Flame

In this more complex experiment, we take an Grove oxygen sensor and place it under a more or less sealed glass jar with a lit candle. The idea is to measure the oxygen in the glass jar and watch the level go down as the candle consumes the oxygen. After a quick search on the Internet, we expect it to drop about 30 percent before the flame is extinguished. That would be from 21 percent oxygen to about 14.7 percent oxygen.

We are storing the information in a CSV file (comma delimited file) to graph later by using MatPlotLib. You could also easily read this data into an Excel spreadsheet and graph it using Excel.

![](img/dcee1ad8be3cf272156328b546ca6285_535_0.png)

MatPlotLib is a Python library for making publication quality plots using methods similar to MATLAB. You can output formats such as PDF, Postscript, SVG, and PNG.

Then we lit the candle and watched the data on the browser window connected to the Raspberry Pi.

What we need to do this experiment:

- Analog-to-digital converter: This converts the analog output of the oxygen sensor to digital data for the Raspberry Pi.
- Grove oxygen sensor: This sensor measures the percentage of oxygen in the air and converts it to an analog value (0 – 5V).
- A candle: The candle will consume the oxygen in the bowl. You can use any candle as long as it fit under the bowl.
- A large glass bowl: The bowl will cover and seal the candle to measure the oxygen.

## Analog-to-digital converters (ADC)

An analog-to-digital converter takes an analog signal (see the difference between an analog and digital signal in Chapter 2 of this minibook) and converts it to a digital signal (16 bits, in this case) for a computer to read.

When you have the digital number in the computer, you can scale it back to volts by multiplying it by (5.0/65535.0) to produce a floating point number representing volts.

No question about it. The lack of an analog-to-digital converter is a real knock on the Raspberry Pi.

The Grove analog-to-digital converter we use in this experiment is a Grove four-channel, 16-bit analog-to-digital converter available on store.switchdoc.com and also on Amazon.com. (See Figure 3-5.)

There are other Grove ADC modules available from Seedstudio.com, but we wanted to use a 16-bit ADC converter for greater accuracy and the fact it has four channels instead of just one channel.

![](img/dcee1ad8be3cf272156328b546ca6285_536_0.png)

FIGURE 3-5: The Grove four-channel, 16-bit ADC.

## The Grove oxygen sensor

The Grove gas sensor (O₂) is a sensor to test the oxygen concentration in the air. (See Figure 3-6.) It detects the current oxygen concentration and outputs voltage values proportional to the concentration of oxygen. You can interpret these numbers by referring to the oxygen concentration linear characteristic graph.

This sensor value only reflects the approximate trend of oxygen gas concentration in a permissible error range, it does not represent the exact oxygen gas concentration. The detection of certain components in the air usually requires a more precise and costly instrument, which cannot be done with a single gas sensor. This sensor also requires about a 30-minute warm-up time.

![](img/dcee1ad8be3cf272156328b546ca6285_536_1.png)

FIGURE 3-6: The Grove oxygen sensor.

## Hooking up the oxygen experiment

By now, you have quite a bit of experience hooking up Grove devices to the Raspberry Pi. Follow these steps to set up the oxygen sensor:

- 1. Disconnect the power from the Raspberry Pi.
- 2. Plug a Grove cable into the Grove oxygen sensor and then into the Grove connector marked A1 on the Grove four-channel, 16-bit ADC board.
- 3. Plug another Grove cable into the Grove connector marked I2C on the Grove four-channel, 16-bit ADC board. Plug the other end of that Grove cable into one of the connectors marked I2C on the Pi2Grover board plugged into the Raspberry Pi. (See Figure 3-7.)
- 4. Apply the power to the Raspberry Pi.

![](img/dcee1ad8be3cf272156328b546ca6285_537_0.png)

FIGURE 3-7: The complete Raspberry Pi/ ADC/oxygen sensor hookup.

- 5. Run the command i2cdetect -y 1 inside a terminal window. You should see this output:

```
  0 1 2 3 4 5 6 7 8 9 a b c d e f
60: - - - - - - - - - - - - - - - -
10: - - - - - - - - - - - - - - - -
```
