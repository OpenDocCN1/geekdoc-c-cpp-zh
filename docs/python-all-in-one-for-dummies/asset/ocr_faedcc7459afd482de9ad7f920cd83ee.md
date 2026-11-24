> >> SG90 micro servo motor: Try www.ebay.com or Amazon.com. These motors are inexpensive, so you may end up having to buy two or more for under $10.

> >> A package of Grove male jumper patch cables: You want the Grove-4-pin-pin-to-Grove-conversion cables, which are available at https://www.seeedstudio.com/Grove-4-pin-Male-Jumper-to-Grove-4-pin-Conversion-Cable-5-PCs-per-Pack.html.

We describe the Pi2Grove in Chapters 1, 2, and 3 of this minibook.

The SG90 micro servo motor, shown in Figure 4-9, is a small, inexpensive servo motor available from many sources. It can turn about 90 degrees in each direction, for a total of 180 degrees. It has an operating voltage of 3.0V to 7.0V with a current draw of about 40mA (40 milliamps; a milliamp is 1/1000th of an amp of current) at maximum, so the 5V on the Raspberry Pi can easily operate this servo.

![](bbox=[0.25, 0.38, 0.65, 0.67])

FIGURE 4-9 The SG90 micro servo with wires.

Most servo motors, including the SG90, have three control wires:

+   - Yellow: PWM control signal
+   - Red: power (5V, in our case)
+   - Brown: ground