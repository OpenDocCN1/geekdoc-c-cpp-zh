number of an interrupt. Each interrupt has a unique number that identifies the interrupt. When we want to call a specified interrupt then we set the number of that interrupt in the CPU registers. There are the following two types of interrupts:

+   - Hardware Interrupts
+   - Software Interrupts

# Hardware Interrupts

An interrupt that occurs by the hardware devices of a computer system is called hardware interrupt. The hardware interrupts can occur by the internal and external hardware devices of a computer system such as keyboard, mouse, printer, scanner, camera, sensor, the internal timer of a computer system etc. For example, when we press any key from the keyboard then keyboard produces an interrupt and sends to the processor for processing similarly, if we move a mouse or press any key of a mouse then it produces an interrupt and sends to the processor for processing.

# Software Interrupts

An interrupt that occurs by the computer software applications is called software interrupt. A software interrupt is usually occurred when an error occurs during the execution of a software application and also occurs as a result of a processor state violation. For example, if a program tries to divide a numeric number by zero then the processor generates a divide-by-zero interrupt. This type of interrupt is called Non-Maskable Interrupt (NMI). The Non-Maskable Interrupt (NMI) is a highest priority interrupt that cannot be blocked or ignored by the processor. When a Non-Maskable Interrupt occurs then it interrupts or stops the executions of all the currently running applications or programs. We cannot control the Non-Maskable Interrupt (NMI) using programming. The interrupts can also be generated if we initiate certain DOS or BIOS services by calling an interrupt. There are various types of services available for accessing many devices, such as video display, keyboard, file management, mouse, printers, and disk drives.