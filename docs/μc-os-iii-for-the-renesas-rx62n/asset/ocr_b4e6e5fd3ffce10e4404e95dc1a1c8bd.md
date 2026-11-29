+   F2-1(1) The application code consists of project or product files. For convenience, these are simply called `APP.C` and `APP.H`, however an application can contain any number of files that do not have to be called `APP.*`. The application code is typically where one would find `main()`.

+   F2-1(2) Semiconductor manufacturers often provide library functions in source form for accessing the peripherals on their CPU or MCU. These libraries are quite useful and often save valuable time. Since there is no naming convention for these files, `*.C` and `*.H` are assumed.

+   F2-1(3) The Board Support Package (BSP) is code that is typically written to interface to peripherals on a target board. For example such code can turn on and off Light Emitting Diodes (LEDs), turn on and off relays, or code to read switches, temperature sensors, and more.

+   F2-1(4) This is the µC/OS-III processor-independent code. This code is written in highly portable ANSI C and is available to µC/OS-III licensees only.

+   F2-1(5) This is the µC/OS-III code that is adapted to a specific CPU architecture and is called a port. µC/OS-III has its roots in µC/OS-II and benefits from being able to use most of the 45 or so ports available for µC/OS-II. µC/OS-II ports, however, will require small changes to work with µC/OS-III. These changes are described in Appendix C, “Migrating from µC/OS-II to µC/OS-III” on page 619.

+   F2-1(6) At Micrium, we like to encapsulate CPU functionality. These files define functions to disable and enable interrupts, `CPU_???` data types to be independent of the CPU and compiler used, and many more functions.

+   F2-1(7) µC/LIB is of a series of source files that provide common functions such as memory copy, string, and ASCII-related functions. Some are occasionally used to replace `stdlib` functions provided by the compiler. The files are provided to ensure that they are fully portable from application to application and especially, from compiler to compiler. µC/OS-III does not use these files, but µC/CPU does.

+   F2-1(8) µC/OS-III configuration files defines µC/OS-III features (`OS_CFG.H`) to include in the application, and specifies the size of certain variables and data structures expected by µC/OS-III (`OS_CFG_APP.H`), such as idle task stack size, tick rate, size of the message pool, etc.