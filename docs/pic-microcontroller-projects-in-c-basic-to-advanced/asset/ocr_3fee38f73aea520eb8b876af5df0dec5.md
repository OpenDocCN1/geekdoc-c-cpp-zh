example, the motor rotates 100 turns (i.e. 2000 pulses are given), and then it stops. A 3-ms delay is inserted between each pulse to slow down the motor.

The pin connections of the UAG2 motor is as follows:

| Pin | Description |
|---|---|
| 1 | Start of first coil |
| 3 | Middle connection of first coil |
| 5 | End of first coil |
| 2 | Start of second coil |
| 4 | Middle connection of second coil |
| 6 | End of second coil |

# Project PDL

The project PDL is shown in Figure 7.163.

# Project Program

mikroC Pro for PIC

The mikroC Pro for the PIC program listing is given in Figure 7.164 (MIKROC-USTP1.C). The motor is operated in one-phase full-step sequencing mode. At the beginning of the program, the required number of revolutions and the moor step size are defined. Inside the main program array Step stores the sequence of pulses to be sent to the motor in each cycle. PORTB is configured as a digital output. Then, the cycle count is calculated and pulses are sent to the motor inside two *for* loops. The motor rotates 100 revolutions where 2000 pulses are sent to the motor. A 3-ms delay is inserted between each pulse. Therefore, the motor operates for 6 s. The speed of the motor can be calculated to be 1000 revolutions per minute (rpm).

![](bbox=[0.273, 0.703, 0.727, 0.882])

Figure 7.163: Project PDL.