program until the PWM module 1 is fully enabled. We did not discuss this register in this section since it is not always to be used in most projects.

+   7. The GPIO Ports B and F are enabled and clocked in line 16.

+   8. Similarly in line 17, the GPIO Peripheral Ready (PRGPIO) register is used with another while ( ) loop to monitor and wait the GPIO Ports B and F are fully enabled and ready to be used. The lowest 6 bits on this register are used to check and confirm whether each GPIO Port is ready with bit 0 for Port A, bit 1 for Port B, and bit 5 for Port F. If a bit is set to 1, which means that the corresponding Port is ready. A 0x22 (00100010) mask is used to AND with this register to check both Ports B and F to make sure that they are ready.

+   9. The RCC register is initialized to use SYSPWM DIV and PWM DIV bit fields to divide the system clock (40 MHz) by 2 to get a 20 MHz clock to drive the PWM module in line 18.

+   10. To make our project more robust, the PWM module 1 is re-enabled again by using the Run Mode Clock Gating Control Register 0 (RCGC0) in line 19. Setting up bit 20 (PWM0) on this register is to enable the PWM module since both PWM modules share the same clock source.

+   11. The codes in lines 20~22 are used to configure and set up the GPIO Commit Register (GPIOCR) to make sure that all modifications on GPIO Alternate Function Select (GPIOAFSEL) register and GPIO Port Control (GPIO PCTL) register for Port F are committed in time. In order to set up the GPIO CR, it must be unlocked first by assigning a value of 0x4C4F434B to the GPIOLOCK register since generally the GPIO CR is locked by the GPIOLOCK register, and the content of the GPIO CR cannot be modified until it is unlocked. The code in line 20 is to unlock the GPIO CR. Then the GPIO CR is updated by setting 1 to bit 2 (PF1) to enable the corresponding bits on the GPIO AFSEL and GPIO PCTL registers are committed if they are modified later. In line 22, the GPIO LOCK register is locked again to avoid any other modifications in the GPIO CR in the future. Refer to Section 2.6.3.3.4 in Chapter 2 to get more information about the GPIO CR register.

+   12. The codes in lines 24~28 are used to configure the PWM Module 1 Generator 2 (M1PWM5). First the PWM1 Generator 2 is disabled in line 24 by assigning a 0 to the M1PWM5 Control Register (PWM1 _2_CTL_R) since any configuration can only be performed when the related PWM generator is disabled.

+   13. Then the PWM1 Generator 2 output pin pwm2 B is configured to (a) output High when the counter gets the value equaling the LOAD and (b) output Low when the counter matched the value in the CMP B when the counter is counting down by assigning 0x0000008C to the PWM1 _2_GENB_R in line 25.

+   14. The LOAD register is loaded with a value of 4000 – 1 = 3999 in line 26. Since the input frequency to the counter is 5 kHz, the PWM clock is 20 MHz; thus there are 20 MHz/5 kHz = 4000 clock ticks for each period. Load this number into the PWM1 Generator 2 LOAD register.

+   15. After these configurations, the M1PWM5 Control Register is enabled in line 27 to begin its function. When the LSB in that register, the ENABLE bit, is set to 1, the PWM1 Generator 2 is enabled and begins to work. Refer to Section 7.6.3.1 to get more details about this register.

+   16. The M1PWM5 output is enabled in line 28 by setting bit 5 in the PWM1 ENABLE register (PWM1 _ENABLE_R) to enable pwm2 B to be passed to the pwm2 B pin.

+   17. The codes in lines 29~33 are used to configure Port F, pin1 or PF1, to work as an alternate function pin (PWM output pin). In lines 29~30, the PF1 is configured as an output and digital function pin. In line 31, the PF1 is configured as an alternate function pin by setting bit 2 in the GPIO AFSEL register to 1. In line 32, the GPIO PCTL register is configured to