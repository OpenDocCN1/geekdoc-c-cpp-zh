will concentrate on most popular serial peripherals used in the TM4C123GH6PM MCU system:

+   - Synchronous Serial Interface (SSI)
+   - Inter-Integrated Circuit (I2C) Interface
+   - Universal Asynchronous Receivers/Transmitters (UARTs)

Some example projects related to those serial peripherals to be developed include:

+   - On-Board LCD Interface Programming Project
+   - On-Board 7 Segment LED Interface Programming Project
+   - Digital-to-Analog Converter Programming Project
+   - I2C Interfacing Programming Project
+   - UART Programming Project

The first three projects are related to SSI interfacing projects.
The timer in the TM4C123GH6PM MCU system is a big topic, and we will discuss this
peripheral in Chapter 9 with general-purpose timers, watchdog timers, and USB. In
Chapter 10 we will concentrate on our discussions on QEI, CAN, and DC motor as well as
Robotics controls, although some peripherals belong to serial devices.

# 8.2 GPIO MODULE ARCHITECTURE AND GPIO PORT CONFIGURATION

We have provided detailed discussions and introductions about the GPIO architecture and
related registers in Section 2.6.3.3 in Chapter 2 and Section 7.2 in Chapter 7. In this part, we
will provide a quick review about the GPIO Ports and pin configurations related to serial
peripherals.

Figure 8.1 shows a functional block diagram for GPIO Ports A~F and all related pins
used in the TM4C123GH6PM MCU system.

It can be found from Figure 8.1 that each pin in each GPIO Port can provide multiple
or alternative functions. The actual function for each pin is determined by the combination
of the GPIO Alternate Function Select Register (GPIOAFSEL) and the
GPIO Port Control Register (GPIO PCTL) together. We have provided detailed
discussions about the combinations of these two registers to determine the function for
each pin in Section 2.6.3.36 in Chapter 2. In this part, we just want to emphasize some
important points to make this issue clear.

It can also be found from Figure 8.1 that all GPIO Ports are involved in serial
peripheral control and interfacing functions, such as SSI0~SSI3, T2CO~T2C3, USB0,
CAN0~CAN1, and UART0~UART7. All of these serial control and interface functions for
those serial peripherals are performed via related GPIO pins, and these GPIO pins can be
easily defined and configured by setting up the GPIOAFSEL and GPIO PCTL registers.

The lowest 8 bits in the GPIOAFSEL register determined whether any pin in any
GPIO Port works as a general GPIO pin or as an alternate function Pin. For these 8 bits,
each bit is mapped to each pin in a selected GPIO Port. If a bit is 0, it means that the
corresponding pin works as a general GPIO pin. Otherwise if a bit is 1, the corresponding