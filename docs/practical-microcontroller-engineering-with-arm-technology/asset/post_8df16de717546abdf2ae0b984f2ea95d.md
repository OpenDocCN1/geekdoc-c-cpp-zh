
| Memory Mapping Address: 0x400FE108 | Bit Number |
|---|---|
| 31 ... 16 ... 13 ... 5 4 3 2 1 0 | |
| RCGC2 | USB0 | UDMA | PORTF | PORTC | PORTB | PORTA | PORTA |
| Not Used for Bits 31 ~ 17, 14 ~ 15, 6 ~ 12 | 5 4 3 2 1 0 Pin Number |
| The value on each bit, bits 0 ~ 5 (PORTA - PORTF) = { 0: PORTF is Disabled with No clock connected. 1: PORTF is Enabled with a System clock connected. } |

Figure 4.28. The bit number and bit function of the RCGC2 register.

provides the same capability as the Run Mode Clock Gating Control Register 2 (RCGC2) register did.

Because of the similar functionality between the RCGCGPIO and RCGC2 registers, we used the latter in this example to initialize the GPIO Port F. Figure 4.28 shows an illustration for the bit number and bit function of this register. The memory mapping address of this register in the On-Chip memory map is 0x400FE108.

Recall that in Section 2.6.2 in Chapter 2, we discussed the On-Chip memory map for the microcontroller TM4C123GH6PM. It can be found from Table 2.5 that the memory addresses ranging from 0x400FE000 to 0x400FEFFF are used to store System Control related registers. All System Control registers, including the RCGC0~RCGC2 clock gating control registers, are located in this space range.

Each bit on this register, including bits 16, 13, and 5~0, controls one peripheral device. If the associated bit is set to 1, the related peripheral connected to the corresponding pin is enabled and a system clock is connected or gated. Otherwise if a bit is reset to 0, the peripheral connected to the corresponding pin is disabled and no clock can be set.

It can be found from Figure 4.28 that a binary sequence, 00100000B, or a hexadecimal number of 0x20, can be used to enable the PORTF (bit 5 in the RCGC2) and set a clock connection to that port.

## 4.5.7.2.2.2 The GPIO Ports and Port Control Registers

Recall that in Section 2.6.3.3 in Chapter 2, we introduced the GPIO module used in TM4C123GH6PM MCU. Each GPIO Port contains more than 30 32-bit control registers. However, most of the time we only need to use several of them to perform our peripheral control functions. In this example project, we only need to use three registers related to the GPIO PORTF:

- 1. PORTF Data Register (GPIO_PORTF_DATA_R).
- 2. PORTF Direction Register (GPIO_PORTF_DIR_R).
- 3. PORTF Digital Enable Register (GPIO_PORTF_DEN_R).

Although the registers used in each GPIO Port are 32-bit, only the lowest 8 bits are used, in which each bit is corresponding to each pin, as shown in Figure 4.29.

When working in the Advanced Peripheral Bus (APB) aperture, the memory mapping addresses for these registers are

- PORTF DATA Register (GPIO_PORTF_DATA_R): 0x400253FC
- PORTF Direction register (GPIO_PORTF_DIR_R): 0x40025400
- PORTF Digital Enable register (GPIO_PORTF_DEN_R): 0x4002551C

![](img/29c1e26d256d271a32813b5132218e81_253_0.png)

### Figure 4.29. The structure of GPIO Port registers.

Figure 4.30 shows the bit number and bit function for these three registers.

![](img/29c1e26d256d271a32813b5132218e81_253_1.png)

### Figure 4.30. Bit number and function of three registers related to PORTF.

The functions of three registers are as follows: The DATA Register is used to transfer data between the processor and the Port F; the Direction Register is used to define the transferring direction, either input or output, for the data to be transferred in the DATA Register; and the Digital Enable Register is used to enable desired bits in the DATA Register to be transferred.

When using these registers, the following points should be noted:

- The GPIO DATA Register is used to store an 8-bit input or an output data. Although this is a 32-bit register, only the lowest 8 bits are used with one bit matching to one pin as shown in Figure 4.30. Each bit (pin) in this register can be operated separately; in other words, each bit can be read out or written in and can be set up as an input or output bit (pin) separately by configuring the GPIO Direction Register

- The GPIO Direction Register is used to define the data transferring direction, either input or output, for each bit in the DATA Register. A 0 in a bit in this register indicates that the corresponding pin in the DATA Register is an input pin, and a 1 in a bit in this register means that the corresponding pin in the DATA Register is an output pin.

- The GPIO Digital Enable Register is to enable digital input/output function for each bit in the DATA Register. Generally after a system reset, most GPIO pins are configured as GPIO pins and all of them are set to tri-state or disabled. This means that most GPIO pins cannot perform either input or output functions after a reset. In order to enable desired pins to work as input or output pins, the corresponding bits on this Digital Enable Register must be set to 1 as shown in Figure 4.30. However, in some special cases, some GPIO pins can be configured to work for special external peripherals, such as UART0, SSI0, and I2C0, after a system reset, and this is determined by the special setup by some registers, such as GPIO Port Control Register (GPIOCTL) and GPIO Commit Register (GPIO_CR). More details about these functions can be found in Section 2.6.3.4 in Chapter 2.

Now that we have a clear picture about these registers, let's start to define these registers in our software to use them to run our sample project.

## 4.5.7.2.3 The Symbolic Definitions and Macros

The #define statements used by the Direct Register Access model follow a naming convention that makes it easier to know how to use a particular symbolic definition. The rules are as follows:

- Symbolic definitions that end in _R are used to access the value of a register. For example, GPIO_PORTF_DATA_R is used to access the DATA register in the GPIO PORTF.

- Symbolic definitions that end in _M represent the mask for a multi-bit field in a register.

- Symbolic definitions that end in _S represent the number of bits to shift a value in order to align it with a multi-bit field. These values match the macro with the same base name but ending with _M.

- All other symbolic definitions represent the value of a bit field.

- All register name symbolic definitions start with the module (port) name and instance number. For example, the GPIO is for the GPIO module, and it is followed by the name of the register as it appears in the data sheet, such as the PORTF DATA register in the data sheet resulting in GPIO_PORTF_DATA_R.

- All register bits fields start with module name, followed by the register name, and is then followed by the bit field name as it appears in the data sheet. For example, the SCR bit field in the CR0 register in the SSI module is identified by SSI_CR0_SCR. In the case where the bit field is a single bit, there is nothing further. For example, SSI_CR0_SPI is a single bit in the CR0 register. If the bit field is more than one bit, there a mask value _M and either (a) a shift _S if the bit field contains a number or (b) a set of enumerations if not.

The GPIO modules have many registers that do not have bit field definitions. For those registers, the register bits represent the individual GPIO pins. Therefore the bit 0 in these registers corresponds to the Px0 pin on the port, where x represents a GPIO module letter, such as A for PORTA and B for PORTB, and bit 1 corresponds to the Px1 pin, and so on.

A complete register symbolic definitions or macros for the TM4C123GH6PM MCU can be found in the related system header file provided by the TivaWare™ for C Series

### Table 4.25. The RCGC2 and GPIO Port F related registers in APB bus aperture.

| SYSCTL/GPIO Register | Base Address | Offset | Full Address | SW Symbolic Definition |
|---|---|---|---|---|
| RCGC2 Register | 0x400FE0000 | 0x108 | 0x400FE108 | SYSCTL_RCGC2_R |
| GPIO Port F Direction Register | 0x400250000 | 0x400 | 0x40025400 | GPIO_PORTF_DIR_R |
| GPIO Port F DEN Register | 0x400250000 | 0x51C | 0x4002551C | GPIO_PORTF_DEN_R |
| GPIO Port F DATA Register | 0x400250000 | 0x3FC | 0x400253FC | GPIO_PORTF_DATA_R |

software package. In most applications, it should be located in the folder inc/tm4c123gh6pm.h that is under the folder C:\ti\TivaWare_C_Series-2.0.1.11577 in your host computer.

Table 4.25 shows all registers, including their names, base address, offset, and software symbolic definitions or macros, to be used in this sample project.

Figure 4.31 shows a header file that contains all symbolic definitions for these registers used in our sample project based on defined items listed in Table 4.25.

As we mentioned in Section 4.5.6.2.2.1, the Run Mode Clock Gating Control Register 2 (RCGC2), whose memory mapping address is 0x400FE108, can be used to setup the clock for the GPIO Port F and enable this port by setting a 1 to the bit 5 in this register (refer to Figure 4.28). This is equivalent to writing 0x20 to this register.

The coding line 6 in Figure 4.31 is used to define the RCGC2 register as a symbolic register, SYSCTL_RCGC2_R, and assign its mapping address 0x400FE108 to it. Line 7 is to define a constant SYSCTL_RCGC2_GPIOF whose value is 0x20, and the bit 5 (PORTF) in the register RCGC2 would be set to 1 if this constant is assigned to the RCGC2 register to connect the system clock and enable the GPIO PORTF.

Similarly, in the coding lines 9, 10, and 11, three GPIO PORTF-related registers are defined with GPIO_PORTF_DIR_R (PORTF Direction Register), GPIO_PORTF_DEN_R (PORTF Digital Enable Register), and GPIO_PORTF_DATA_R (PORTF Data Register), with related memory mapping addresses based on the addresses and symbolic definitions listed in Table 4.25.

## 4.5.7.2.4 The Programming Operations for Symbolic Definitions

To use those symbolic definitions to access each register and perform some data assignment operations

```
//**********************************************************************
// MyProject.h -- Header file for the sample project MyProject.c
//**********************************************************************
// System Control registers (SYSCTL)
#define SYSCTL_RCGC2_R        (*((volatile uint32_t *)0x400FE108))
#define SYSCTL_RCGC2_GPIOF    0x00000020 // Port F Clock Gating Control
// GPIO registers (PORTF)
#define GPIO_PORTF_DIR_R      (*((volatile uint32_t *)0x40025400))
#define GPIO_PORTF_DEN_R      (*((volatile uint32_t *)0x4002551C))
#define GPIO_PORTF_DATA_R     (*((volatile uint32_t *)0x400253FC))
```

### Figure 4.31. The symbolic definitions or macros for registers used in the sample project.
