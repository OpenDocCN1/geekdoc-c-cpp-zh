# ARM® Microcontroller Memory System

This chapter provides general information about the ARM® Cortex®-M4 microcontroller memory system. The discussion is mainly concentrated on the memory system used in the TM4C123GH6PM MCU system. This discussion includes the system memory map specially designed for the TM4C123GH6PM MCU, connections between the processor and memory, and the connection between the memory and peripherals, memory architecture and requirements, bit-band principle and operations, memory access attributes, memory endianness, memory access behaviors, and memory programming applications in TM4C123GH6PM MCU system.

# 6.1 OVERVIEW AND INTRODUCTION

The ARM® Cortex®-M4 processor provides an internal bus matrix to enable the processor to access external memory system via two interfaces: the Code Interface and SRAM/Peripheral interface. The address buses used in both inside and outside of the Cortex®-M4 processor are 32 bits to make the maximum searchable space up to 4 GB. The bus interface between the processor and external memory is the Advanced High-performance Bus (AHB), which provides interfaces and connections to various 32/16/8-bit memory devices.

In order to access and control 4-GB memory space effectively and easily, the entire 4-GB memory space in the Cortex®-M4 system is divided into the different regions for various predefined memory and peripheral devices uses. With the help of the multiple bus interfaces provided by the Cortex®-M4, the Cortex®-M4 processor can access different memory regions, such as from the CODE region stored program codes to DATA region in the SRAM or peripheral regions, simultaneously or at the same time. The following buses can be used to access memory or peripheral devices in parallel:

+   • ICode Bus: Fetch Opcode from the flash memory
+   • DCode Bus: Read constant data from flash memory
+   • System Bus: Read/Write data from SRAM or I/O, fetch opcode from SRAM
+   • Private Peripheral Bus (PPB): Read/Write data from internal peripheral devices like NVIC