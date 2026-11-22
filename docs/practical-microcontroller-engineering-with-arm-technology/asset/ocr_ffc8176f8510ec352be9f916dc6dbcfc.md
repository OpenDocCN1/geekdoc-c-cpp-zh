![](bbox=[0.18, 0.08, 0.92, 0.2])

Figure 7.42. Bit fields in the Run-Mode Clock Configuration (RCC) register. (Reprinted with the permission of the Texas Instruments Incorporated.)

# Table 7.29. The PWMDIV and its function in RCC register.

| Bit | Name | Reset | Function |
| :--- | :--- | :--- | :--- |
| 31:28 | Reserved | 0x | Reserved |
| 19:17 | PWMDIV | 0x7 | PWM Unit Clock Divider. 000: /2; 001: /4; 010: /6; 011: /8; 100: /10; 101: /12; 110: /14; 111: /16 (default) |

# 7.6.4.1.1 The Run-Mode Clock Configuration Register (RCC)

We have discussed this register in Section 2.6.4.4 in Chapter 2. In this section, we only concentrate on the bit field PWMDIV in this register.

Figure 7.42 shows the bit fields on this register. The PWMDIV bit field includes bits 19~17. Table 7.29 shows this bit field and its function. After a system reset operation, the default value for this bit field is 0x7, which means that the PWM clock source is the system clock that is divided by 64.

# 7.6.4.1.2 The PWM Master Control Register (PWMCTL)

This register is a master control register used to control four PWM generator blocks. Each of the two PWM modules has an independent PWMCTL register, which is mainly used to control the updating and synchronizing of four PWM generator blocks. Although this is a 32-bit register, only the lower 4 bits are used and each bit is used to control one PWM generator block.

The bit-field values of this register are shown in Figure 7.43.

The bit-field function for each related PWM generator is similar. When the bit is 0, it means that no updating or synchronizing action is needed for the selected PWM generator. If the bit is 1, it indicates that any updating to a load or comparator register in the related PWM generator is applied the next time the corresponding counter becomes zero.

The bit GLOBALSYNC0 is for the PWM Generator 0 block, GLOBALSYNC1 is for the PWM Generator 1 block, and so on.

# 7.6.4.1.3 The PWM Timer Base Synchronous Register (PWMSYNC)

Similar to the PWM Master Control register, each PWM module has an independent PWM Timer Base Synchronous (PWMSYNC) register. The lower 4 bits on this register are used to control 4 PWM generator blocks.

![](bbox=[0.18, 0.84, 0.92, 0.9])

Figure 7.43. Bit fields in the PWM Master Control register.