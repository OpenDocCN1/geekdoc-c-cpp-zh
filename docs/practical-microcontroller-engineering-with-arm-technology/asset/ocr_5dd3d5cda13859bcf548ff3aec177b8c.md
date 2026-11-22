![](bbox=[0.1, 0.09, 0.45, 0.35])

Figure 10.32. The block diagram of the encoder calibration program.

+   2. Motor external 12 V DC power connection via connectors 1 and 2 on the T3 connector in the EduBASE ARM™ Trainer to provide the external power supply to the motor.
+   3. Jumper connection by connecting pins 1 and 2 on the J4 connector in the EduBASE ARM™ Trainer to enable the motor to use the external power supply.
+   4. Two encoder phases connections via PhA (White wire) and PhB (Green wire) phase outputs in the Mitsumi 448 PPR DC motor to PD6 and PD7 pins on the J4 connector in the TM4C123GXL EVB since we used PhA0 and PhB0 as two-phase inputs for this project. Refer to Table 10.16 to get the related GPIO pins corresponding to these phases.
+   5. Encoder power supply connections via Vcc (Red wire) and GND (Black wire) on the Mitsumi 448 PPR DC motor to 5V and GND pins on the J3 connector in the TM4C123GXL EVB.

The finished hardware connection should be matched to the one that is shown in Figure 10.31. Figure 10.32 shows the block diagram of this user program.

Before we can start building this user program to calibrate the encoder, we should have a clear picture about the relationships between the motor rotating speed, the encoder output phases, and the maximum pulse load value for the QEI velocity timer.

The Mitsumi 448 PPR DC motor has an optical rotary encoder including a 448-line/pulse speed disk, which means that 448 pulses for both PhA and PhB are output for each revolution of the motor rotating. The relationship between the motor rotating speed (rpm), the system clock frequency (clock), the output pulses per revolution (ppr), and the maximum load pulse value for the QEI velocity timer (LOAD) are

```
rpm = (clock × 2 * VELDIV) × SPEED × 60) + (LOAD × ppr × edges)
```

where the parameter edges is 2 or 4, based on the capture mode bit in the QEI Control (QEICTL) register (2 for CAPMODE clear and 4 for CAPMODE set). The VELDIV is the bit field in the QEICTL register to determine the velocity predivider's value.

In this project, we select and set up the following parameters for this encoder calibration:

+   1. The rotating speed of the Mitsumi 448 PPR DC motor is 8700 revolutions per minute. This result in rpm=8700.