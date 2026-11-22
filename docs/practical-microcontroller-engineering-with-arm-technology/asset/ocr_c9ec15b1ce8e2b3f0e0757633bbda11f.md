# Table 2.21. Pin distributions and functions in a J4 connector.

| J4 Pin | GPIO | Analog Function | On-Board Function | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | PF2 | - | Blue LED (R11) | - | SSI1Clk | - | - | MFAULT0 | M1PWM6 | - | T1CCP0 | - | - | - | TRD0 | - | - |
| 2 | PF3 | - | Green LED (R12) | - | SSI1Fss | CAN0Tx | - | - | M1PWM7 | - | T1CCP1 | - | - | - | TRCLK | - | - |
| 3 | PB3 | - | - | - | - | E0C0SDA | - | - | - | - | - | T2CCP1 | - | - | - | - | - |
| 4 | PC4 | C1+ | - | U4Rx | U1Rx | - | - | M1PWM6 | - | IDX1 | XTW0CCP0 | U1RTS | - | - | - | - | - |
| 5 | PC5 | C1+ | - | U4Tx | U1Tx | - | - | M1PWM7 | - | PhA1 | WT0CCP1 | U1CTS | - | - | - | - | - |
| 6 | PC6 | C0+ | - | U3Rx | - | - | - | - | - | PhB1 | WT1CCP0 | USB0EPEN | - | - | - | - | - |
| 7 | PC7 | C0- | - | U3Tx | - | - | - | - | - | - | WT1CCP1 | USB0PFLT | - | - | - | - | - |
| 8 | PD6 | - | - | U2Rx | - | - | - | - | - | PhA0 | WT5CCP0 | - | - | - | - | - | - |
| 9 | PD7 | - | - | U2Tx | - | - | - | - | - | PhB0 | WT5CCP1 | XNMI | - | - | - | - | - |
| 10 | PF4 | - | USR_SW1 (R13) | - | - | - | - | - | M1FAULT0 | IDX0 | T2CCP0 | USB0EPEN | - | - | - | - | - |

2. Clocking: The EVB used the main internal clock circuit driven by a 16-MHz crystal (Y2) by default. This clock can be modified by software to program a PLL clock generator to get higher clock frequency.

3. In-Circuit Debug Interface (ICDI): The EVB provides an on-board In-Circuit Debug Interface (ICDI) to enable users to download their program to the flash ROM space in the TM4C123GH6PM MCU and perform the debugging functions for that program. This ICDI only supports the JTAG protocol.

4. Virtual COM Ports: When plugged in to a PC, the device enumerates as a debugger and a virtual COM port. Table 2.23 shows the connections of the COM port and the pins on the MCU.

5. Hibernate Mode: The EVB provides an external 32.768-kHz crystal (Y1) as the clock source for the TM4C123GH6PM Hibernation module clock source to enable MCU to work in the hibernate mode to save power consumptions. The user button 2 (SW2) can be used as a wake signal to wake up the processor to return to the normal run mode.

The Tiva™ C Series LaunchPad™ provides an easy and inexpensive way to develop applications with the TM4C123GH6PM microcontroller. Tiva™ C Series BoosterPacks and

# Table 2.22. GPIO Port F pins and on-board devices.

| GPIO Pin | Pin Function | On-Board Devices |
|---|---|---|
| PF4 | GPIO | User Button 1 (SW1) |
| PF0 | GPIO | User Button 2 (SW2) |
| PF1 | GPIO | RGB LED—Red |
| PF2 | GPIO | RGB LED—Blue |
| PF3 | GPIO | RGB LED—Green |

# Table 2.23. Virtual COM port signals.

| GPIO Pin | Pin Function |
|---|---|
| PA0 | U0Rx |
| PA1 | U0Tx |