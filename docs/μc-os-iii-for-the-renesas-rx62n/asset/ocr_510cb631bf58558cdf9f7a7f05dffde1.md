![](bbox=[0.11, 0.18, 0.89, 0.41])

FC-1(1) This is the application code being developed. It is assumed that µC/OS-III provided with this book is used. However, µC/Probe does not require an RTOS and can work with or without an RTOS.

FC-1(2) The examples provided with this book assumes the Renesas High performance Embedded Workbench (HEW) or IAR Systems Embedded Workbench for the RX (EWRX), but µC/Probe works with any toolchain as long as the linker/locator is able to produce an .ELF or .IEEE695 output file.

FC-1(3) The YRDKRX62N evaluation board available with this book contains an onboard J-Link debugger. The J-Link allows the debugger to download Flash code onto the on-board RX62N Micro Controller Unit (MCU). The J-Link also allows to debug the application code.

FC-1(4) µC/Probe reads the exact same .ELF or .IEEE695 output file produced by the linker/locator. From this file, µC/Probe is able to extract names, data types and addresses of all the global variables of the application code. This information allows µC/Probe to display any of the values of the variables using the available display objects (gauges, meters, virtual LEDs, bar graphs, numeric indicators, graphs, and more).

FC-1(5) µC/Probe can interface to the YRDKRX62N board using the on-board J-Link, RS-232C or Ethernet (using TCP/IP) interface (see section C-3 “Configuring the µC/Probe Interfaces” on page 874).