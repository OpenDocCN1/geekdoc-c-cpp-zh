For example, determine the bit-band alias addresses for the following bits at the bit-band regions: (1) bit[2] of the bit-band region at 0x20000FFD, (2) bit[5] of the bit-band region at 0x20000222, and (3) bit[3] of the bit-band region at 0x20007890.

+   1. Bit-band alias = 0x20000000 + (0xFFD x 32) + (2 x 4) = 0x2001FFA8.
+   2. Bit-band alias = 0x22000000 + (0x2222 x 32) + (5 x 4) = 0x22044454.
+   3. Bit-band alias = 0x22000000 + (0x7890 x 32) + (3 x 4) = 0x2201F02C.

Based on these results, the bit[0] of the alias word at 0x2001FFA8 maps to bit[2] of the bit-band region at 0x20000FFD, the bit[0] of the alias word at 0x22044454 maps to bit[5] of the bit-band region at 0x20002222, and the bit[0] of the alias word at 0x2201F02C maps to bit[3] of the bit-band region at 0x20007890.

# 6.4.4 Bit-Band Operations for Different Data Sizes

The bit-band operations are not only limited to map each bit in the bit-band region to a word in the bit-band alias region, but are also available to map bits in the bit-band region to bytes and half-words in the bit-band alias region. For example, when a byte or a half-word access instruction, such as LDRB/STRB or LDRH/STRH, is used to access a bit-band alias region, the accesses generated to the bit-band region will be in byte size or in half-word size.

Refer to the bit mapping example shown in Figure 6.16. For the first mapping, the bit [0] of the alias word at 0x22000000 maps to bit[0] of the bit-band byte at 0x20000000. In fact, this can be considered as the bit[0] of the alias byte at 0x22000000 maps to bit[0] of the bit-band region at 0x20000000. You can also consider that the bit[0] of the alias half-word at 0x22000000 ~ 0x22000001 maps to bit[0] of the bit-band region at 0x20000000.

# 6.4.5 Bit-Band Operations Built in C Programs

Since the bit-band operations belong to special features used in the assembly instructions in the Cortex®-M4 MCU system, this feature cannot be recognized by any high-level language, such as C/C++. The C/C++ compiler does not know that the same memory space can be accessed by using two different mapping regions, the bit-band region and the bit-band alias region. Also, the compiler cannot convert from a bit-band region to the related bit-band alias region. In order to use the bit-band feature in C/C++, the easiest way is to declare the memory addresses related to the bit-band region and bit-band alias region separately.

For example, you can declare the SRAM bit-band region and bit-band alias region as two separate base addresses as shown in Figure 6.17.

The first declaration is to define a normal SRAM memory address starting at 0x20000000. The data type is a volatile 32-bit pointer. The volatile property is used to inform the compiler that the data value in this memory address can be changed and that each time a variable is accessed, the memory location is accessed instead of a copy of the data inside the processor.

The second through the fourth declarations define bit-band alias addresses. The first two assignments are for normal memory operations, but the last two assignments used the bit-band alias addresses to set the bits values.