![](bbox=[0.15, 0.09, 0.92, 0.18])

# Figure 5.3. levels used in the Priority Register.

In Figure 5.3a, 3 bits (bits 7~4) are used in the Priority Register to provide 8 priority levels. Since bits 4~0 are not used, they always read out as zero. Therefore the 8 priority levels are 0x00, 0x20, 0x40, 0x60, 0x80, 0xA0, 0xC0, and 0xE0.

Similarly, 4 bits are used in the Priority Register in Figure 5.3b. Therefore 16 priority levels are provided by this kind of bits setting. The reason of using only the MSB, not LSB, in the Priority Register is that a 4-bit priority configuration can run on devices with 3-bit priority configuration register.

In some more complex applications, the group priority and sub-priority configuration may be used to extend the functions of the priority levels. For example, for an 8-bit priority configuration register, the upper 4 bits are defined as the group priority and the lower 4 bits are considered to be the sub-priority. Of course, it is unnecessary to divide the group and sub-priority in this even way; any combinations, such as 7 bits for group and 1 bit for sub-priority for an 8-bit priority register configuration, and 2 bits for group and 1 bit for sub-priority for a 3-bit priority configuration, are acceptable and work.

Table 5.7 shows an example of bit fields and their values for the different combinations of group priority and sub-priority. In TM4C123GH6PM MCU system, only the last 4 groups, from group priority 4 to group priority 7, are available since only 3 bits (bits 7~5) are used for the priority levels definitions in this system.

The reason for using group priority level is to determine whether an interrupt that has the same priority level as one that is currently being processed by the processor can be accepted. If this happened, the processor will further check the sub-priority levels for both interrupts to determine whether the new coming interrupt should be accepted or not. Generally, the sub-priority that has a higher level (lower value) should be accepted and processed. Tables 5.3 and 5.4 provide some popular libraries, either CMSIS Core supported functions or The TivaWare™ Peripheral Driver Library supported API functions, to facilitate to set up and access these group priority level configurations.

# Table 5.7. Definitions of group priority and sub-priority fields.

| Priority Group | Group Priority Field | Sub-priority Field |
|---|---|---|
| 0 (default) | Bits 7~1 | Bit 0 |
| 1 | Bits 7~2 | Bits 1~0 |
| 2 | Bits 7~3 | Bits 2~0 |
| 3 | Bits 7~4 | Bits 3~0 |
| 4 | Bits 7~5 | Bits 4~0 |
| 5 | Bits 7~6 | Bits 5~0 |
| 6 | Bit 7 | Bits 6~0 |
| 7 | None | Bits 7~0 |