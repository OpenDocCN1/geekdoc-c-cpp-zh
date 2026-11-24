our projects from the last chapter), which gives us control over two motors, their individual direction and their individual speed. Pretty cool.

Here is the parts list:

+   >> Pi2Grover Grove interface board: Try store.switchdoc.com or Amazon.com.
+   >> Grove I2C motor drive: Available at www.seeedstudio.com or Amazon.com (comes with a Grove cable).
+   >> Two small DC motors: Try https://www.adafruit.com/product/711 or Amazon.com.

For more on the Pi2Grover board, refer to Chapters 1–3 of this minibook. Let's spend some time on the Grove I2C motor drive because it has a rather unique way of doing things.

# Grove I2C motor drive

The Grove I2C motor drive (see Figure 4-3) is capable of driving two motors at the same time, all controlled by our old friend, the I2C bus from the Raspberry Pi.

![](bbox=[0.222, 0.482, 0.733, 0.778])

FIGURE 4-3: The Grove I2C motor drive.

It can drive up to 2A for each motor, but we are using motors a lot smaller than that. It can optionally handle 6V to 15V motors, but again, we are using small motors, so we will just use the Raspberry Pi power supply. If you are using bigger motors or want to use an external power supply, this board can do that for you.