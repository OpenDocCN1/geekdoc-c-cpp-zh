![](bbox=[0.15, 0.08, 0.85, 0.23])

generator 1 block and so on. The blocks produce the PWM signals that can be either (a) two independent PWM signals from the same counter or (b) a paired set of PWM signals with dead-band delays added.

Each generator block can create two PWM output signals, therefore the PWM0 block produces the MnPWM0 and MnPWM1 outputs, the PWM1 block produces the MnPWM2 and

# Table 7.21. Bit field value and its function for PWMnCTL registers.

| Bit | Name | Reset | Function |
| :--- | :--- | :--- | :--- |
| 31:19 | Reserved | 0x0 | Reserved |
| 18 | LATCH | 0 | Latch Fault Input. 0: Fault condition not latched. 1: Fault condition latched. |
| 17 | MINFLTPER | 0 | Minimum Fault Period. 0: The FAULT input deassertion is unaffected. 1: The PWMnMINFLTPER one-shot counter is active and extends the period of the fault condition to a minimum period. |
| 16 | FLTSRC | 0 | Fault Condition Source. 0: The Fault condition is determined by the Fault 1..0 input. 1: The Fault condition is determined by the configuration of the PWMnFLTSRC0 and PWMnFLTSRC1 registers. |
| 15:14 | DBFALLUPD | 0x0 | PWMnDBFALL Update Mode. 0x0: Immediate. 0x1: Reserved. 0x2: Locally synchronized (update to the register is reflected to the generator the next time the counter is 0). 0x3: Globally synchronized (update to the register is delayed until the next time the counter is 0 after a subsequent write to the PWMnCTL register). |
| 13:12 | DBRISEUPD | 0x0 | PWMnDBRISE Update Mode. Same as PWMnDBFALL Update Mode above. |
| 11:10 | DBCTLUPD | 0x0 | PWMnDBCTL Update Mode. Same as PWMnDBFALL Update Mode above. |
| 9:8 | GENAUPD | 0x0 | PWMnGENA Update Mode. Same as PWMnDBFALL Update Mode above. |
| 7:6 | GENAUPD | 0x0 | PWMnGENA Update Mode. Same as PWMnDBFALL Update Mode above. |
| 5 | CMPBUPD | 0 | Comparator B Update Mode. 0: Locally synchronized (updates to the PWMnCMPB register is reflected to the generator the next time the counter is 0). 1: Globally synchronized (update to the register is delayed until the next time the counter is 0 after a subsequent write to the PWMnCTL register). |
| 4 | CMPAUPD | 0 | Comparator A Update Mode. Same as Comparator B Update Mode above. |
| 3 | LOADUPD | 0 | Load Register Update Mode. Same as Comparator B Update Mode above. |
| 2 | DEBUG | 0 | Debug Mode. 0: The counter stops running when it next reaches 0 & continues run again when no longer in Debug mode. 1: The counter always runs when in Debug mode. |
| 1 | MODE | 0 | Counter Mode. 0: Count-Down mode. 1: Count-Up/Down mode. |
| 0 | ENABLE | 0 | PWM Block Enable. 0: Entire block is disabled (no clock). 1: Entire block is enabled and clocked. |