Now let's connect the wires and make a servo motor rock!

+   1. Shut down your Raspberry Pi and remove power.

+   2. Plug the Grove patch cable into your SB90 servo motor following this wire chart in Table 4-1. (See Figure 4-11.)

# TABLE 4-1

# Servo Motor to Patch Cable Wiring

| SG90 Servo | Grove Patch Cable | Function |
|---|---|---|
| Yellow Wire | Yellow Wire | PWM Signal |
| Red Wire | Red Wire | Power |
| Brown Wire | Black wire | Ground |

![](bbox=[0.25, 0.37, 0.77, 0.6])

FIGURE 4-11: Servo motor correctly wired to patch cable.

> WARNING
> Check your wiring carefully. You can damage your Pi and motor if you reverse these wires.

+   3. Plug the end of the Grove cable in the Pi2Grover Grove connector marked D4/D5.

+   4. Put a piece of electrical tape or blue tape over the white exposed pin on the Grove patch cable to keep it from shorting anything out. Also put one of the supplied rocker arms on the servo motor gear so we can see more easily its range of motion. (See Figure 4-12.)

Now let's look at the Python software.