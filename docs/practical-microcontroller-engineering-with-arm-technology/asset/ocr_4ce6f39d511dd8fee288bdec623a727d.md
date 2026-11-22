Next let's take care of the interrupt response with the CMSIS Core functions.

# 5.4.5 Using CMSIS Core Access Functions to Handle GPIO Interrupts

Like the TivaWare™ Peripheral Driver Library, the CMSIS Core also provides a set of interrupt API functions to map to the related NVIC registers to perform interrupt configurations and controls for peripherals used in the TM4C123GH6PM MCU system.

In the previous section we introduced the interrupt API functions provided by the TivaWare™ Peripheral Driver Library. In this section we will discuss another set of interrupt API functions provided by the CMSIS Core.

We have provided a detailed discussion about the CMSIS Core functions used to access NVIC Interrupt Control Registers to perform interrupt configurations and controls for peripherals in Section 5.2.2. Table 5.23 lists the most popular and the most often used CMSIS Core functions used for interrupt controls and configurations in the TM4C123GH6PM MCU system.

It can be found from Table 5.23 that only a limited number of functions are provided by the CMSIS Core, and some other useful functions, such as setting up the priority for a pin, clearing an interrupt for a pin and configuring the interrupt type for a pin, are not provided by this Core package. Therefore we cannot use these pure CMSIS Core functions to build our sample interrupt control project; instead, we need to use a combined set of functions, which include both CMSIS Core functions for NVIC registers and GPIO macros defined for GPIO registers, to develop our sample project to illustrate how to use the CMSIS Core functions defined for NVIC registers to process and handle a GPIO interrupt.

In order to use these CMSIS Core functions for NVIC registers and GPIO structures to access and configure related NVIC and GPIO registers, we first need to have a clear picture about header files we should use in this project.

+   • To use CMSIS Core functions for NVIC registers, we need to use the header file, core_cm4.h, since this header file contains all definitions for NVIC interrupt API functions listed in Table 5.23. This header file is provided by the CMSIS Core Software Package.
+   • To use System Control and GPIO registers with their structure definitions, we need to use the header file, TM4C123GH6PM.h, since this header file provides all structure definitions for System Controls (SYSCCTL_Type) and GPIO Ports (GPIOA_Type). This header file is provided by the TivaWare™ Software Package.

Table 5.23. The most popular CMSIS Core functions used for interrupt controls.

| NVIC Register | CMSIS Core Function | Description |
|---|---|---|
| Interrupt Set Enable Registers | void NVIC_EnableIRQ(IRQn_Type IRQn) | Enable an external interrupt |
| Interrupt Clear Enable Registers | void NVIC_DisableIRQ(IRQn_Type IRQn) | Disable an external interrupt |
| Interrupt Set Pending Registers | void NVIC_SetPendingIRQ(IRQn_Type IRQn) | Set the pending status for an interrupt |
| Interrupt Clear Pending Registers | void NVIC_ClearPendingIRQ(IRQn_Type IRQn) | Clear pending status for an interrupt |
| Interrupt Active Bits Registers | uint32_t NVIC_GetActive(IRQn_Type IRQn) | Get the active status for an interrupt |
| Interrupt Set Priority Registers | void NVIC_SetPriority(IRQn_Type IRQn, uint32_t Priority) | Set the priority for an interrupt |
| Interrupt Get Priority Registers | uint32_t NVIC_GetPriority(IRQn_Type IRQn) | Get the priority for an interrupt |
| Global enable an interrupt | void __enable_irq(void) | Clear PRIMASK to enable all interrupts |
| Global disable an interrupt | void __disable_irq(void) | Set PRIMASK to disable all interrupts |