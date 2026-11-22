
will concentrate on most popular serial peripherals used in the TM4C123GH6PM MCU system:

- Synchronous Serial Interface (SSI)
- Inter-Integrated Circuit (I2C) Interface
- Universal Asynchronous Receivers/Transmitters (UARTs)

Some example projects related to those serial peripherals to be developed include:

- On-Board LCD Interface Programming Project
- On-Board 7 Segment LED Interface Programming Project
- Digital-to-Analog Converter Programming Project
- I2C Interfacing Programming Project
- UART Programming Project

The first three projects are related to SSI interfacing projects.
The timer in the TM4C123GH6PM MCU system is a big topic, and we will discuss this peripheral in Chapter 9 with general-purpose timers, watchdog timers, and USB. In Chapter 10 we will concentrate on our discussions on QEI, CAN, and DC motor as well as Robotics controls, although some peripherals belong to serial devices.

## 8.2 GPIO MODULE ARCHITECTURE AND GPIO PORT CONFIGURATION

We have provided detailed discussions and introductions about the GPIO architecture and related registers in Section 2.6.3.3 in Chapter 2 and Section 7.2 in Chapter 7. In this part, we will provide a quick review about the GPIO Ports and pin configurations related to serial peripherals.

Figure 8.1 shows a functional block diagram for GPIO Ports A~F and all related pins used in the TM4C123GH6PM MCU system.

![](img/29c1e26d256d271a32813b5132218e81_583_0.png)

Figure 8.1. GPIO Port and pin configuration.

It can be found from Figure 8.1 that each pin in each GPIO Port can provide multiple or alternative functions. The actual function for each pin is determined by the combination of the GPIO Alternate Function Select Register (GPIOAFSEL) and the GPIO Port Control Register (GPIO_PCTL) together. We have provided detailed discussions about the combinations of these two registers to determine the function for each pin in Section 2.6.3.36 in Chapter 2. In this part, we just want to emphasize some important points to make this issue clear.

It can also be found from Figure 8.1 that all GPIO Ports are involved in serial peripheral control and interfacing functions, such as SSI0~SSI3, T2CCP0~T2CCP3, USB0, CAN0~CAN1, and UART0~UART7. All of these serial control and interface functions for those serial peripherals are performed via related GPIO pins, and these GPIO pins can be easily defined and configured by setting up the GPIOAFSEL and GPIO_PCTL registers.

The lowest 8 bits in the GPIOAFSEL register determined whether any pin in any GPIO Port works as a general GPIO pin or as an alternate function Pin. For these 8 bits, each bit is mapped to each pin in a selected GPIO Port. If a bit is 0, it means that the corresponding pin works as a general GPIO pin. Otherwise if a bit is 1, the corresponding pin works as an alternate function pin. In this case, the actual function the pin supposed to perform is determined by the related 4 bits in the GPIO_PCTL register.

Table 8.1 is a copy of Table 2.6 in Chapter 2 and Figure 2.19 is also redrawn here as Figure 8.2 to make this issue clear.

Refer to Figure 8.2 and Table 8.1: The alternate function for each selected pin can be uniquely determined by the bits 0 and 6 in the GPIOAFSEL register in the GPIO Port A are set to 1. This means that both pins 0 and 6 in the GPIO Port A should work as alternate function pins to connect to the special peripherals to provide special functions. For bit 0 in the GPIOAFSEL register, the alternate function can be determined by the PMC0 (lowest 4 bits) in the GPIO_PCTL register, which is shown in Table 8.1. If PMC0 in the GPIO_PCTL register is 1 (0001), this means that the PA0 should work as a receiving pin for the UART0 (Table 8.1). However, for bit 6 in the GPIOAFSEL register, if the PMC6 (bits 24~27) in the GPIO_PCTL register is 5 (0101), the PA6 pin should work as a M1PWM2 pin to connect to that PWM peripheral to provide a pulse width modulation output.

As we discussed in Section 2.6.3.4 in Chapter 2, each GPIO Port (Ports A~F) contains a set of GPIO Registers and each register can be accessed by using an offset address combining (plus) with a base address.

Table 8.1. GPIO pins and alternate functions.

| IO | Pin | Analog Function | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 14 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| PA0 | 17 | - | U0RX | - | - | - | - | - | - | - | - | CAN1RX | - | - |
| PA1 | 18 | - | U0TX | - | - | - | - | - | - | - | - | CAN1TX | - | - |
| PA2 | 19 | - | - | SSI0CLK | - | - | - | - | - | - | - | - | - | - |
| PA3 | 20 | - | - | SSI0FSS | - | - | - | - | - | - | - | - | - | - |
| PA4 | 21 | - | - | SSI0RX | - | - | - | - | - | - | - | - | - | - |
| PA5 | 22 | - | - | SSI0TX | - | - | - | - | - | - | - | - | - | - |
| PA6 | 23 | - | - | - | I2C1SCL | - | M1PWM2 | - | - | - | - | - | - |
| PA7 | 24 | - | - | - | I2C1SDA | - | M1PWM3 | - | - | - | - | - | - |
| PB0 | 45 | USB0ID | U1RX | - | - | - | - | - | - | T2CCP0 | - | - | - |
| PB1 | 46 | USB0VBUS | U1TX | - | - | - | - | - | - | T2CCP1 | - | - | - |
| PB2 | 47 | - | - | - | I2C0SCL | - | - | - | - | T3CCP0 | - | - | - |
| PB4 | 48 | - | - | - | I2C0SDA | - | - | - | - | T3CCP1 | - | - | - |
| PB8 | 58 | AIN10 | - | SSI2CLK | - | M0PWM2 | - | - | - | T1CCP0 | CAN0RX | - | - |
| PB5 | 57 | AIN11 | - | SSI2FSS | - | M0PWM3 | - | - | - | T1CCP1 | CAN0TX | - | - |
| PB7 | 58 | - | - | SSI2RX | - | M0PWM4 | - | - | - | T1CCP1 | CAN0TX | - | - |
| PB6 | 1 | - | - | SSI2TX | - | M0PWM4 | - | - | - | T0CCP0 | - | - | - |
| PB7 | 0 | - | - | SSI2TX | - | M0PWM4 | - | - | - | T0CCP0 | - | - | - |
| PC0 | 52 | - | TCK SWCLK | - | - | - | M0PWM1 | - | - | - | T4CCP0 | - | - | - |
| PC1 | 51 | - | TMS SWDIO | - | - | - | - | - | - | T4CCP1 | - | - | - |
| PC2 | 50 | - | TDI | - | - | - | - | - | - | T5CCP0 | - | - | - |
| PC3 | 49 | - | TDO SWO | - | - | - | - | - | - | T5CCP1 | - | - | - |
| PC4 | 16 | C1- | U4RX | U1RX | - | M0PWM6 | - | IDX1 | WT0CCP0 | U1RTS | - | - | - |
| PC5 | 15 | C1+ | U4TX | U1TX | - | M0PWM7 | - | PHA1 | WT0CCP1 | U1CTS | - | - | - |
| PC6 | 14 | C0+ | U3RX | - | - | - | - | PHB1 | WT1CCP0 | USB0EPEN | - | - | - |
| PC7 | 13 | C0- | U3TX | - | - | - | - | - | WT1CCP1 | USB0PFLT | - | - | - |
| PD0 | 61 | AIN7 | SSI3CLK | SSI1CLK | I2C3SCL | M0PWM6 | M1PWM0 | - | WT2CCP0 | - | - | - | - |
| PD1 | 62 | AIN6 | SSI3FSS | SSI1FSS | I2C3SDA | M0PWM7 | M1PWM1 | - | WT2CCP1 | - | - | - | - |
| PD2 | 63 | AIN5 | SSI3RX | SSI1RX | - | M0FAULT0 | - | - | WT3CCP0 | USB0EPEN | - | - | - |
| PD3 | 64 | AIN4 | SSI3TX | SSI1TX | - | - | - | IDX0 | WT3CCP1 | USB0PFLT | - | - | - |
| PD4 | 43 | USB0DM | U6RX | - | - | - | - | - | WT4CCP0 | - | - | - | - |
| PD5 | 44 | USB0DP | U6TX | - | - | - | - | - | WT4CCP1 | - | - | - | - |
| PD6 | 53 | - | U2RX | - | - | M0FAULT0 | - | PHA0 | WT5CCP0 | - | - | - | - |
| PD7 | 10 | - | U2TX | - | - | - | - | PHB0 | WT5CCP1 | NMI | - | - | - |
| PE0 | 9 | AIN3 | U7RX | - | - | - | - | - | - | - | - | - | - |
| PE1 | 8 | AIN0 | U7TX | - | - | - | - | - | - | - | - | - | - |
| PE2 | 7 | AIN1 | - | - | - | - | - | - | - | - | - | - | - |
| PE3 | 6 | AIN2 | - | - | - | - | - | - | - | - | - | - | - |
| PE4 | 59 | AIN9 | U5TX | I2C3SCL | M0PWM4 | M0PWM4 | - | - | CAN0RX | - | - | - | - |
| PE5 | 60 | AIN8 | U5TX | I2C3SDA | M0PWM5 | M1PWM3 | - | - | CAN0TX | - | - | - | - |
| PF0 | 42 | - | U1RTS | SSI1RX | CAN0RX | - | M1PWM4 | PHA0 | T0CCP0 | NMI | C1O | - | - |
| PF1 | 29 | - | U1CTS | SSI1TX | - | M1PWM5 | PHB0 | T0CCP1 | - | C1O | TRD1 | - | - |
| PF2 | 30 | - | - | SSI1CLK | - | M0FAULT0 | M1PWM6 | - | T1CCP0 | - | TRD0 | - | - |
| PF3 | 31 | - | - | SSI1FSS | CAN0TX | - | M1PWM7 | - | T1CCP1 | - | TRCLK | - | - |
| PF4 | 5 | - | - | - | - | M0FAULT0 | IDX0 | T2CCP0 | USB0EPEN | - | - | - | - |

In the following sections, we will discuss most popular serial peripherals used in the TM4C123GH6PM MCU system. Because of the page limitation, we move the CAN and QEI peripherals and their interfaces to Chapter 10.

## 8.3 SYNCHRONOUS SERIAL INTERFACE (SSI)

Two terminologies are widely implemented in the serial communication systems: (1) Serial Communication Interface (SCI) and (2) Serial Peripheral Interface (SPI). Generally, the SCI belongs to the asynchronous serial communication interface but SPI belongs to the synchronous serial communication interface. In the TM4C123GH6PM MCU system, the SPI is used to work as a synchronous serial interface.

Like any other serial communication interfaces, both SCI and SPI can use either full-duplex or half-duplex mode to perform the data transfers between terminals and peripherals.

- The full-duplex communication mode uses two data lines (input and output data lines) with one line carrying serial data from peripheral to microcontroller (input) and the other line carrying serial data from microcontroller to peripheral (output).
- The half-duplex communication mode uses only a single data line to transfer data in both directions (input and output) at the different period of time. Obviously, the single data line cannot transfer data in both directions simultaneously. Therefore, the full-duplex mode provides faster data transfer rate because it can transfer data in both directions at the same time with two separate data lines.

The TM4C123GH6PM microcontroller system includes four Synchronous Serial Interface modules (SSI0~SSI3). Each SSI module provides a master or a slave interface for synchronous serial communication with peripheral devices that have either Freescale SPI, MICROWIRE, or Texas Instruments™ synchronous serial interfaces.

The TM4C123GH6PM SSI modules provide the following features:

- Programmable interface operation for Freescale SPI, MICROWIRE, or Texas Instruments™ synchronous serial interfaces
- Master or slave operation
