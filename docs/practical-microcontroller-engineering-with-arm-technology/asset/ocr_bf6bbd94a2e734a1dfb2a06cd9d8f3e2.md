Since only the upper 3 bits is used for each segment, the available priority levels for group 0 priority register NVIC_PRIO_R are:

+   - 0x00, 0x20, 0x40, 0x60, 0x80, 0xA0, 0xC0 and 0xE0 for segment 1 (GPIO Port A).
+   - 0x00000, 0x20000, 0x40000, 0x60000, 0x80000, 0xA0000, 0xC0000 and 0xE0000 for segment 2 (GPIO Port B).
+   - 0x0000000, 0x200000, 0x400000, 0x600000, 0x800000, 0xA00000, 0xC00000 and 0xE00000 for segment 3 (GPIO Port C).
+   - 0x00000000, 0x20000000, 0x40000000, 0x60000000, 0x80000000, 0xA0000000, 0xC0000000 and 0xE0000000 for segment 4 (GPIO Port D).

During the programming process, users can directly use various macros defined for all Priority Level Registers, NVIC_PRI0_R~NVC1_PRI34_R, in their program to access them to perform priority level configurations for selected peripherals.

# 5.3.2.2 The NVIC Interrupt Set Enable Registers

All NVIC registers can be fully accessed from privileged mode, but interrupts can be pended while they are in the unprivileged mode by enabling the Configuration and Control (CFGCTRL) register. Any other unprivileged mode access may cause a bus fault.

In TM4C123GH6PM MCU system, the NVIC provides five Interrupt Set Enable Registers, EN0~EN4. The symbolic definitions or macros for these registers are NVIC_EN0_R~NVIC_EN4_R.

All these five Set Enable Registers are 32-bit registers. Except for EN4, all other Set Enable Registers use the full length, 32 bits, to enable related peripherals. These registers, EN0~EN4, use single bit, or bit by bit, to enable related peripheral with the following functions:

+   - NVIC_EN0_R: Provides 32 bit-by-bit enable control ability to 32 peripherals whose IRO numbers are 0~31 (see Table 5.10 for IRQ numbers). This means that bit 0 controls the peripheral whose IRO number is 0 (GPIO Port A), bit 1 controls the peripheral whose IRO number is 1 (GPIO Port B), and bit 31 controls the peripheral whose IRO number is 31 (GPIO Port G).
+   - NVIC_EN1_R: Provides 32 bit-by-bit enable control ability to 32 peripherals whose IRO numbers are 32~63.
+   - NVIC_EN2_R: Provides 32 bit-by-bit enable control ability to 32 peripherals whose IRO numbers are 64~95.
+   - NVIC_EN3_R: Provides 32 bit-by-bit enable control ability to 32 peripherals whose IRO numbers are 96~127.
+   - NVIC_EN4_R: Provides 11 bit-by-bit enable control ability to 10 peripherals whose IRO numbers are 128~138.

These registers are only used to set enables to related peripherals by writing 1 to the related bits. Writing zeros to any bits has no effects. To disable any peripherals, one needs to use the corresponding bits in the NVIC Clear Enable Registers, NVIC_DIS0_R through NVIC_DIS4_R.

Each bit on the Set Enable Register is to enable one peripheral, and the bit number is equal to the IRO number of the peripheral to be enabled. For example, to enable the