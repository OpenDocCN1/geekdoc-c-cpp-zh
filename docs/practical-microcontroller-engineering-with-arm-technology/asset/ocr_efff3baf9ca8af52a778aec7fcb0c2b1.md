+   6. QEI—Two Quadrature Encoder Interface modules providing control of two motors at the same time (QEI0 and QEI1)

# Interfaces to External Peripherals

+   1. CAN—Two Controller Area Network 2.0 A/B controllers (CAN0 and CAN1)
+   2. USB—One Universal Serial Bus 2.0 OTG/Host/Device (USB0)
+   3. LCD—One LCD Controller (LCD)
+   4. UART—Eight Universal Asynchronous Receiver/Transmitter (UART0 ~ UART7)
+   5. I2C—Four Inter-Integrated Circuit modules with four transmission speeds
+   6. SSI—Four Synchronous Serial Interface modules (SSI0 ~ SSI3)
+   7. Ethernet—High-Speed Network

As we discussed in Section 2.6.3.3 in Chapter 2, each GPIO Port can be mapped to an I/O block, and each block contains 8 bits or 8 pins. Each bit or each pin can be configured as either input or output pin. Also, with the help of the GPIO Alternate Function Selection register (GPIOAFSEL), each pin can be configured to perform multiple or different functions, which are called alternative functions.

The advantage of using this GPIO1AFSEL register in the GPIO module is that multiple functions can be configured and fulfilled by using a limited number of GPIO Ports and pins. The shortcoming is that this will make the GPIO Port configurations and programming more complicated and difficult.

Most of peripherals, including system, on-chip, and interfaces to the external peripherals listed above, are connected and controlled to the GPIO Ports with related pins. We will divide these peripherals into different groups and discuss them one by one in the following different chapters. In this chapter, we will concentrate on the following peripherals since these peripherals belong to the parallel I/O peripherals:

+   • On-Board Keypads Interface Programming Project
+   • Analog to Digital Converter Programming Project
+   • PWM Controlled DC and Step Motors Programming Project

In Chapter 8 we will discuss SSI, UART, and I2C since these devices belong to series I/O peripherals. The following projects will be built in that chapter since these peripherals are connected to the SSI peripheral interface:

+   • On-Board 7 Segment LED Interface Programming Project
+   • On-Board LCD Interface Programming Project
+   • Digital-to-Analog Converter Programming Project

The timer in the TMC4123G16HPM MCU system is a big topic and we will discuss this peripheral in Chapter 9. The discussion includes six real timers and watchdog timers.

In Chapter 10 we will concentrate on our discussions on QEI, CAN, and DC motors as well as on Robotics controls.

# 7.2 GPIO MODULE ARCHITECTURE AND GPIO PORT CONFIGURATION

We have provided detailed discussions and introductions about the GPIO architecture and related registers in Section 2.6.3.3 in Chapter 2. In this part we will discuss more