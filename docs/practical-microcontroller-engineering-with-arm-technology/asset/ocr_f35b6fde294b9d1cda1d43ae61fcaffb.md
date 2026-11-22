# Table 5.15. Popular header files used in TM4C123GH6PM MCU.

| Header Files | Function |
| --- | --- |
| hw_adc.h | Definitions for ADC-related hardware layer |
| hw_can.h | Definitions for CAN-related hardware layer |
| hw_comp.h | Definitions for Analog Comparator-related hardware layer |
| hw_fan.h | Definitions for FAN-related hardware layer |
| hw_gpio.h | Definitions for GPIO-related hardware layer |
| hw_i2c.h | Definitions for I2C-related hardware layer |
| hw_ints.h | Definitions for Interrupt-related hardware layer |
| hw_lcd.h | Definitions for LCD-related hardware layer |
| hw_memmap.h | Definitions of memory maps for peripheral hardware layer |
| hw_nvic.h | Definitions for NVIC related registers |
| hw_ssi | Definitions for Synchronous Serial Interface hardware layer |
| hw_pwm.h | Definitions for PWM-related hardware layer |
| hw_sysctl.h | Definitions for System Control-related hardware layer |
| hw_timer.h | Definitions for Timer-related hardware layer |
| hw_types.h | Definitions for peripheral types |
| hw_uart.h | Definitions for UART-related hardware layer |
| hw_usb.h | Definitions for USB-related hardware layer |
| hw_watchdog.h | Definitions for Watchdog-related hardware layer |
| tm4c123gh6pm.h | Definitions for all registers used in TM4C123GH6PM MCU |

same, but they provide different definitions with different purposes for peripherals and interrupt sources. Therefore let's first have a look at these two header files.

# 5.4.1.1.1 Two Header Files Used in the TM4C123GH6PM MCU System

The TivaWare™ Software package provides two kinds of header files to support the TM4C123GH6PM MCU system:

+   1. The Register Driver Definitions Header File for TM4C123GH6PM. This header file is named tm4c123gh6pm.h.

![](bbox=[0.18, 0.7, 0.9, 0.92])

# Figure 5.9. Relationship among software and hardware components.