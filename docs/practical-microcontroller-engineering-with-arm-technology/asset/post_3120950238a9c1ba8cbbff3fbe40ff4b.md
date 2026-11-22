
contain the value of the counter and bits 23:16 contain the value of the prescaler, which is the upper 8 bits of the count. Bits 31:24 always read as 0.

To read the value of the prescaler in 16-bit One-Shot and Periodic modes, read bits [23:16] in the GPTMTAV register. To read the value of the prescaler in periodic snapshot mode, read the Timer A Prescale Snapshot (GPTMTAPS) register.

## 9.2.4.2.2 GPTM Timer A Value Register (GPTMTAV)

This is a 32-bit read/write register and is used to store the current value of the Timer A free running counter.
When read, this register shows the current, free-running value of Timer A in all modes. Software can use this value to determine the time elapsed between an interrupt and the ISR entry when using the snapshot feature with the periodic operating mode. When written, the value written into this register is loaded into the GPTMTAR register on the next clock cycle.

The difference between the GPTMTAR and GPTMTAV is that the former is a read only register, but the latter is a read/write register. This means that the content of the GPTMTAR register can be modified, and this modification can be accomplished by first writing the updated value into the GPTMTAV register and loaded into the GPTMTAR register in the next clock cycle.

When a 16/32-bit GPTM is configured to one of the 32-bit modes, GPTMTAV works as a 32-bit register with the upper 16-bits corresponding to the contents of the GPTMTBV register. In a 16-bit mode, bits 15:0 contain the value of the counter and bits 23:16 contain the current, free-running value of the prescaler, which is the upper 8 bits of the count in Input Edge Count, Input Edge Time, PWM, and one-shot or periodic up count modes. In one-shot or periodic down count modes, the prescaler stored in 23:16 is a true prescaler, meaning bits 23:16 count down before decrementing the value in bits 15:0. The prescaler in bits 31:24 always reads as 0.

## 9.2.4.2.3 GPTM Timer A Prescale Value Register (GPTMTAPV)

This is a 32-bit read only register, but only the lower 16 bits are used to store the current value of the prescaler for the Timer A.

Usually, this register is used as a 32/64-bit-Wide GPTM register to show the current free-running value of the Timer A prescaler in the 32-bit modes. Software can use this value in conjunction with the GPTMTAV register to determine the time elapsed between an interrupt and the ISR entry.

## 9.2.4.3 Timers A and B Interrupt and Configuration Register Group

Six registers are used to control and handle interrupts of the Timers A and B:

- GPTM Interrupt Mask Register (GPTMIMR)
- GPTM Raw Interrupt Status Register (GPTMRIS)
- GPTM Masked Interrupt Status Register (GPTMMIS)
- GPTM Interrupt Clear Register (GPTMICR)
- GPTM Synchronize Register (GPTMSYNC)
- GPTM Peripheral Properties Register (GPTMPP)

### GPTM Interrupt Mask Register (GPTMIMR)

![](img/29c1e26d256d271a32813b5132218e81_743_0.png)

### GPTM Raw Interrupt Status Register (GPTMRIS)

![](img/29c1e26d256d271a32813b5132218e81_743_1.png)

### GPTM Masked Interrupt Status Register (GPTMMIS)

![](img/29c1e26d256d271a32813b5132218e81_743_2.png)

### GPTM Interrupt Clear Register (GPTMICR)

![](img/29c1e26d256d271a32813b5132218e81_743_3.png)

Figure 9.9. Bit fields and functions of GPTM interrupt-related registers.

### 9.2.4.3.1 GPTM Interrupt Mask Register (GPTMIMR)

This is a 32-bit register, but only the lower 10 bits are used to enable or disable a GPTM-related interrupt to be generated and has received a response. Setting a bit to 1 is to enable the corresponding interrupt, but clearing a bit to 0 is to disabling the corresponding interrupt.

The bit configuration for this register is shown in Figure 9.9. The bit field and functions for this register is shown in Table 9.6.

Table 9.6. Bit value and its function for the GPTMIMR register.

| Bit | Name | Reset | Function |
| :--- | :--- | :--- | :--- |
| 31:17 | Reserved | 0x0 | Reserved |
| 16 | WUEIM | 0x0 | 32/64-Bit Wide GPTM Write Update Error Interrupt Mask: 0: Interrupt is disabled; 1: Interrupt is enabled. |
| 11 | TBMIM | 0x0 | GPTM Timer B Match Interrupt Mask: 0: Interrupt is disabled; 1: Interrupt is enabled. |
| 10 | CBEIM | 0x0 | GPTM Timer B Capture Mode Event Interrupt Mask: 0: Interrupt is disabled; 1: Interrupt is enabled. |
| 9 | CBMIM | 0x0 | GPTM Timer B Capture Mode Match Interrupt Mask: 0: Interrupt is disabled; 1: Interrupt is enabled. |
| 8 | TBTOIM | 0x0 | GPTM Timer B Time-Out Interrupt Mask: 0: Interrupt is disabled; 1: Interrupt is enabled. |
| 4 | TAMIM | 0x0 | GPTM Timer A Match Interrupt Mask: 0: Interrupt is disabled; 1: Interrupt is enabled. |
| 3 | RTCIM | 0x0 | GPTM RTC Interrupt Mask: 0: Interrupt is disabled; 1: Interrupt is enabled. |
| 2 | CAEIM | 0x0 | GPTM Timer A Capture Mode Event Interrupt Mask: 0: Interrupt is disabled; 1: Interrupt is enabled. |
| 1 | CAMIM | 0x0 | GPTM Timer A Capture Mode Match Interrupt Mask: 0: Interrupt is disabled; 1: Interrupt is enabled. |
| 0 | TATOIM | 0x0 | GPTM Timer A Time-Out Interrupt Mask: 0: Interrupt is disabled; 1: Interrupt is enabled. |

### 9.2.4.3.2 GPTM Raw Interrupt Status Register (GPTMRIS)

Similar to the GPTMIMR register, this 32-bit register only used the lower 10 bits to monitor and set a raw or internal interrupt if a GPTM related raw interrupt occurred. These bits are set whether or not the interrupt is masked in the GPTMIMR register. However, whether these set raw interrupts can be sent to the interrupt controller to be further processed, it depends on whether the corresponding bits on the GPTMIMR register are set (enabled) or not (disabled). Only for those bits that have been set on the GPTMIMR register, they can be sent to the NVIC.

The bit configuration for this register is shown in Figure 9.9. The bit field and functions for this register are similar to those in the GPTMIMR register shown in Table 9.6. If a GPTM-related raw interrupt is generated, the corresponding bit on this register is set to 1. Each bit can be cleared by writing a 1 to its corresponding bit in GPTMICR register.

### 9.2.4.3.3 GPTM Masked Interrupt Status Register (GPTMMIS)

Similar to the GPTMRIS register, this 32-bit register only used the lower 10 bits to monitor and make a responded interrupt if a GPTM related interrupt is occurred and has been responded.

The bit configuration for this register is shown in Figure 9.9. The bit field and functions for this register is similar to those in the GPTMRIS register shown in Table 9.6. A value of 1 on a bit in this register indicates that the corresponding interrupt has occurred and has received a response. All bits are cleared by writing a 1 to the corresponding bit in GPTMICR register.

### 9.2.4.3.4 GPTM Interrupt Clear Register (GPTMICR)

Similar to the GPTMIMR register, this 32-bit register only used the lower 10 bits to clear related responded interrupts if the GPTM-related interrupts have received a response and have been processed.

This register is used to clear the status bits in the GPTMRIS and GPTMMIS registers. Writing a 1 to a bit clears the corresponding bit in the GPTMRIS and GPTMMIS registers. All processed or responded interrupts must be cleared by using this register. Otherwise the responded interrupt cannot be generated again in the future if it is not cleared.

The bit configuration for this register is shown in Figure 9.9. The bit field and functions for this register is similar to those in the GPTMIMR register shown in Table 9.6.

### 9.2.4.3.5 GPTM Synchronize Register (GPTMSYNC)

This is a 32-bit register, but only the lower 24 bits are used to provide 12 bit fields, two bits for each field, to configure and set up different synchronizing combinations for different timers. The upper 6-bit fields are used for 32/64-bit timers, from timer 5 to timer 0, and the lower 6 bit fields are used for 16/32-bit timers, timer 5 to timer 0, for any timeout event occurred.

This register is only implemented on GPTM Module 0 and allows software to synchronize a number of timers.

### 9.2.4.3.6 GPTM Peripheral Properties Register (GPTMPP)

The GPTMPP is a 32-bit register, but only the lowest 4 bits, bits 3:0, are used to indicate whether each timer, Timer A and Timer B, is a 16-bit or 32-bit timer. Anyway, this register provides information regarding the properties of the General-Purpose Timer module.

The External Controls group contains one register, the GPTM RTC Predivide (GPTMRTCPD) register, and other event/time-detecting logics. This register provides the current RTC pre-divider value when the timer is operating in RTC mode. Software must perform an atomic access with consecutive reads of the GPTMTAR, GPTMTBR, and GPTMRTCPD registers.
