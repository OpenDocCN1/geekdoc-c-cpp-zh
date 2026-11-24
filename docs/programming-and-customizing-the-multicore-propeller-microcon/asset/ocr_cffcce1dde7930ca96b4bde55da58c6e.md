# MEASURING POSITION—WHERE AM I?

In order to measure how far your robot has traveled, you’ll need a quadrature encoder. A quadrature encoder is an electromechanical sensor that outputs two pulse signals, which can be analyzed to determine how quickly and in which direction a wheel is moving. The sensor typically consists of a disk covered in black and white stripes and two photo detectors that read the optical pattern coming from the disk. Counting how many black/white transitions are made at a sensor tells us how fast the wheel is turning. For example, if there are 100 black/white lines on the disk, turning the disk by one rotation will produce 100 black/white cycles. The photo detectors are offset by 90 degrees relative to each other; when one sensor is on the middle of a black line, the other will be on the transition from white to black (see Fig. 6-6 for an illustration). By looking at the relative phase of the signals coming from the detectors, we’re able to determine if the wheel is moving forwards or backwards. To balance my DanceBot, I use just one quadrature encoder to measure the position of one of the wheels; this simplifies the control logic. To track where the robot has traveled after it has made turns, you’ll need to use an encoder on each wheel.

Lynxmotion sells Motor Encoder QME-01, which registers 100 cycles per revolution. Since the encoder is mounted to the motor, you’ll get:

```
100 cycles/motor rev · 30 motor rev/wheel rev = 3000 cycles/wheel rev
```

On a 3.6 in diameter wheel, this means you get:

```
3000 cycles/π · 3.6 in = 265 cycles/in
```

This lets us measure both the speed and position of the wheel quite accurately. In the real world, our wheel will slip and suffer from accumulated error as the robot drives over different surfaces like linoleum and carpets, so we can’t actually measure our actual position that accurately. When the wheels are turning at their top speed of 200 revolutions/min, the processor will need to count and process

```
200 RPM * min/60 s · 3000 cycles/revolution = 10,000 cps
```

![](bbox=[0.15, 0.78, 0.7, 0.88])

Figure 6-6 Quadrature encoder with disk and offset detectors.