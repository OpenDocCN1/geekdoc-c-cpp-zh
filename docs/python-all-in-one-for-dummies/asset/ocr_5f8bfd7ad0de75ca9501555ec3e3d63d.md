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

# Measuring Oxygen and a Flame

The next experiment is more complex than previous ones in this chapter. You'll take a Grove oxygen sensor and place it under a partially sealed glass jar with a lit candle, and then measure the oxygen in the glass jar and watch the level go down as the candle consumes the oxygen. A quick web search reveals that the oxygen should drop about 30 percent before the flame is extinguished, from 21 percent oxygen to about 14.7 percent oxygen. You can watch the data on the browser window running on the Raspberry Pi.

We store the information in a CSV file (comma-delimited file), which we will graph later using Excel.

You need to the following to do this experiment:

+   >> Analog-to-digital converter: Converts the analog output of the oxygen sensor to digital data for the Raspberry Pi.
+   >> Grove oxygen sensor: Measures the percentage of oxygen in the air and converts it to an analog value (0V-5V).
+   >> Candle: Consumes the oxygen in the bowl. You can use any candle as long as it fits under the bowl.
+   >> Large glass bowl: Covers and seals the candle so that you can measure the oxygen.