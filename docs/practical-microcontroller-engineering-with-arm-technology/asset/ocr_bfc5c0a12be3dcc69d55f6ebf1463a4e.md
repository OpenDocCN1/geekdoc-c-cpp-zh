microcontroller unit (MCU) used in all aspects in our present-day society. The latest MCU module is the ARM® Cortex®-M4 family.

Let's have a closer look at the structure and configuration of a microcontroller or a microcomputer system.

# 1.1 MICROCONTROLLER CONFIGURATION AND STRUCTURE

As we mentioned, by combining some microprocessors with memory units and I/O ports, a microcontroller can be built. In fact, a microcontroller can be built by combining three basic components with three system buses as shown in Figure 1.1.

Three components are CPU, Memory, and I/O Ports. These three components are connected with three system buses, Address Bus (A . B . ), Data Bus (D . B . ) and Control Bus (C . B . ), to provide the following functions:

+   * The CPU works as headquarters for the microcontroller to provide all controls to other components and coordinate them to fulfill the desired tasks assigned to the microcontroller.
+   * The memory unit works as a storage unit to store the user's program, including the user's instructions and data. Some system programs and data are also stored in special memory units such as PROM, EPROM, EEPROM, or flash memory.
+   * The I/O Ports work as an interface and provide the communications between the CPU and the peripheral devices.

The communications between these three components are performed via three system buses. The Address Bus provides a valid address to the memory to enable the CPU to select and pick up the desired instruction or data from the selected memory space. The Data Bus is used to transfer a valid data item between components. The Control Bus provides valid operational signals to coordinate the information transfer between components. Some popular control signals are Read/Write (R/W) signal used to read from or write into the memory, Chip Select (CS) signal used to decode the address to select the desired microprocessor chip, and Enable signal E that is similar to the CS signal.

Three components are connected together via three buses in tri-state mode, which means that the connection between any two components is disconnected or high

![](bbox=[0.19, 0.73, 0.8, 0.89])

Figure 1.1. The basic structure and configuration of a microcontroller system.