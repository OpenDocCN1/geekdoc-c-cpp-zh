+   17. System Tick (SysTick)
+   18. Timer
+   19. UART
+   20. USB Controller
+   21. Watchdog Timer

We will discuss most these peripherals in the following chapters. However, in this section we want to use the GPIO and System Control libraries as an example to illustrate how to use these library functions to access the GPIO Ports to develop our sample project.

As we know, in order to enable GPIO Ports to work properly, each port must be initialized by connecting the system clock to clock and enable the port to work normally. Therefore before we can go to discuss the details about the APIs functions for GPIO Ports, we should have a clear picture about the system clock and GPIO clock gating control API functions provided by this library. These API functions belong to the System Control library functions.

As we discussed in Section 2.6.2.3 in Chapter 2, the TM4C123GH6PM MCU provides a General-Purpose Input and Output (GPIO) module. This module contains six GPIO blocks, and each block is related to an individual GPIO Port (Port A~Port F). Each GPIO Port is programmable or configurable to provide multiple functions to enable the port to handle different tasks. Not all 48 pins (6 GPIO Ports with each port having 8 pins) are configurable or programmable since some pins are not available. Therefore totally the GPIO module supports up to 43 programmable input/output pins, depending on the peripherals being used. Each GPIO pin provides the following capabilities:

+   - Can be configured as an input or an output. On reset, they default to be an input.
+   - In the input mode, each pin can generate interrupts on high level, low level, rising edge, falling edge, or both edges.
+   - In the output mode, each pin can be configured to output 2-mA, 4-mA, or 8-mA drive strength. The 8-mA drive strength configuration has optional slew rate control to limit the rise and fall times of the signal. On reset, they default to 2-mA drive strength.
+   - Optional weak pull-up or pull-down resistors. On reset, they default to a weak pull-up on Sandstorm-class devices, and they default to disabled on all other devices.
+   - Optional open-drain operation. On reset, they default to standard push/pull operation.
+   - Can be configured to be a GPIO or a peripheral pin. On reset, they default to GPIOs.
+   - All pins on all ports have peripheral functions, in which case the pin is only useful as a GPIO pin. In other words, when it is configured for special peripheral function the pin will not do anything useful.

First let's have a closer look at the API functions for System Control drivers.

# 4.5.7.3.1 System Control API Functions

The System Control API functions determine the overall operation of the device. They control the clocking of the device, the set of peripherals that are enabled, and the configuration of the device and its resets, and they provide information about the device.