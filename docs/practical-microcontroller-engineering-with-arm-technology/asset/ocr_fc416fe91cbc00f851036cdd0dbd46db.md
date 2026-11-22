# 7.6.4.3.2 The PWM Raw Interrupt Status Register (PWM RIS)

This register is very similar to PWM Interrupt Enable register (PWMINTEN) with the same bit fields and similar functions. Unlike the PWMnRIS registers, in which only an event or a fault condition can trigger a raw interrupt and set in the corresponding bits in that register, this register is used to control and set raw interrupts for all 4 PWM generators by using the bits INTPWM3~INTPWM0 and bits INTFAULT1~INTFAULT0, respectively.

If a bit is 0, the related fault or PWM generator interrupt has not occurred. If a bit has 1, the related fault or PWM generator interrupt has occurred.

The fault interrupt is asserted based on the fault condition source that is specified by the PWMnCTL, PWMnFLTSRC0, and PWMnFLTSRC1 registers. The fault interrupt is latched on detection and must be cleared through the PWM Interrupt Status and Clear (PWMISC) register. The actual value of the MnFAULTn signals can be observed using the PWMSTATUS register.

# 7.6.4.3.3 The PWM Interrupt Status and Clear Register (PWMISC)

This register provides a summary of the interrupt status of the individual PWM generator blocks. If a fault interrupt is set, the corresponding MnFAULTn input has caused an interrupt. For the fault interrupt, a write of 1 to that bit position clears the latched interrupt status. If a block interrupt bit is set, the corresponding generator block is asserting an interrupt. The individual interrupt status registers, PWMnISC, in each block must be inspected to determine the reason for the interrupt and used to clear the interrupt.

Similar to PWM Interrupt Enable (PWMINTEN) register, this register has the same bit fields. If a bit is 0, it means that the related interrupt has not been triggered. If a bit is 1, it means that the related interrupt has been triggered by a fault condition or by a PWM generator block and sent to the interrupt controller.

In order to track and find the actual interrupt triggering source, the individual or local raw interrupt status register, PWMnRIS, should be checked and it shows the source of this interrupt. This bit can be cleared by writing a 1 to the corresponding bit in the PWMnISC register.

The bit-field value and related function of this register are shown in Table 7.32.

# 7.6.5 PWM Module Components and Signal Descriptions

As we discussed in Section 7.6.4, each PWM module is composed of four blocks. The Control and Status block provides the global controls for four PWM generator blocks and monitors their running status. The Output Control block controls and directs related pwmA and pwmB signals to the related output MnPWMn pins via Dead-Band block. The Interrupt block provides the interrupt generations and status for PWM generators.

All PWM output pins MnPWMn can be used to drive PWM related peripherals via the related GPIO pins. In other words, any MnPWMn pin cannot be directly exposed to outside peripheral devices and must use the related GPIO pin as interface to be connected to any peripheral device.