
### Table 9.4. Bit value and its function for the GPTMCTL register.

| Bit | Name | Reset | Function |
|:---|:---|:---|:---|
| 31:15 | Reserved | 0x0 | Reserved |
| 14 | TBPWML | 0x0 | GPTM Timer B PWM Output Level: 0: Output is unaffected; 1: Output is inverted. |
| 13 | TBOTE | 0x0 | GPTM Timer B Output Trigger Enable: 0: The output Timer B ADC trigger is disabled; 1: The output Timer B ADC trigger is enabled. |
| 11:10 | TBEVENT | 0x0 | GPTM Timer B Event Mode: 0x0: Positive going edge; 0x1: Negative going edge; 0x3: Both edges; 0x2: Reserved. |
| 9 | TBSTALL | 0x0 | GPTM Timer B Stall Enable: 0: Timer B continues counting while the processor is halted by the debugger. 1: Timer B freezes counting while the processor is halted by the debugger. |
| 8 | TBEN | 0x0 | GPTM Timer B Enable: 0: Timer B is disabled; 1: Timer B is enabled. |
| 6 | TAPWML | 0x0 | GPTM Timer A PWM Output Level: 0: Output is unaffected; 1: Output is inverted. |
| 5 | TAOTE | 0x0 | GPTM Timer A Output Trigger Enable: 0: The output Timer A ADC trigger is disabled; 1: The output Timer A ADC trigger is enabled. |
| 4 | RTCEN | 0x0 | GPTM RTC Stall Enable: 0: RTC counting freezes while the processor is halted by the debugger. 1: RTC counting continues while the processor is halted by the debugger. |
| 3:2 | TAEVENT | 0x0 | GPTM Timer A Event Mode: 0x0: Positive going edge; 0x1: Negative going edge; 0x3: Both edges; 0x2: Reserved. |
| 1 | TASTALL | 0x0 | GPTM Timer A Stall Enable: 0: Timer A continues counting while the processor is halted by the debugger. 1: Timer A freezes counting while the processor is halted by the debugger. |
| 0 | TAEN | 0x0 | GPTM Timer A Enable: 0: Timer A is disabled; 1: Timer A is enabled. |

### 9.2.4.1.5 GPTM Timer A Match Register (GPTMTAMATCHR)

This is a 32-bit register and all 32 bits are used to store a matched value. Interrupts can be generated when the timer value is equal to the value in this register in one-shot or periodic mode.

In Edge-Count mode, this register along with GPTMTAILR determines how many timer edges are counted. The total number of edge events counted is equal to the value in GPTMTAILR minus this value. Note that in edge-count mode, when executing an up-count, the value of GPTMTAPR and GPTMTAILR must be greater than the value of GPTMTAMR and GPTMTAMATCHR.

In PWM mode, this value along with GPTMTAILR determines the duty cycle of the output PWM signal.

![](img/29c1e26d256d271a32813b5132218e81_739_0.png)

### Figure 9.8. Bit fields for the GPTMTAMR register.

### Table 9.5. Bit value and its function for the GPTMTAMR register.

| Bit | Name | Reset | Function |
|:---|:---|:---|:---|
| 31:12 | Reserved | 0x0 | Reserved |
| 11 | TAPLO | 0x0 | GPTM Timer A PWM Legacy Operation:
0: CCP pin is driven Low when the GPTMTAMR is reloaded after the timer reaches 0.
1: CCP is driven High when the GPTMTAMR is reloaded after the timer reaches 0. |
| 10 | TAMRSU | 0x0 | GPTM Timer A Match Register Update:
0: Update GPTMTAMATCHR register and GPTMTAPR register, if used, on the next cycle.
1: Update GPTMTAMATCHR register and GPTMTAPR register, if used, on the next timeout. |
| 9 | TAPWMIE | 0x0 | GPTM Timer A PWM Interrupt Enable:
0: Capture event interrupt disabled.
1: Capture event interrupt enabled. |
| 8 | TAILD | 0x0 | GPTM Timer A Interval Load Write:
0: Update the GPTMTAILR and GPTMTAPR registers with the value in the GPTMTAILR register on the next cycle. Also update the GPTMTAPV and GPTMTAPR registers with the value in the GPTMTAPR register on the next cycle.
1: Update the GPTMTAILR and GPTMTAPR registers with the value in the GPTMTAILR register on the next timeout. Also update the GPTMTAPV and GPTMTAPR registers with the value in the GPTMTAPR register on the next timeout. |
| 7 | TASNAPS | 0x0 | GPTM Timer A Snap-Shot Mode:
0: Snapshot mode is disabled; 1: Snapshot mode is enabled. |
| 6 | TAWOT | 0x0 | GPTM Timer A Wait-on-Trigger:
0: Timer A begins counting as soon as it is enabled.
1: Timer A does not begin counting until it receives a trigger. |
| 5 | TAMIE | 0x0 | GPTM Timer A Match Interrupt Enable:
0: The match interrupt is generated for match events.
1: The match interrupt is generated when the match value in the GPTMTAMATCHR register is reached in the one-shot and periodic modes. |
| 4 | TACDIR | 0x0 | GPTM Timer A Count Direction:
0: The timer counts down; 1: The timer counts up. |
| 3 | TAAMS | 0x0 | GPTM Timer A Alternate Mode Select:
0: Capture mode is enabled.
1: PWM mode is enabled. In PWM mode, you must also clear the TACMR bit and configure the TAMR bit (bits 1:0) to 0x2. |
| 2 | TACMR | 0x0 | GPTM Timer A Capture Mode:
0: Edge-Count mode;
1: Edge-Time mode. |
| 1:0 | TAMR | 0x0 | GPTM Timer A Mode:
0x1: One-Shot Timer mode.
0x2: Periodic Timer mode.
0x3: Capture mode. |

### 9.2.4.1.6 GPTM Timer A Prescale Register (GPTMTAPR)

This is a 32-bit register but only the lower 16 bits are used to store a prescaler value. The value in this register allows software to extend the range of the timers when they are used individually. When working in one-shot or periodic countdown mode, this register acts as a true prescaler for the timer counter. When acting as a true prescaler, the prescaler counts down to 0 before the value in the GPTMTMR and GPTMTAV registers are incremented. In all other individual/split modes, this register is a linear extension of the upper range for the timer counter, taking bits 23:16 in the 16-bit modes of the 16/32-bit GPTM and bits 47:32 in the 32-bit modes of the 32/64-bit Wide GPTM.

Regularly this register is used together with the GPTMTAILR register to get an extended range for a timer, and the start values or upper bound values can be stored into these two registers when a timer starts its works. However, this register is optional, and it is unnecessary to use this register if no any prescaler is needed for an application. In that case, only the GPTMTAILR register can be used to store a start or an upper bound value for the counter. This is true for most applications.

### 9.2.4.1.7 GPTM Timer A Prescale Match Register (GPTMTAPMR)

Similar to the GPTMTAPR register discussed above, only the lower 16 bits are used for this 32-bit register. This lower 16 bits are used to store a matched value used to compare the value in the GPTMTAPR register to try to find a match between them.

In other words, this register allows software to extend the range of the GPTMTAMATCHR when the timers are used individually. This register holds bits 23:16 in the 16-bit modes of the 16/32-bit GPTM and bits 47:32 in the 32-bit modes of the 32/64-bit Wide GPTM.

The upper byte on this register (bits 15~8) is called the GPTM Timer A Prescale Match High Byte, and the lower byte (bits 7~0) is called the GPTM Timer A Prescale Match Byte.

### 9.2.4.1.8 GPTM Timer A Prescale Snapshot Register (GPTMTAPS)

This is a 32-bit register, but only the lower 16-bit is used to store the prescaler value used to determine the time interval between the generation of a timer-related interrupt and entry to the corresponding interrupt handler.

For the 32/64-bit Wide GPTM, this register shows the current value of the Timer A prescaler in the 32-bit modes. For 16/32-bit Wide GPTM, this register shows the current value of the Timer A prescaler for periodic snapshot mode.

### 9.2.4.2 Timer A Status Register Group

Three registers are used to monitor and detect the status of the Timer A:

- GPTM Timer A Register (GPTMTAR)
- GPTM Timer A Value Register (GPTMTAV)
- GPTM Timer A Prescale Value Register (GPTMTAPV).

### 9.2.4.2.1 GPTM Timer A Register (GPTMTAR)

This is a 32-bit register and all 32 bits are used to indicate the current value of the 16-bit free-running counter or the Timer A.

In fact, this register shows the current value of the Timer A counter in all cases except for Input Edge Count and Input Edge Time modes. In the Input Edge Count mode, this register contains the number of edges that have occurred. In the Input Edge Time mode, this register contains the time at which the last edge event took place.

When a 16/32-bit GPTM is configured to one of the 32-bit modes, GPTMTAR works as a 32-bit register with the upper 16 bits corresponding to the contents of the GPTMTBR register. In the 16-bit Input Edge Count, Input Edge Time, and PWM modes, bits 15:0
