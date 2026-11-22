Regularly these header files are used to support the single peripheral involved in the TivaWare™ Peripheral Driver Library.

When using these header files to build the users' projects, the following points must be noted:

+   1. All these three header files are exclusive, which means that you can only use one of them but you cannot use any two of them together in a project at the same time since all macros for registers are defined in different ways in each header file. The compiler would be confused if you use any two of these header files for a same project at the same time since each register has been defined in different ways in these files, and the compiler does not know which macro it should use.

+   2. Both tm4c123gh6pm.h and TM4C123GH6PM.h header files defined all registers used for all peripherals and system control devices in the TM4C123GH6PM MCU system. You cannot use these two header files together in a project because they provided different definitions for all registers. Also, the compiler cannot distinguish these two header files since they have the same name with different cases. When using normal register mapping, one can use the first header file to access each register based on its address. When using the structure pointer to access register, one should use the second header file.

+   3. When accessing a single peripheral, it is recommended to use the third kind of header files to make the volume of the project small. Generally one should use two header files; one is the normal header file and the other one is the hardware-mapping header file with the hw_ prefix fixed for that peripheral.

Next let's take a look at how to enable the EEPROM module in the Run mode and how to reset the EEPROM module to enable it to recover from some error status.

# 6.7.3.4 Enable the EEPROM Module in Run Mode and Reset EEPROM

To enable the EEPROM to perform its role in the proper way, the EEPROM module must be configured or enabled to work in the Run mode. When enabled, the module is provided a clock and accesses to module registers are allowed. When disabled, the clock is disabled to save power and accesses to module registers generate a bus fault.

The EEPROMRunMode ClockGating Control (RCCEEPROM) register, whose memory mapping address is 0x400FE658, provides this enable function for the EEPROM. This is a 32-bit register; however, only bit[0], or bit R0, on this register is used. The EEPROM module is enabled when this bit is set to 1. Otherwise the EEPROM is disabled if this bit is cleared to 0. The macros for this register, SYSCTL_RCGCEEPROM, and the bit R0, SYSCTL_RCGCEEPROM_R0, are defined in the system header file hw_sysctl.h.

If the EEPROM experienced some wrong operations, some bits on the EEPROM Support Control and Status (EESUPP) register, such as PRETRY and ERETRY, will be set to indicate this situation and ask the processor to retry the previous operations. In order to recover from these possible error processes, a reset operation is necessary to make the EEPROM to return to the original status.

The EEPROM Software Reset (SREEPROM) register, whose memory mapping address is 0x400FE558, provides this EEPROM software reset function. This is a 32-bit register; however, only bit[0], or bit R0, on this register is used. To reset the EEPROM via software, a two-step operation is needed:

+   1. First the bit R0 on the SREEPROM register needs to be set to 1.

+   2. Then the bit R0 on the SREEPROM register needs to be cleared to 0.