
- 4. Try to understand the meanings of these two new code lines and their functions, especially for three arguments in two functions.

## 5.4.4 Setup of the Include Path and Linking of the Static Library

Now you need to include the system header files by adding the include path into the project.

Refer to Section 5.3.3 in Lab5_3 part to add this include path into the project.

Now you can compile your program by going to the Project|Build target menu item. However, before you can download your program into the flash memory in the EVB, make sure that the debugger you are using is the Stellaris ICDI. You can do this checking as follows:

- Go to Project|Options for Target 'Target 1' menu item to open the Options wizard.
- On the opened Options wizard, click on the Debug tab.
- Make sure that the debugger shown in the Use: box is Stellaris ICDI. Otherwise you can click on the dropdown arrow to select this debugger from the list.

## 5.4.5 Demonstrate Your Program

Perform the following operations to run your program and check the running results:

- Go to the Flash/Download menu item to download your program into the flash ROM.
- Go to the Debug/Start/Stop Debug Session to begin debugging your program. Click on the OK button on the 32-KB memory size limitation message box to continue.
- Then go to the Debug/Run menu item to run your program.

As the project runs, what will happen if you press the user switch SW1 in the TM4C123GXL EVB? What will occur if you press and hold down the SW1 and press the position switch SW5 in the EduBASE Trainer? What will happen if you change the order of pressing these two switches?

Based on these results, try to answer the following questions:

- If you change the second argument's value in two NVIC_EncodePriority() functions above to make both equal, what will happen if you press two switches?
- What did you learn from this project?

## ARM® Microcontroller Memory System

This chapter provides general information about the ARM® Cortex®-M4 microcontroller memory system. The discussion is mainly concentrated on the memory system used in the TM4C123GH6PM MCU system. This discussion includes the system memory map specially designed for the TM4C123GH6PM MCU, connections between the processor and memory, and the connection between the memory and peripherals, memory architecture and requirements, bit-band principle and operations, memory access attributes, memory endianness, memory access behaviors, and memory programming applications in TM4C123GH6PM MCU system.

### 6.1 OVERVIEW AND INTRODUCTION

The ARM® Cortex®-M4 processor provides an internal bus matrix to enable the processor to access external memory system via two interfaces: the Code Interface and SRAM/Peripheral interface. The address buses used in both inside and outside of the Cortex®-M4 processor are 32 bits to make the maximum searchable space up to 4 GB. The bus interface between the processor and external memory is the Advanced High-performance Bus (AHB), which provides interfaces and connections to various 32/16/8-bit memory devices.

In order to access and control 4-GB memory space effectively and easily, the entire 4-GB memory space in the Cortex®-M4 system is divided into the different regions for various predefined memory and peripheral devices uses. With the help of the multiple bus interfaces provided by the Cortex®-M4, the Cortex®-M4 processor can access different memory regions, such as from the CODE region stored program codes to DATA region in the SRAM or peripheral regions, simultaneously or at the same time. The following buses can be used to access memory or peripheral devices in parallel:

- ICode Bus: Fetch Opcode from the flash memory
- DCode Bus: Read constant data from flash memory
- System Bus: Read/Write data from SRAM or I/O, fetch opcode from SRAM
- Private Peripheral Bus (PPB): Read/Write data from internal peripheral devices like NVIC
- Advanced High-performance Bus (AHB): Read/Write data from high-speed I/O and parallel ports

In summary, the ARM® Cortex®-M4 memory system provides the following specifications and advantages:

- The Cortex®-M4 processors can work with either little endian or big endian memory systems. Generally, the Cortex®-M4 is designed with just one endian configuration.
- The ARM® Cortex®-M4 provides a bit-band feature to enable read/write access to individual bits in one 1-MB SRAM region (from 0x22000000 to 0x220FFFFF) and one 256-MB I/O Port region (from 0x42000000 to 0x43FFFFFF) in the memory devices used in the Texas Instruments™ Tiva™ for C Series LaunchPad™ MCU-TM4C123GH6PM. To use this bit-band feature, two parameters are needed: the target memory address and the target bit number to be accessed. An example of using this bit-band feature will be discussed in the next section.
- In the ARM® Cortex®-M4 MCU, an optional unit, Memory Protection Unit (MPU) is provided to enable users to access different memory regions with certain permissions. The MPU is a programmable unit that defines access permissions for different regions. The MPU supports eight programmable regions.
- In Cortex®-M4 memory systems, the unaligned transfer operations are supported to perform unaligned data transfers.
- To assist to access different memory regions, memory attributes and access permissions are provided to facilitate these accessing.
- The bus interfaces on the ARM® Cortex®-M4 MCU are generic bus interfaces, which mean that these kinds of interfaces enable the processors to connect and interface to different types and sizes of memory with various memory controllers. Generally, two types of memories—flash ROM memory for program codes and static RAM (SRAM) for program data—are widely adopted in most Cortex®-M microcontroller systems. However, in some applications, the Electrically Erasable Programmable ROM (EEPROM) is also used in the memory devices.

In Sections 2.3 and 2.6.2 in Chapter 2, we have provided brief discussions about the memory system used for ARM® Cortex®-M4 and about the memory map system used for TM4C123GH6PM MCU. In this chapter we will focus our discussions on the memory system used in the TM4C123GH6PM MCU system.

First let’s take a closer look at the memory architecture in TM4C123GH6PM MCU.

### 6.2 MEMORY ARCHITECTURE IN THE TM4C123GH6PM MCU SYSTEM

Figure 6.1 shows an architecture block diagram for the TM4C123GH6PM MCU memory system.

It can be found from Figure 6.1 that the following components or devices exist in the TM4C123GH6PM MCU memory system:

- SRAM (32 KB)
- Flash Memory (256 KB)
- Internal ROM

![](img/29c1e26d256d271a32813b5132218e81_371_0.png)

Figure 6.1. Memory system in the TM4C123GH6PM MCU system.

- EEPROM (2 KB)
- Flash Protection Unit
- Optional MPU

Most components or devices inside the memory system are connected to the ARM® Cortex®-M4 processor via a system bus, such as SRAM, Peripheral Bus Bridge, Flash Control, and EEPROM. However, the internal RAM and Flash memory spaces are connected to the Cortex®-M4 processor via two bus interfaces, ICode and DCode. In simple designs, these two buses can be combined together by using a bus multiplexer to get a simple bus system.

The advantages of using ICode and DCode bus interfaces are as follows:

- The Cortex®-M4 processor can perform data access and fetch the next instruction at the same time, just like a pipeline operation.
- During the interrupt processing period, the processor can access the stack space to reserve or recover all used registers and read the vector table simultaneously.
- Different microcontroller vendors can use these two interfaces to speed up the accessing to the internal ROM space to execute some built-in library functions, such as TivaWare™ Peripheral Driver Library, Boot Loader program, Graphical Library, Sensor Hub Library, USA Library, and so on.

The general connection between the Cortex®-M4 processor and peripherals is by the Advanced Peripheral Bus (APB) protocol via the Peripheral Bus Bridge that is connected to the system bus. However, the peripherals can also be accessed via the Advanced High-Performance Bus (AHB) protocol directly by the processor using the different macros based on memory mappings in the TM4C123GH6PM MCU system. The APB is the default accessing protocol used by the Tiva™ TM4C123GH6PM MCU.

Now let's take a look at these components or devices one by one.
