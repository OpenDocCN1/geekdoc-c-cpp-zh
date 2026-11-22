
values are set to 1 s, the corresponding external Phase A (PhAn) and Phase B (PhBn) are inverted and swapped, respectively.

One point to be noted is the VELDIV bit field in this register. The value in this bit field is used to perform a predivider function for the input quadrature pulses before it can be loaded into the QEICOUNT register. The main purpose of this predivider is to extend and enlarge the counting range for the input quadrature pulses.

Another important bit in this register is CAPMODE bit. As we discussed in Section 10.3.2, a 2x resolution can be obtained by only capture the rising and falling edges of the Phase A signal when this CAPMODE is cleared to 0. However, a 4x resolution can be obtained if both Phase A and Phase B is rising and falling edges are captured or counted when this CAPMODE bit is set to 1. A point to be noted for this bit is that when SIGMODE bit is set to 1, the setting of the CAPMODE bit and its function is ignored since the Phase A and Phase B will be working as different roles for that setting. This means that when SIGMODE bit is cleared to 0, the internal PhA and PhB signals work together to provide quadrature phase signals as a normal rotary increment encoder did. However, when this STGMODE bit is set to 1, the internal PhA input operates and provides the clock (CLK) step signal and the internal PhB input operates and provides the direction (DIR) signal for the detected motor. In this way, we do not need to set up any additional hardware component and circuit to interpret and convert quadrature signals to the position clock steps and direction signal for the detecting motor.

The QEI Status Register (QEISTAT) is used to check and monitor the running status of the QEI modules. This is a 32-bit register but only the lowest two bits, bits 1 and 0, are used to provide the encoder running information and status.

The bit 1, or the DIRECTION bit in this register, provides the rotation direction of the encoder; a value of 0 indicates that the encoder is rotating in a forward (clockwise) direction, and a value 1 indicates that the encoder is rotating in a reverse (counter clockwise) direction.

The bit 0, or the ERROR bit in this register, provides the running status of the QEI module. A value of 0 means that no error has been detected. But a value of 1 indicates that an error has been detected for the QEI module.

The RCCGQE0 is a 32-bit register but only the lowest two bits, bits 1 (R1) and 0 (R0), are used to enable and clock the QEI modules. If the R1 bit is set, the QEI module 1 is enabled and clocked. Similarly, if the R0 bit is set, the QEI module 0 is enabled and clocked.

### 10.3.5.2 QEI Position Control Registers

Two registers are included in this group: QEI Position Register (QEIPOS) and QEI Maximum Position Register (QEIMAXPOS).

The QEIPOS is a 32-bit register and it contains the current value of the position integrator or position accumulator. The value can be updated by the status of the QEI phase inputs and can be set to a specific value by writing to it.

The QEIMAXPOS is also a 32-bit register containing the maximum value of the position integrator. When moving forward, the position register QEIPOS resets to zero when it increments past this value. When moving in reverse, the position register QEIPOS resets to this value when it decrements to zero.

### 10.3.5.3 QEI Velocity Control Registers

Four registers are covered in this group and they are:

- QEI Timer Load Register (QEILOAD)
- QEI Timer Register (QEITIME)
- QEI Velocity Counter Register (QEICOUNT)
- QEI Velocity or Speed Register (QEISPEED)

All of these registers are 32-bit registers and are used to store related encoder speed information.

The QEILOAD register contains the loaded value for the velocity timer. Because this value is loaded into the timer in terms of the clock cycle after the timer is zero, this value should be one less than the number of clocks in the desired period. For example, to have 2000 decimal clocks per timer period, this register should contain 1999 decimal.

The QEITIME register contains the current numbers or counts of the clock cycles in this velocity timer. The total counts in the QEICOUNT register will be divided by this numbers of clock cycle to get an estimated encoder speed value.

The QEICOUNT register contains the current running counts of velocity pulses for the current time period stored in the QEITIME register. Because this count is a running total, the time period to which it applies cannot be known accurately, which means that a reading of this register does not necessarily correspond to the time returned by the QEITIME register because there is a small window of time between the two reads and during which either value may have changed. The QEISPEED register should be used to determine the actual encoder velocity. Thus, this register only provides velocity-related information.

The QEISPEED register contains the most recently measured velocity of the quadrature encoder. This value corresponds to the number of velocity pulses (QEICOUNT) counted in the previous velocity timer period (QEITIME).

### 10.3.5.4 QEI Interrupt Processing Registers

Three registers are included in this group and they are:

- QEI Interrupt Enable Register (QEIINTEN)
- QEI Raw Interrupt Status Register (QEIRIS)
- QEI Interrupt Status and Clear Register (QEIISC)

All of these three registers are 32-bit registers but only the lowest 4 bits, bits 3 – 0, are used to configure, set up and clear four related QEI module operational interrupts:

- Phase Error Interrupt
- Direction Change Interrupt
- Timer Expires Interrupt
- Index Pulse Detected Interrupt

Figure 10.28 shows the bit fields for these registers.

| Register | 31–4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|
| QEI Interrupt Enable Register (QEIINTEN) | Reserved Bits | INTERROR | INTDIR | INTTIMER | INTINDEX |
| QEI Raw Interrupt Status Register (QEIRIS) | Reserved Bits | INTERROR | INTDIR | INTTIMER | INTINDEX |
| QEI Interrupt Status and Clear Register (QEIISC) | Reserved Bits | INTERROR | INTDIR | INTTIMER | INTINDEX |

Figure 10.28. QEI interrupt processing registers.

If any of the lowest four bits on these registers is set to 1, which means that the selected interrupt is enabled for the QEIINTEN register, and the corresponding interrupt is generated for the QEIRIS register, and the related interrupt can be cleared for the QEIISC register.

Otherwise if any bit on these lowest four bits is 0, this means that the selected interrupt is disabled for the QEIINTEN register, and the corresponding interrupt is not generated for the QEIRIS register, and the related interrupt has not been cleared for the QEIISC register if that interrupt has occurred.

### 10.3.6 The QEI Interfacing Signals and Related GPIO Pins

Table 10.16 shows the QEI module external signals and related GPIO pin distributions. Like other peripheral devices, the QEI signals are alternate functions for some related GPIO signals on the associated GPIO pins. The column in the Table 10.16 listed GPIO Pin lists the possible GPIO pin placements for these QEI signals. The AFSEL bits in the GPIOAFSEL register should be set to choose the QEI function. The number in parentheses is the encoding that must be programmed into the PMCx field in the GPIOPCTL register to assign the QEI signal to the specified GPIO port pin.

### 10.3.7 The QEI Initialization and Configuration Process

Before the rotary encoder can be used in any application, the QEI module should be selected and initialized to make it ready to measure the desired motor rotating position and

Table 10.16. QEI external control signals and GPIO pin distributions.

| QEI Pin | GPIO Pin | Pin Type | Buffer Type | Pin Function |
|---|---|---|---|---|
| IDX0 | PF4 (6) PD3 (6) | I | TTL | QEI Module 0 Index. |
| IDX1 | PC4 (6) | I | TTL | QEI Module 1 Index. |
| PhA0 | PF0 (6) PD6 (6) | I | TTL | QEI Module 0 Phase A. |
| PhA1 | PC5 (6) | I | TTL | QEI Module 1 Phase A. |
| PhB0 | PD7 (6) PF1 (6) | I | TTL | QEI Module 0 Phase B. |
| PhB1 | PC6 (6) | I | TTL | QEI Module 1 Phase B. |
