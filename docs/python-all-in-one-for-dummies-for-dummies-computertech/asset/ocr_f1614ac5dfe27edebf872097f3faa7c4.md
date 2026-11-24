![](bbox=[0.25, 0.06, 0.75, 0.35])

FIGURE 2-5: A single RGB LED.

# # Pixel RGB programmable LEDs

There are 12 programmable RGB LEDs on the robot, two sets of three on the bottom of the robot and two sets of three pointing to the rear. (See Figure 2–6.) These 12 LEDs are connected in serial like Christmas lights. And like some Christmas lights, if one goes out, then all the rest of the string goes too. That is because they are controlled by a single serial data stream that is sent through all the lights by the Raspberry Pi. This serial stream is very precisely timed, which requires some pretty special software on the Raspberry Pi to make it work.

The Pixel string uses a single GPIO pin coming from the Raspberry Pi:

```
print (
print ("----------------")
print ("12 RGB Pixel LED Test - On ")
print ("----------------")
rainbowCycle(strip, wait_ms=20, iterations=3)
```

This command cycles a rainbow of colors around all 12 LEDs on the back and bottom of the robot. The driver for these RGB Pixels is very complicated, but we’ll provide code to easily control the LEDs and we’ll give you some examples of how to use them for other purposes. We really do love these LEDs and use them in many projects.