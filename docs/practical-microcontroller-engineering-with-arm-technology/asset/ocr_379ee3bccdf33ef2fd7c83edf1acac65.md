+   - The Utilities provide all required developing tools and user-friendly functions to make the user-program development easier and simpler.
+   - The Boot Loader & In-System Programming support users to build the startup codes, install them at the beginning of the flash ROM in the EVB, and run them when the user program starts.
+   - The Open Source RTOS is a Free RTOS that is a popular real-time operating system for most popular embedded devices. This RTOS accelerates development schedules by eliminating the need to create basic system software functions from scratch. It also scales from a real-time multitasking kernel, the TI-RTOS Kernel to a complete RTOS solution including additional middleware components and device drivers. By providing essential system software components pre-tested and pre-integrated, the RTOS enables developers to focus on differentiating their application.
+   - The Open Source Stacks offers different stacks for most popular host and peripheral devices.
+   - The Code Examples offer some useful coding guides to help users to start and speed up their coding developments.
+   - The Third Party Code Examples provide some codes developed by different vendors.

Among those code functions and object libraries, some of them are very important and useful for the user's program development. We need to highlight those functions and libraries.

# 3.7.1.1 The Peripheral Driver Library (DriverLib)

Basically this library provides a collection of source code (.c files and related header (.h) files), and those files should be installed on or integrated with the related development IDE to facilitate the user's program development.

All of these source and header files should be located at the related folders when the TivaWare for C Series software is installed in your host computer. These folders are:

+   - C:/ti/TivaWare_C_Series-<version>/inc: Contains all hardware or device related specified header files. These files include:
+       - Peripheral specific definitions
+       - Required Type definitions
+       - Macros
+   - C:/ti/TivaWare_C_Series-<version>/driverlib: Contains all project library files and compiler output directory, which include:
+       - C source and header files peripheral specific functionality
+       - Compiler specific project file for building the driver library 'libraries'
+       - Compiler specific output directories and files for the used compiler. It should be: C:/ti/TivaWare_C_Series-<version>/driverlib/rvmdk for the ARM MDK uVision5

A point to be noted is that the TivaWare for C Series peripheral driver library is also preprogrammed into the internal ROM space on all Tiva C Series MCUs.

A set of high-level API interfaces is provided by this library to enable users to access and select all related peripheral devices during the program building process. This library is compatible with most popular IDEs, such as CCS, ARM Keil MDK, IAR, and GNU.