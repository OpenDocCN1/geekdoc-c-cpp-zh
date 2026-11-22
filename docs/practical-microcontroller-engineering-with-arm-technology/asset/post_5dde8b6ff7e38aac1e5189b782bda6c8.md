
If the periodic timer interrupt service routine is entered, software must check if an edge-time interrupt is pending and if it is, the value of the counter must be subtracted by 1 before being used to calculate the snapshot time of the event.

### 9.2.3.7 PWM Mode

When working in this mode, each timer can be configured as a 24- or 48-bit count-down counter to generate PWM output signals. At start, the timer loads the start values stored in the GPTMTAILR and GPTMTAPR registers (if prescaler is used) and begins its count-down actions. When it reaches 0, the timer reloads the start value and begins the next cycle.

The period and frequency of the PWM signal are controlled by the start values set up in the GPTMTAILR and GPTMTAPR registers, and the pulse width is controlled by the values set in the GPTMTAMATCHR and GPTMTAMR registers (if prescaler is used). The PWM pulse is generated (outputs High) when the timer is at its start value and terminated (outputs Low) when the timer equals the terminate values stored in the GPTMTAMATCHR and GPTMTAMPR registers.

The timer can generate three types of interrupts: rising edge, falling edge, and both. The event is configured by the TAEVENT field of the GPTMCTL register, and the interrupt is enabled by setting the TAMWIE bit in the GPTMTAMR register.

In this mode, the GPTMTAPR and GPTMTAV registers always have the same value, as do the GPTMTAPS and the GPTMTAPV registers.

The operational sequence of using the Timer A to generate a PWM signal is as follows:

- 1. The start values are loaded into the GPTMTAILR and GPTMTAPR registers, and the terminate values are loaded into the GPTMTAMATCHR and GPTMTAMR registers. The period and duty cycle of the PWM signal are determined based on these values.
- 2. The PWM mode is enabled with the GPTMTAMR register by setting the TAAMS bit to 1, the TACMR bit to 0, and the TAMR field to 0x2.
- 3. The timer is enabled and starts its count-down operation by setting the TAEN bit in the GPTMCTL register to 1. The counter begins counting down until it reaches the 0 state. Then it reloads the start values and continues for the next cycle until disabled by software clearing the TAEN bit in the GPTMCTL register. Alternatively, if the TAWOT bit is set in the GPTMTAMR register, once the TAEN bit is set, the timer waits for a trigger to begin counting.
- 4. As the timer starts counting from its start values, the PWM pulse is generated outputting High. During the counting-down process, when the value in the timer is equal to the terminate values set in the GPTMTAMATCHR and GPTMTAMPR registers, the pulse of the PWM signal is terminated outputting Low.
- 5. The output level of the PWM signal can be controlled by the software; it means that the software has the capability of inverting the output PWM signal by setting the TAPWML bit in the GPTMCTL register.

Figure 9.5 shows an example of using Timer A to generate an output PWM with a 1-ms period and a 66% duty cycle (TAPWML = 0) assuming a 50 MHz input clock. The duty cycle could be 33% if the TAPWML = 1. For this example, the start value is GPTMTAILR = 0xC350 and the match value in GPTMTAMATCHR is 0x411A.

![](img/29c1e26d256d271a32813b5132218e81_736_0.png)

**Figure 9.5.** An example of using Timer A to generate a PWM signal. (Reprinted with the permission of the Texas Instruments Incorporated.)

### 9.2.3.8 DMA Mode

Each timer has a µDMA channel and can provide a request signal to the µDMA controller. The request is a burst type and occurs whenever a timer raw interrupt condition occurs. The size of the µDMA transfer should be set to the amount of data that should be transferred whenever a timer event occurs.

For example, to transfer 256 items, 8 items at a time every 10 ms, configure a timer to generate a periodic timeout at 10 ms. Configure the µDMA transfer for a total of 256 items, with a burst size of 8 items. Each time the timer times out, the µDMA controller transfers 8 items, until all 256 items have been transferred.

No other special steps are needed to enable Timers for µDMA operation.

## 9.2.9 Synchronizing GP Timer Blocks

The GPTM Synchronizing Control (GPTSYNC) register in the GPTM0 block can be used to synchronize selected timers to begin counting at the same time. Setting a bit in the GPTSYNC register causes the associated timer to perform the actions of a timeout event. No interrupt is generated when the timers are synchronized. If a timer is being used in concatenated mode, only the bit for Timer A should be set in the GPTSYNC register. All timers must use the same clock source for this feature to work correctly.

## 9.2.10 Concatenated Modes

The GPTM can be placed into concatenated mode by writing a 0x0 or a 0x1 to the GPTMCFG bit field in the GPTM Configuration (GPTMCFG) register. In both configurations, certain 16/32-bit GPTM registers are concatenated to form pseudo 32-bit registers.

![](img/29c1e26d256d271a32813b5132218e81_737_0.png)

These pseudo 32-bit registers are made by combining registers used for Timer A and Timer B together, as shown in Figure 9.6. The resulting 32-bit registers are made by placing 16-bit registers used for Timer B in the upper 16-bit position and 16-bit registers used for Timer A in the lower 16-bit position. The pseudo 32-bit registers are considered and accessed by using the addresses of the related registers used for Timer A.

## 9.2.4 The General-Purpose Timer Module Registers

As we mentioned in Section 9.2.1, each GPTM block is composed of different control and status registers and these control and function registers can be divided into six groups based on their functions. To save time and space, we only discuss those registers used for the Timer A since the same registers are used for the Timer B. These registers can be divided into the following groups:

- Timer A Control Register group
- Timer A Status Register group
- Timers A and B Interrupt and Configuration Register group
- External controls group

### 9.2.4.1 Timer A Control Register Group

Eight registers are used to configure and control the operations of the Timer A:

- GPTM Configuration Register (GPTMCFG)
- GPTM Control Register (GPTMCTL)
- GPTM Timer A Mode Register (GPTMTAMR)
- GPTM Timer A Interval Load Register (GPTMTAILR)
- GPTM Timer A Match Register (GPTMTAMATCHR)
- GPTM Timer A Prescale Register (GPTMTAPR)
- GPTM Timer A Prescale Match Register (GPTMTAMPR)
- GPTM Timer A Prescale Snapshot Register (GPTMTAPS)

### Table 9.3. Bit value and its function for GPTMCFG register.

| Bit | Name | Reset | Function |
| :--- | :--- | :--- | :--- |
| 31:3 | Reserved | 0x0 | Reserved |
| 2:0 | GPTMCFG | 0x0 | 0x0: For a 16/32-bit timer, this value selects the 32-bit timer configuration. For a 32/64-bit wide timer, this value selects the 64-bit timer configuration. 0x1: For a 16/32-bit timer, this value selects the 32-bit real-time clock (RTC) counter. For a 32/64-bit wide timer, this value selects the 64-bit real-time clock (RTC) counter. 0x4: For a 16/32-bit timer, this value selects the 32-bit timer configuration (individual timers are concatenated). For a 32/64-bit wide timer, this value selects the 32-bit timer configuration. The function is controlled by bits 1:0 of GPTMTAMR and GPTMTBMR. |

### 9.2.4.1.1 GPTM Configuration Register (GPTMCFG)

This is a 32-bit register but only the lowest 3 bits (bits 2–0) are used to configure the global operation of the GPTM module. The value written to this register determines whether the GPTM is in 32- or 64-bit mode (concatenated timers) or in 16- or 32-bit mode (individual, split timers). Table 9.3 shows the bit field and bit functions for this register.

### 9.2.4.1.2 GPTM Control Register (GPTMCTL)

This is a 32-bit register but only the lower 12 bits are used alongside the GPTMCFG and GPTMTAMR registers to fine-tune the timer configuration and to enable other features such as timer stall and the output trigger. The output trigger can be used to initiate transfers on the ADC. The bit configuration for this register is shown in Figure 9.7. The bit field and functions for this register are shown in Table 9.4.

### 9.2.4.1.3 GPTM Timer A Mode Register (GPTMTAMR)

This is a 32-bit register but only the lower 12 bits are used to configure the GPTM based on the configuration selected in the GPTMCFG register. This register controls the modes for Timer A when it is used individually. When Timer A and Timer B are concatenated, this register controls the modes for both Timer A and Timer B, and the contents of GPTMTBMR are ignored. The bit configuration for this register is shown in Figure 9.8. The bit field and functions for this register are shown in Table 9.5. A point to be noted is that all bits in this register should only be changed when the TAEN bit in the GPTMCTL register is cleared or the Timer A is disabled.

### 9.2.4.1.4 GPTM Timer A Interval Load Register (GPTMTAILR)

This is a 32-bit register and all 32 bits are used to store either the start value or upper bound value for the count-down or count-up timers. When the timer is counting down, this register is used to load the starting count value into the timer. When the timer is counting up, this register sets the upper bound for the timeout event.

![](img/29c1e26d256d271a32813b5132218e81_738_0.png)

Figure 9.7. Bit fields for the GPTMCTL register.
