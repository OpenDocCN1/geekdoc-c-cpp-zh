# WHAT IS RGB?

RGB stands for red green blue, and an RGB LED uses three LEDs (red, green and blue) to produce multiple colors. RGB is an additive color model in which each color is added in various ways to reproduce an array of colors. For example, if you want a red color, you turn the red LED to 100% and the green and blue LEDs to 0%. If you want a white color, you turn all three LEDs to 100%. Most of the time, 100% on is represented by 255 and 0% is 0. A light-pink color, for example, is (R=255, G=204, B=229). A good site for choosing RGB colors is https://www.w3schools.com/colors/colors_rgb.asp.

# rainbowCycle()

The rainbowCycle() call starts a rainbow cycle that uses all 12 programmable LEDs and runs through many colors. Although there are only RGB LEDs on each individual unit, the driver creates many different colors by varying the brightness of each LED individually.

```
rainbowCycle(wait_ms = 20, iterations = 3)
```

The wait_ms parameter sets the delay (in milliseconds) between each color change. It defaults to a 20ms delay. The iterations parameter sets the number of full color cycles (each color cycle has 256 different colors) to perform before returning; it defaults to 3 cycles.

# colorWipe()

The colorWipe() function sets all 12 programmable LEDs to the same color or off:

```
colorWipe(color)
```

For example, colorWipe(color(0,0,0)) sets all LEDs to Off. The color parameter specifies the RGB values to be used by using the colorWipe() function. (See the color() function later in this chapter.)

# theaterChaseRainbow()

The theaterChaseRainbow() function starts a 40-second pattern of “chasing LEDs” on all 12 LEDs:

```
theaterChaseRainbow(wait_ms = 50)
```

The wait_ms parameter sets the delay, in milliseconds, between each movement. It defaults to 50 milliseconds.