+   b. Configurable Fault Status Register (FAULTSTAT)—Indicates the cause of a memory management fault, bus fault, or usage fault.

+   c. Hard Fault Status Register (HFAULTSTAT)—Provides information about events that activate the hard fault handler.

+   d. Memory Management Fault Address Register (MMADDR)—Provides the address of the location that generated a memory management fault. When an unaligned access faults, the address in this register is the actual address that faulted.

+   e. Bus Fault Address Register (FAULTADDR)—Provides the address of the location that generated a bus fault. When an unaligned access faults, the address in this register is the one requested by the instruction, even if it is not the address of the fault.

+   3. System Interrupts and Priority Controls: The following registers are used for interrupts and priority controls:

+   a. Interrupt Control and State Register (INTCTRL)—Provides a set-pending bit for the NMI exception, and set-clearing and clearing-pending bits for the PendSV and SysTick exceptions.

+   b. Vector Table Offset Register (VTABLE)—Provides the offset address of the vector table relative to the base address 0x00000000.

+   c. Application Interrupt and Reset Control Register (APINT)—Provides priority grouping control for the exception model, endian status for data accesses, and reset control of the system. To write to this register, 0x05FA must be written to the VECTKEY field, otherwise the write is ignored.

+   d. System Handler Priority 1 Register (SYSPRI1)—Configures the priority level, 0 to 7 of the usage fault, memory management fault, and memory management fault exception handlers. This register is byte-accessible.

+   e. System Handler Priority 2 Register (SYSPRI2)—Configures the priority level, 0 to 7 of the SVCall handler. This register is byte-accessible. The SVCall is a supervisor call (SVC) that is an exception triggered by the SVC instruction. In an OS environment, applications can use SVC instructions to access OS kernel functions and device drivers.

+   f. System Handler Priority 3 Register (SYSPRI3)—Configures the priority level, 0 to 7 of the SysTick exception and PendSV handlers. This register is byte-accessible. The PendSV is a pendable, interrupt-driven request for system-level service. In an OS environment, use PendSV for context switching when no other exception is active. A PendSV can be triggered by the Interrupt Control and State (INTCTRL) register.

There are some system controls related to Cortex*-M4 processor and TM4C123GH6PM MCU, such as Nested Vectored Interrupt Controller (NVIC), Memory Protection Unit (MPU), and Floating Point Unit (FPU) controls. We have provided some introductions about these controls and settings in Sections 2.2.1.3 (FPU), 2.3.4 (MPU), and 2.4.1 (NVIC). More detailed discussions about these controls can be found in the following each related section.

Now let's take a look at the system initialization and configuration procedure after a system reset operation, especially for the system clock source selection process.

# 2.6.4.6 System Clock Initialization and Configuration

The system clock can be any clock sources as we discussed in Section 2.6.3.1, such as Precision Internal Oscillator (PIOSC), Main Oscillator (MOSC), Low-Frequency Internal Oscillator (LFIOSC), Hibernate RTC Oscillator (RTCOSC), and the Phase-Locked Loop (PLL) clock generator. The popular way is to use the PLL as the system clock generator.