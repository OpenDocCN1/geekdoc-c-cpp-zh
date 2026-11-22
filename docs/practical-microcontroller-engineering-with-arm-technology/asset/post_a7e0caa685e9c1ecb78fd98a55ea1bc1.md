
## Table 6.20. Some byte offset addresses and block-offset numbers.

| Byte Offset Address | Block Number in EEBLOCK | Offset Number in EEOFFSET |
| :--- | :--- | :--- |
| 0x000~0x03F | 0 | 0~15 |
| 0x040~0x07F | 1 | 0~15 |
| 0x080~0x0BF | 2 | 0~15 |
| 0x0C0~0x0FF | 3 | 0~15 |
| 0x100~0x13F | 4 | 0~15 |
| 0x140~0x17F | 5 | 0~15 |
| 0x180~0x1BF | 6 | 0~15 |
| 0x1C0~0x1FF | 7 | 0~15 |
| 0x200~0x23F | 8 | 0~15 |
| 0x240~0x27F | 9 | 0~15 |
| 0x280~0x2BF | 10 | 0~15 |
| ...... | ...... | ...... |
| 0x7C0~0x7FC | 31 | 0~15 |

## 6.7.3 Three Kinds of System Header Files in TM4C123GH6PM MCU System

Generally there are three kinds of different system header files widely used for TM4C123GH6PM MCU programming development. They can be divided into different categories based on their functions and implementations:

- The Register Driver Definitions Header File tm4c123gh6pm.h.
- The CMSIS Cortex™-M4 Peripheral Hardware Layer Header File TM4C123GH6PM.h.
- System header files for all internal peripherals and system control devices, such as gpio.h for GPIO Ports, Flash.h for flash memory, eeprom.h for the EEPROM, and timer.h for the system timers.

These header files defined different macros for registers, interfaces, and control parameters used for all peripheral devices and system controls. Let's have a clear picture about these files by taking a closer look at them one by one.

### 6.7.3.1 The Register Driver Definitions Header File TM4C123GH6PM.h

The header file tm4c123gh6pm.h provides a complete set of definitions for all registers used in this system. This definition is achieved by mapping each register to its memory map address in the TM4C123GH6PM MCU on-chip memory system. As we discussed in Section 5.4.1.1.2 in Chapter 5, this header file defined all registers and control parameters used in all peripheral and system control devices. All macros defined for registers in this file are directly addresses-mapped, which means that each register is defined as an address or a pointer. Then each register can be assigned with each value directly by using the assignment symbol (=) in the user's programs. For example, the DATA register of the GPIO Port F can be defined as: #define GPIO_PORTF_DATA_R (*((volatile uint32_t *)0x400253FC)). In this way, the DATA register in the Port F is defined as a macro GPIO_PORTF_DATA_R and the user can directly assign any valid value to this register with assignment symbol, like GPIO_PORTF_DATA_R = 0x8. This assignment assigns a value of 0x8 to the DATA register of GPIO Port F.

### 6.7.3.2 The CMSIS Cortex™-M4 Peripheral Hardware Layer Header File TM4C123GH6PM.h

As we discussed in Section 5.4.11.3 in Chapter 5, this header file defined all registers and control parameters as structure and structure pointers. This means that all registers are grouped into different structures based on their functions and their categories. For example, all GPIO control registers, including registers used by each GPIO Port (Ports A–F), are integrated into a structure GPIOA_Type. Then each GPIO Port is further defined as a pointer based on this GPIO_Type structure. The user can directly access each register for the selected GPIO Port by using the structure pointer to point to the selected register inside the structure. For example, to access the GPIO Port F Direction register, one can use GPIOF->DIR to do this accessing. When using this header file, one can access each register by using this pointer operator only. Also, one can assign any valid value directly to each register with the assignment symbol (=). To assign the GPIO Port B Digital Enable register with a value of 0xF, one can use GPIOB->DEN = 0xF.

### 6.7.3.3 System Header Files for All Internal Peripherals and System Control Devices

Unlike the above two system header files, these header files are categorized into different files based on the peripherals they belong to. Generally, each peripheral or a group of peripherals that have the similar control functions have its own header files, and these header files can be divided into two header files. One is the direct definitions for all registers used for that peripheral, and another one is the hardware mapping definitions for each register used for that device. For example, all definitions related to GPIO Ports are defined in the gpio.h and the hw_gpio.h header files. All definitions related to EEPROM control registers are defined in the eeprom.h and the hw_eeprom.h header files. Each registers is defined as a constant in these files, and the user cannot directly assign any valid value to these registers with these header files since they are defined as constants, not addresses. In order to assign any valid value to these registers, one must use a macro HWREG(x), which is defined in the system header file hw_types.h, to redefine these registers as addresses or pointers. Then one can directly assign valid values to those register macros. The macro HWREG(x) is defined as

#define HWREG(x) (*((volatile uint32_t *)(x)))

For example, the EEPROM Read Write Register (EERDWR) is defined as a constant in the header file hw_eeprom.h as:

#define EEPROM_EERDWR 0x400AF010

In order to assign any valid value to this register, one must use the HWREG(x) macro to convert this constant to an address or a pointer, and then assign a value of 0x3F, like

HWREG(EEPROM_EERDWR)=0x3F

Regularly these header files are used to support the single peripheral involved in the TivaWare™ Peripheral Driver Library.

When using these header files to build the users' projects, the following points must be noted:

- 1. All these three header files are exclusive, which means that you can only use one of them but you cannot use any two of them together in a project at the same time since all macros for registers are defined in different ways in each header file. The compiler would be confused if you use any two of these header files for a same project at the same time since each register has been defined in different ways in these files, and the compiler does not know which macro it should use.

- 2. Both tm4c123gh6pm.h and TM4C123GH6PM.h header files defined all registers used for all peripherals and system control devices in the TM4C123GH6PM MCU system. You cannot use these two header files together in a project because they provided different definitions for all registers. Also, the compiler cannot distinguish these two header files since they have the same name with different cases. When using normal register mapping, one can use the first header file to access each register based on its address. When using the structure pointer to access register, one should use the second header file.

- 3. When accessing a single peripheral, it is recommended to use the third kind of header files to make the volume of the project small. Generally one should use two header files; one is the normal header file and the other one is the hardware-mapping header file with the hw_ prefix fixed for that peripheral.

Next let's take a look at how to enable the EEPROM module in the Run mode and how to reset the EEPROM module to enable it to recover from some error status.

### 6.7.3.4 Enable the EEPROM Module in Run Mode and Reset EEPROM

To enable the EEPROM to perform its role in the proper way, the EEPROM module must be configured or enabled to work in the Run mode. When enabled, the module is provided a clock and accesses to module registers are allowed. When disabled, the clock is disabled to save power and accesses to module registers generate a bus fault.

The EEPROMRunMode ClockGating Control (RCCEEPROM) register, whose memory mapping address is 0x400FE658, provides this enable function for the EEPROM. This is a 32-bit register; however, only bit[0], or bit R0, on this register is used. The EEPROM module is enabled when this bit is set to 1. Otherwise the EEPROM is disabled if this bit is cleared to 0. The macros for this register, SYSCTL_RCGCEEPROM, and the bit R0, SYSCTL_RCGCEEPROM_R0, are defined in the system header file hw_sysctl.h.

If the EEPROM experienced some wrong operations, some bits on the EEPROM Support Control and Status (EESUPP) register, such as PRETRY and ERETRY, will be set to indicate this situation and ask the processor to retry the previous operations. In order to recover from these possible error processes, a reset operation is necessary to make the EEPROM to return to the original status.

The EEPROM Software Reset (SREEPROM) register, whose memory mapping address is 0x400FE558, provides this EEPROM software reset function. This is a 32-bit register; however, only bit[0], or bit R0, on this register is used. To reset the EEPROM via software, a two-step operation is needed:

- 1. First the bit R0 on the SREEPROM register needs to be set to 1.

- 2. Then the bit R0 on the SREEPROM register needs to be cleared to 0.
