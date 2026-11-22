2. The CMSIS Cortex-M4 Peripheral Hardware Layer Header File for TM4C123GH6PM. This header file is named TM4C123GH6PM.h.

Basically, both header files provide different definitions for all system components used in the TM4C123GH6PM MCU system. The Register Driver Definitions header file defined a set of macros for all registers used in this system with their corresponding memory mappings. The Peripheral Hardware Layer header file defined a set of structures for all peripherals and a set of interrupt type (IRQn_Type) structure.

First let's have a brief discussion about these two header files.

# 5.4.1.1.2 The Register Driver Definition Header File in the TivaWare™ Software Package

The Register Driver Definitions header file tm4c123g6pm.h provides a complete set of definitions for all registers used in this system. This definition is achieved by mapping each register to its memory map address in the TM4C123GH6PM MCU on-chip memory system.

After these definitions, the users can directly use these macros in their program to access and configure each register. A set of interrupt numbers is also defined for all peripherals used in the system. Figure 5.10 shows a piece of definitions for the GPIO Port A in the tm4c123g6pm.h header file.

# 5.4.1.1.3 The CMSIS Cortex-M4 Peripheral Layer Header File for TM4C123GH6PM

The TivaWare™ for C Series Software also provides a CMSIS Cortex-M4 Peripheral Layer header file for the TM4C123GH6PM MCU system to support users to develop their applications in the CMSIS Core environment. This header file defined each peripheral as a

```
#define GPIO_PORTA_DATA_BITS_R    (((volatile uint32_t *)0x40004000))
#define GPIO_PORTA_DATA_R         (*((volatile uint32_t *)0x400043FC))
#define GPIO_PORTA_DIR_R          (*((volatile uint32_t *)0x40004400))
#define GPIO_PORTA_IS_R           (*((volatile uint32_t *)0x40004404))
#define GPIO_PORTA_IBE_R          (*((volatile uint32_t *)0x40004408))
#define GPIO_PORTA_IEV_R          (*((volatile uint32_t *)0x4000440C))
#define GPIO_PORTA_IM_R           (*((volatile uint32_t *)0x40004410))
#define GPIO_PORTA_RIS_R          (*((volatile uint32_t *)0x40004414))
#define GPIO_PORTA_MIS_R          (*((volatile uint32_t *)0x40004418))
#define GPIO_PORTA_ICR_R          (*((volatile uint32_t *)0x4000441C))
#define GPIO_PORTA_AFSEL_R        (*((volatile uint32_t *)0x40004420))
#define GPIO_PORTA_DR2R_R         (*((volatile uint32_t *)0x40004500))
#define GPIO_PORTA_DR4R_R         (*((volatile uint32_t *)0x40004504))
#define GPIO_PORTA_DR8R_R         (*((volatile uint32_t *)0x40004508))
#define GPIO_PORTA_ODR_R          (*((volatile uint32_t *)0x4000450C))
#define GPIO_PORTA_PUR_R          (*((volatile uint32_t *)0x40004510))
#define GPIO_PORTA_PDR_R          (*((volatile uint32_t *)0x40004514))
#define GPIO_PORTA_SLR_R          (*((volatile uint32_t *)0x40004518))
#define GPIO_PORTA_DEN_R          (*((volatile uint32_t *)0x4000451C))
#define GPIO_PORTA_LOCK_R         (*((volatile uint32_t *)0x40004520))
#define GPIO_PORTA_CR_R           (*((volatile uint32_t *)0x40004524))
#define GPIO_PORTA_AMSEL_R        (*((volatile uint32_t *)0x40004528))
#define GPIO_PORTA_PCTL_R         (*((volatile uint32_t *)0x4000452C))
#define GPIO_PORTA_ADCCTL_R       (*((volatile uint32_t *)0x40004530))
#define GPIO_PORTA_DMACTL_R       (*((volatile uint32_t *)0x40004534))
```

Figure 5.10. The definitions for the GPIO Port A in the Register Definition header file.