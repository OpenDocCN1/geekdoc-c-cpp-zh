(7) The idle callback of the QK-nano transitions to the LPM1 mode, which is just one of many low-power sleep modes available in the ultra-low-power MSP430 architecture. In your application, you should adjust the power mode to your particular requirements.

> **NOTE**
> 
> When you apply low-power mode is MSP430, the QK_onIdle() function is actually called only once and the idle loop stops. This is because the MSP430 core keeps the power-control bits in the SR register of the CPU, which gets automatically restored upon interrupt return. So when a power-saving mode is selected, the CPU stops when returning to the idle loop. If you want to perform some processing in the QK-nano idle loop before going to sleep, you need to call __low_power_mode_off_on_exit() in every ISR to clear the power-control bits in the stacked SR register.

# 12.7.4 QP-nano Memory Usage

To give you an idea of the QP-nano memory usage, Tables 12.1 and 12.2 show the memory footprint of the QP-nano components for various settings of the configuration macros. The data for Table 12.1 has been obtained from the IAR compiler for MSP430 v4.10A (the KickStart edition), whereas data for Table 12.2 has been obtained from the IAR compiler for ARM Cortex-M3 v5.11 (also the KickStart edition). In both cases I have selected optimization level High/Size.

The first column of Tables 12.1 and 12.2 lists the configuration macros that are significant for the RAM or ROM usage in QP-nano. I have omitted the QF_ISR_NEST and QF_ISR_KEY_TYPE macros because they have virtually no impact on the code or data sizes shown in the tables (even though defining QF_ISR_KEY_TYPE somewhat increases the stack usage.)

Both MSP430 and Cortex-M3 offer good code density and the IAR compiler generates fantastic machine code for these CPU architectures. (I've seen much worse results for older CPU architectures, such as 8051 or the PIC). Therefore, you should treat the data in Tables 12.1 and 12.2 as minimum memory footprint of QP-nano rather than average results. The intent of Table 12.1 is primarily to give you a general idea for the relative cost of various options rather than to provide you absolutely accurate measurements.