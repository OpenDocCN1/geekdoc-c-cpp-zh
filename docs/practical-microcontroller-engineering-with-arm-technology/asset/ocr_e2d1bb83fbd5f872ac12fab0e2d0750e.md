# Table 2.9. Reset source and bit number in RESC.

| Bit Number | Reset Source | Bit Value |
| :--- | :--- | :--- |
| 16 | MOSC Failure (MOSCFAIL) | 1—Occurred, 0—Inactive |
| 5 | Watchdog Timer 1 (WDT1) | 1—Occurred, 0—Inactive |
| 4 | Software Reset (SW) | 1—Occurred, 0—Inactive |
| 3 | Watchdog Timer 0 (WDT0) | 1—Occurred, 0—Inactive |
| 2 | Brown-Out Detection Reset (BOR) | 1—Occurred, 0—Inactive |
| 1 | Power-On Reset (POR) | 1—Occurred, 0—Inactive |
| 0 | External Reset (EXT) | 1—Occurred, 0—Inactive |

+   3. The Brown-Out Detection Reset (BOR)
+   4. The Software Reset
+   5. The Watchdog Timer Reset
+   6. The MOSC Failure Reset

Except for the power-on reset, all other resets belong to error-triggered resets because of something wrong in the system, including the microcontroller core or other devices. If an error-triggering reset occurred, the reset source can be identified and recorded in the Reset Cause (RESC) Register. Although the RESC is a 32-bit register, only seven bits are used in that register to record the reset source, one bit for one reset source. Table 2.9 shows the relationship between each bit and each related reset source. A value of 1 in a certain bit indicated that the corresponding reset has occurred.

After a reset occurred, the user can direct the microcontroller core to execute the Boot Loader stored in the Internal ROM space or the user's application in the Flash ROM memory by using any GPIO signal as configured in the Boot Configuration (BOOTCFG) Register.

Almost all resets will trigger the microcontroller core to perform similar jobs in the following sequence:

+   1. Waiting for the reset to be exited or released.
+   2. Load PC and SP registers with the initial programmer count and initial stack pointer, and begin to execute the instruction starting from the current PC's content.

# 2.6.4.2.1 The Power-On Reset

After the system is power-on, a system Power-On Reset (POR) is generated. An internal POR circuit will monitor the power supply voltage (VDD) and generates a reset signal to all the internal logic including JTAG when the power supply ramp reaches a threshold value (VDD_POR). The POK means Power-OK (POK). The internal POR is only active on the initial power-up of the microcontroller or when the microcontroller wakes from hibernation mode.

Regularly, the microcontroller must be operating within the specified operating voltage ranges, such as 2.7–2.9 V, when the on-chip power-on reset pulse is complete. For applications that require the use of an external reset signal to hold the microcontroller in reset longer than the internal POR, the external reset source, RST input, can be used.

The internal POR monitor circuit is used to keep the analog circuitry in reset until the voltage supply for analog circuits (VDDA) has reached the correct range for the analog