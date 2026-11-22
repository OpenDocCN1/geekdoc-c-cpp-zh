# 5.2.1 Exception and Interrupt Types

It can be found from Table 5.1 that the NIVC in the Cortex-M4 system can handle up to 240 exceptions and interrupt inputs. However, in most real applications, they do not have so many interrupt or exception sources available.

There are 15 system exceptions in the Cortex-M4 system, and their exception numbers range from 1 to 15. The exceptions with number greater than 15 and above (until up to 240) are considered as interrupts. The smaller the number, the higher the priority level the exception or interrupt has, and this is true for both exceptions and interrupts.

The top three exceptions, Reset, NMI, and Hard Fault, have fixed priority levels with minus numbers to indicate that these exceptions cannot be masked or disabled by using PRIMASK register, and they have the highest priority level and must be handled first if they are coming. Starting from exception 4, the priority levels for all the following exceptions and interrupts can be programmed to the different priority levels based on those exceptions and peripherals applied in your applications. Also these exceptions and interrupts can be masked or disabled by using PRIMASK register in your application programs.

To respond to an exception or an interrupt, a related exception handler (EXH) or a related interrupt service subroutine (ISR) is developed and they are composed of a piece of program codes to process the exception or interrupt.

# 5.2.2 Exceptions and Interrupts Management

All exceptions and interrupts in the Cortex-M4 MCU are handled by the NVIC. In order to manage and control all of those exceptions and interrupts, the NVIC provides a group of programmable registers. Most of these registers are located inside the NVIC and the System Control Block (SCB), and the SCB can be considered as an assistant to the NVIC to help it to control and manage exceptions and interrupts in the Cortex-M4 interrupt system. The special registers inside the ARM® Cortex®-M4 processor, such as PRIMASK, FAULTMASK, and BASEPRI, also provide mask, unmask, and priority level selections for most exceptions and interrupts to support their processing.

Besides NVIC and SCB, the Keil® CMSIS Core also provides a set of registers, definitions, and functions to support the handling and processing of exceptions and interrupts. The CMSIS Core defines a set of different priority levels called enumeration values for exceptions and interrupts with a set of macros or symbolic definitions for related handlers. Table 5.2 lists most popular macros for these exceptions and interrupts. Table 5.3 lists the most popular CMSIS Core functions used to access related special registers to mask, unmask, and set priority levels for selected exceptions and interrupts.

It can be found from Table 5.2 that both exceptions and interrupts are all considered as IRQn, and each IRQ has a different priority levels. The Enumeration (IRQn) and Exception Handler columns defined macros for these IRQn names and handler names, and the users can use these macros to define related exceptions and call related handlers in their program.

The exception numbers and exception handlers for all interrupts are device-dependent and are defined in related device-specified header files in a typedef structure called IRQn, which are provided by the different microcontroller vendors.