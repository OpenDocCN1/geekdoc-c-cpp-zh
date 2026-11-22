____ 8. This 2-KB EEPROM array can be considered and accessed in 32 blocks of 16-word space with each block containing 16 words (32 x 16 x 4 Bytes = 2 KB).

____ 9. When the WORKING bit (bit[0]) in the EEDONE register is changed from 1 to 0, an EEPROM operation is done and the ERIS bit in the FCRIS register is set to 1 to generate an interrupt that can be sent to the NVIC to be processed.

____ 10. A bit-band region maps each word in a bit-band alias region to a single bit or the Least Significant Bit (LSB) in the bit-band region. Since each word contains 32 bits, the 1-MB bit-band region can be mapped to 32-MB bit-band alias regions.

# II. Multiple Choices

1. Which of the following buses can be used to access memory or peripheral devices in parallel?
a. ICode Bus, DCode Bus, System Bus, PPB
b. DCode Bus, System Bus, PPB, AHB
c. ICode Bus, DCode Bus, System Bus, AHB, PPB
d. None of the above

2. Which of the following units is an optional device in the Cortex™-M4 processor?
a. NVIC
b. SysTick
c. FPU
d. MPU

3. Which of the following two memory devices can be accessed by using the ICode Bus and DCode Bus besides the system bus in the TM4C123GH6PM MCU system?
a. Peripherals and SRAM
b. Flash memory and internal ROM
c. SRAM and Flash memory
d. Flash memory and EEPROM

4. The general connection between the Cortex™-M4 processor and peripherals is by ____ protocol. However, the peripherals can also be accessed via the ____ protocol directly by the processor.
a. Private Peripheral Bus (PPB), Advanced Peripheral Bus (APB)
b. System Bus, Advanced Peripheral Bus (APB)
c. Advanced Peripheral Bus (APB), Advanced High-Performance Bus (AHB)
d. Bus Bridge, Advanced High-Performance Bus (AHB)

5. Depending on different writing and erasing operations, the FMA register contains ____.
a. A 4-byte-aligned address when writing a single word into the flash memory
b. An aligned starting address (0x00) in bits [6:0] of the FMA when writing 32-word
c. A 1 KB-aligned CPU byte address when perform an erasing operation
d. All of the above

6. Since both flash memory and EEPROM use the same interrupt vector, one needs to check bit ____ inside the interrupt handler to identify that an EEPROM interrupt has occurred.
a. EAMSK in the FCIM register
b. ERIS in the FCRIS register
c. INT in the EEINT register
d. EMISC in the FCMISC register