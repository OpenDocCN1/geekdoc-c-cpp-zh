It can be found from Table 2.1 that the ARM® Cortex®-M3 and Cortex®-M4 MCUs belong to the ARMv7 family, and they are 32-bit microcontroller units. However, the early ARM® Cortex®-M MCUs, such as Cortex®-M0-Cortex®-M1, belong to the ARMv6-M family.

The ARM® Cortex®-M4 processor is the latest embedded processor by ARM® specifically developed to address digital signal control markets that demand an efficient, easy-to-use blend of control and signal processing capabilities. The combination of high-efficiency signal processing functionality with the low-power, low cost, and ease-of-use benefits of the Cortex®-M family of processors is designed to satisfy the emerging category of flexible solutions specifically targeting the motor control, automotive, power management, embedded audio, and industrial automation markets.

The ARM® Cortex®-M4 MCU provides the following specific functions:

+   - Although the Cortex®-M4 processor is a 32-bit MCU, it can also handle 8-bit, 16-bit, and 32-bit data efficiently.
+   - The Cortex®-M4 MCU itself does not include any memory, but it provides different memory interfaces to the external Flash Memory and SRAMs.
+   - Because of its 32-bit data length, the maximum searchable memory space is up to 4 GB.
+   - In order to effectively manage and access this huge memory space, different regions are created to store system instructions and data, users’ instructions, data, and mapped peripheral device registers and related interfaces.
+   - The internal bus system used in Cortex®-M4 MCU is 32-bit and is based on the so-called Advanced Microcontroller Bus Architecture (AMBA) standard. The AMBA standard provides efficient operations and low power cost on the hardware.
+   - The main bus interface between the MCU and external components is the Advanced High-performance Bus (AHB), which provides interfaces for memory and system bus as well as for peripheral devices.
+   - A Nested Vectored Interrupt Controller (NVIC) is used to provide all supports and managements to the interrupt responses and processing to all components in the system.
+   - The Cortex®-M4 MCU also provides standard and extensive debug features and supports to enable users to easily check and trace their program with breakpoints and steps.

Overall, the Cortex®-M4 MCU processor incorporates:

+   - A Processor Core or CPU.
+   - A Nested Vectored Interrupt Controller (NVIC) closely integrated with the processor core to achieve low-latency interrupt processing.
+   - Multiple high-performance bus interfaces, including Code Interface and SRAM and Peripheral Interface.
+   - A System Timer unit SysTick.
+   - A low-cost debug solution with the optional ability, such as Debug Access Port (DAP) and Data Watchpoint.
+   - An optional Memory Protection Unit (MPU).
+   - An optional Floating Point Unit (FPU).
+   - Embedded Trace Macrocell (ETM) interface.
+   - Instrumentation Trace Macrocell (ITM) interface.
+   - The debug and Serial Wire Viewer (SWV) interface.