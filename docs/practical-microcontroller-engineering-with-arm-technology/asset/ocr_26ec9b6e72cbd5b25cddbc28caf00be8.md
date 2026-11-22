![](bbox=[0.19, 0.1, 0.74, 0.56])

Figure 6.38. The 18 read-only data stored in the data array prData[]. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

When the project stops at the breakpoint, open the Call Stack + Locals window by clicking on it. Then expand the prData array by clicking the plus symbol in front of it. You can find that all 18 data words have been read out and stored in this array, as shown in Figure 6.38.

Compared with the 18 data words we initialized in the write data array pwData[] in the user header file DRAEEPROMwol1.h, you can find that all 18 data words have been written into the EEPROM space and successfully read out and stored in this read data array prData[].

Now let's handle the similar EEPROM data writing and reading operations with the interrupt-driven method.

# 6.7.4.2 Programming EEPROM with the DRA Method (Interrupt-Driven)

As we discussed in Section 6.7.2.2, only a data-writing completion can generate an interrupt to the NVIC controller to inform the processor that a data has been written into the EEPROM. For an interrupt data writing operation, it is similar to perform