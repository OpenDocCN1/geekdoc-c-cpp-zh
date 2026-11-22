# Table 7.32. Bit-field value and its function for PWM interrupt status and clear register.

| Bit | Name | Reset | Function |
|---|---|---|---|
| 31:18 | Reserved | 0x0 | Reserved |
| 17 | INTFAULT1 | 0 | Fault 1 Interrupt Status.
0: The fault condition for PWM generator 1 is disabled and not sent to the interrupt controller.
1: An interrupt is sent to the interrupt controller when the fault condition for PWM generator 1 is asserted. |
| 16 | INTFAULT0 | 0 | Fault 0 Interrupt Status.
0: The fault condition for PWM generator 0 is disabled and not sent to the interrupt controller.
1: An interrupt is sent to the interrupt controller when the fault condition for PWM generator 0 is asserted. |
| 15:4 | Reserved | 0x0 | Reserved |
| 3 | INTPWM3 | 0 | PWM3 Interrupt Status.
0: The PWM generator 3 interrupt is disabled and not sent to the interrupt controller.
1: An interrupt is sent to the interrupt controller when the PWM generator 3 block asserts its interrupt status. The PWMnRIS register shows the source of this interrupt. This bit is cleared by writing a 1 to the corresponding bit in the PWM3ISC register. |
| 2 | INTPWM2 | 0 | PWM2 Interrupt Status.
0: The PWM generator 2 interrupt is disabled and not sent to the interrupt controller.
1: An interrupt is sent to the interrupt controller when the PWM generator 2 block asserts its interrupt status. The PWM2RIS register shows the source of this interrupt. This bit is cleared by writing a 1 to the corresponding bit in the PWM2ISC register. |
| 1 | INTPWM1 | 0 | PWM1 Interrupt Status.
0: The PWM generator 1 interrupt is disabled and not sent to the interrupt controller.
1: An interrupt is sent to the interrupt controller when the PWM generator 1 block asserts its interrupt status. The PWM1RIS register shows the source of this interrupt. This bit is cleared by writing a 1 to the corresponding bit in the PWM1ISC register. |
| 0 | INTPWM0 | 0 | PWM0 Interrupt Status.
0: The PWM generator 0 interrupt is disabled and not sent to the interrupt controller.
1: An interrupt is sent to the interrupt controller when the PWM generator 0 block asserts its interrupt status. The PWM0RIS register shows the source of this interrupt. This bit is cleared by writing a 1 to the corresponding bit in the PWM0ISC register. |

# 7.6.5.1 PWM Signal Description

In the TM4C123GH6PM MCU system, the related GPIO Ports and pins that are connected to different MnPWM pins are shown in Table 7.33.

The PWM-related signal pins are alternate functions for some GPIO Ports and default to be GPIO signals at reset. In Table 7.33, the first column lists the corresponding GPIO pins for those PWM signals. The AFSEL bit in the GPIOAlternate Function Select (GPIOAFSEL) register should be set to 1 to choose the PWM function. The number in parentheses is the PMx encoding that must be programmed into the PMCn field in the GPIO Port Control (GPIO PCTL) register to assign the PWM signal to the specified GPIO port pin. Refer to Sections 2.6.3.31 and 2.6.3.33, Table 26, and Figure 2.19 in Chapter 7 to get more details about the GPIOAFSEL and GPIO PCTL registers and PMCx encoding related to the PWM control signals.