structure type and furthermore defined all similar peripherals as the structure pointers. All popular peripherals used in the TMC4C123GH6PM MCU system, including the Watchdog, GPIO Ports, CAN, and UART, are defined as different structure pointers. More important, all exceptions and interrupts used in the TMC4C123GH6PM MCU system are defined as an IRQn_Type, and each interrupt source can be considered as a member of this IRQn_Type.

Some significant differences between this header file and the Register Driver Definition header file tm4c123gh6pm.h are:

+   - The TMC4C123GH6PM.h header file defined a structure enum definition for all Cortex-M4 exception and interrupt sources used in the TMC4C123GH6PM system. All exceptions and interrupts are numbered and covered by an IRQn_Type structure. Each interrupt is defined as an IRQn Type, such as GPIOA_IRQn, UART0_IRQn, CAN0_IRQn, and TIMER0A_IRQn. A complete definition for the IRQn Type can be found in Figure 5.16 in Section 5.4.3.2.

+   - The TMC4C123GH6PM.h header file defined each peripheral with a structure type and structure pointer. After this definition, the users can easily access each register by using the pointer operator to simplify the coding process.

Most times, we will use the Register Driver Definitions header files tm4c123gh6pm.h to build our sample projects. However, we will use the CMSIS Cortex-M4 Peripheral Layer header file TMC4C123GH6PM.h when we build our sample project CMSISInt to illustrate how to use the CMSIS Core functions to configure and handle a GPIO interrupt in Section 5.4.5.

# ## 5.4.1.2 The CMSIS Core Software Package (CMSISCSP)

The CMSIS Core Software Package also provides a set of NVIC macros and NVIC API functions to support users to build and develop projects based on Cortex-M4 MCU since the TMC4C123GH6PM MCU used a Cortex-M4 MCU as its core. Most of these macros and functions are defined to access and configure the NVIC-related registers to assist the interrupt handling and processing in the system. These header files include:

+   - The core_cm4.h defined all CMSIS Core functions used to access related NVIC registers to perform interrupt configurations.

+   - The system_TM4C123.h defined the system initialization function SystemInit() to initialize the TMC4C123GH6PM MCU.

+   - The startup file Startup_TM4C123.s defined all interrupt handlers used in the microcontroller TMC4C123GH6PM MCU system.

Refer to Sections 5.4.3.1 and 5.4.3.3 to get more details about these header files and their implementations in our sample projects to be developed in the following sections. Now let’s start to build our sample project using the Direct Register Access (DRA) method.

# ## 5.4.2 Using DRA Programming Model to Handle GPIO Interrupts

Similar to all other interrupt and exception processing procedure, to accept and handle an interrupt in the TMC4C123GH6PM MCU system using the DRA model, the following operations should be performed: