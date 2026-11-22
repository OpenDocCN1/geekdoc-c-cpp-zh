
Table 7.27. Bit-field value and its function for PWM interrupt status and clear register.

| Bit | Name | Reset | Function |
|---|---|---|---|
| 31:6 | Reserved | 0 | Reserved |
| 5 | INTCMPBD | 0 | Interrupt Status for Counter = PWMnCMPBD Down.
0: No interrupt has occurred or the interrupt is masked.
1: The INTCMPBD bits in the PWMnINTs and PWMnINTEN registers are set, providing an interrupt to the interrupt controller.
This bit is cleared by writing a 1 to the INTCMPBD bit in this register. Clearing this bit also clears the INTCMPBD bit in the PWMnRIS register. |
| 4 | INTCMPBU | 0 | Interrupt Status for Counter = PWMnCMPBU Up.
0: No interrupt has occurred or the interrupt is masked.
1: The INTCMPBU bits in the PWMnINTs and PWMnINTEN registers are set, providing an interrupt to the interrupt controller.
This bit is cleared by writing a 1 to the INTCMPBU bit in this register. Clearing this bit also clears the INTCMPBU bit in the PWMnRIS register. |
| 3 | INTCPAD | 0 | Interrupt Status for Counter = PWMnCMPA Down.
0: No interrupt has occurred or the interrupt is masked.
1: The INTCPAD bits in the PWMnINTs and PWMnINTEN registers are set, providing an interrupt to the interrupt controller.
This bit is cleared by writing a 1 to the INTCPAD bit in this register. Clearing this bit also clears the INTCPAD bit in the PWMnRIS register. |
| 2 | INTCMPAU | 0 | Interrupt Status for Counter = PWMnCMPA Up.
0: No interrupt has occurred or the interrupt is masked.
1: The INTCMPAU bits in the PWMnINTs and PWMnINTEN registers are set, providing an interrupt to the interrupt controller.
This bit is cleared by writing a 1 to the INTCMPAU bit in this register. Clearing this bit also clears the INTCMPAU bit in the PWMnRIS register. |
| 1 | INTCNTLOAD | 0 | Interrupt Status for Counter = PWMnLOAD.
0: No interrupt has occurred or the interrupt is masked.
1: The INTCNTLOAD bits in the PWMnRIS and PWMnINTEN registers are set, providing an interrupt to the interrupt controller.
This bit is cleared by writing a 1 to the INTCNTLOAD bit in this register. Clearing this bit also clears the INTCNTLOAD bit in the PWMnRIS register. |
| 0 | INTCNTZERO | 0 | Interrupt Status for Counter = 0.
0: No interrupt has occurred or the interrupt is masked.
1: The INTCNTZERO bits in the PWMnRIS and PWMnINTEN registers are set, providing an interrupt to the interrupt controller.
This bit is cleared by writing a 1 to the INTCNTZERO bit in this register. Clearing this bit also clears the INTCNTZERO bit in the PWMnRIS register |

- The larger the PWM Clock Divider (PWMDIV) value in PWMCC register, the longer the system delay is to clear the interrupt.

Finally let's take a look at the fault source register.

## 7.6.3.14 PWM Fault Source n Register (PWMFLTSRCn)

These registers, PWM0FLTSRC0~PWM3FLTSRC0, are 32-bit registers but only the lower 2 bits (FAULT1 and FAULT0) are used. These registers specify which fault pin inputs are used to generate a fault condition. Each bit in these registers indicates whether the corresponding fault pin is included in the fault condition. All enabled fault pins are ORed together to form the PWMnFLTSRC0 portion of the fault condition.

The PWMnFLTSRC0 fault condition is then ORed with the PWMnFLTSRC1 fault condition to generate the final fault condition for the PWM generator. If the FLTSRC bit in

## PWM Fault Source n Register

![](img/29c1e26d256d271a32813b5132218e81_537_0.png)

Figure 7.40. Bit fields in the PWM Fault Source n register.

Table 7.28. Bit-field value and its function for the PWM fault source register.

| Bit | Name | Reset | Function |
|---|---|---|---|
| 31:2 | Reserved | 0x0 | Reserved |
| 1 | FAULT1 | 0 | FAULT 1 Input. 0: The FAULT1 signal is suppressed and cannot generate a fault condition. 1: The FAULT1 signal value is ORed with all other fault condition generation inputs (Faultn signals and digital comparators). The FLTSRC0 bit in the PWMnCTL register must be set for this bit to affect fault condition generation. |
| 0 | FAULT0 | 0 | FAULT 0 Input. 0: The FAULT0 signal is suppressed and cannot generate a fault condition. 1: The FAULT0 signal value is ORed with all other fault condition generation inputs (Faultn signals and digital comparators). The FLTSRC0 bit in the PWMnCTL register must be set for this bit to affect fault condition generation. |

the PWMnCTL register is clear, only the Fault0 signal affects the fault condition generated. Otherwise, sources defined in PWMnFLTSRC0 and PWMnFLTSRC1 affect the fault condition generated.

The bit-field values for these registers are shown in Figure 7.40. The bit-field value and related function of these registers are shown in Table 7.28.

At this point, we have finished our discussion about most popular and widely used registers in PWM generators. Each PWM module contains four PWM generators or generator blocks, and each block has its own independent register ranging from PWM0 to PWM3. For example, for the PWM generator control registers, each block has its own control register, such as PWM0CTL for block 0, PWM1CTL for block 1, PWM2CTL for block 2, and PWM3CTL for block 3.

Now let's have a global picture about the PWM module with its architecture and structure.

## 7.6.4 PWM Module Architecture and Functional Block Diagram

Figure 7.41 shows a functional block diagram of the PWM modules used in the TM4C123GH6PM MCU system.

The entire PWM module is composed of the following components:

- Control and Status Block
- PWM Generator Blocks
- Output Control Block
- Interrupt Control Block

![](img/29c1e26d256d271a32813b5132218e81_538_0.png)

Figure 7.41. Architecture and functional block diagram of PWM module. (Reprinted with the permission of the Texas Instruments Incorporated.)

We have provided detailed discussion about the PWM generator blocks, and now let's concentrate on the rest three blocks.

### 7.6.4.1 The Control and Status Block

This block provides the global or master controls to all four PWM generators and monitors the running status of them. This block is driven by a system clock as the clock source. Generally, the PWM module has two kinds of clock sources to be used:

- The system clock
- A pre-divided system clock

The clock source can be selected by programming the USEPWMDIV bit in the Run-Mode Clock Configuration (RCC) register. The PWMDIV bit field specifies the divisor of the System Clock that is used to create the PWM Clock.

The control functions in this block are provided by four registers:

- PWM Master Control Register (PWMCTL)
- PWM Timer Base Synchronous Register (PWMSYNC)
- PWM Status Register (PWMSTATUS)
- PWM Peripheral Properties Register (PWMPP)

Let's take a closer look at these registers one by one. First let's have a closer look at the Run-Mode Clock Configuration (RCC) register.

![](img/29c1e26d256d271a32813b5132218e81_539_0.png)

Figure 7.42. Bit fields in the Run-Mode Clock Configuration (RCC) register. (Reprinted with the permission of the Texas Instruments Incorporated.)

Table 7.29. The PWMDIV and its function in RCC register.

| Bit | Name | Reset | Function |
| :--- | :--- | :--- | :--- |
| 31:28 | Reserved | 0x0 | Reserved |
| 19:17 | PWMDIV | 0x7 | PWM Unit Clock Divider. 000: /2; 001: /4; 010: /6; 011: /8; 100: /10; 101: /12; 110: /14; 111: /16 (default) |

### 7.6.4.1.1 The Run-Mode Clock Configuration Register (RCC)

We have discussed this register in Section 2.6.4.4 in Chapter 2. In this section, we only concentrate on the bit field PWMDIV in this register.

Figure 7.42 shows the bit fields on this register. The PWMDIV bit field includes bits 19~17. Table 7.29 shows this bit field and its function. After a system reset operation, the default value for this bit field is 0x7, which means that the PWM clock source is the system clock that is divided by 64.

### 7.6.4.1.2 The PWM Master Control Register (PWMCTL)

This register is a master control register used to control four PWM generator blocks. Each of the two PWM modules has an independent PWMCTL register, which is mainly used to control the updating and synchronizing of four PWM generator blocks. Although this is a 32-bit register, only the lower 4 bits are used and each bit is used to control one PWM generator block.

The bit-field values of this register are shown in Figure 7.43.

The bit-field function for each related PWM generator is similar. When the bit is 0, it means that no updating or synchronizing action is needed for the selected PWM generator. If the bit is 1, it indicates that any updating to a load or comparator register in the related PWM generator is applied the next time the corresponding counter becomes zero.

The bit GLOBALSYNC0 is for the PWM Generator 0 block, GLOBALSYNC1 is for the PWM Generator 1 block, and so on.

### 7.6.4.1.3 The PWM Timer Base Synchronous Register (PWMSYNC)

Similar to the PWM Master Control register, each PWM module has an independent PWM Timer Base Synchronous (PWMSYNC) register. The lower 4 bits on this register are used to control 4 PWM generator blocks.

![](img/29c1e26d256d271a32813b5132218e81_539_1.png)

Figure 7.43. Bit fields in the PWM Master Control register.
