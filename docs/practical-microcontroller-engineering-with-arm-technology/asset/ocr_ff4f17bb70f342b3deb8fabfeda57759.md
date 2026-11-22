![](bbox=[0.1, 0.1, 0.55, 0.27])

+   2. ARM Compilation Tools: These tools include C/C++ Compiler, ARM® Assembler, Linker, and other utilities.

+   3. Debugger: Provides debug functions for ARM® microcontroller programs.

+   4. Simulator: Provides simulation environment to enable users to build and run program without any real hardware.

+   5. Keil RTX Real-Time Operating System Kernel: Provides a real operating system kernel.

+   6. TCP/IP Networking Suite: Offers multiple protocols and various applications.

+   7. USB Device and USB Host stacks: These are provided with standard driver classes.

+   8. ULINKpro: This enables on-the-fly analysis of running applications and records every executed Cortex-M instruction.

+   9. Complete Code Coverage: Information about your program's execution.

+   10. Execution Profiler and Performance Analyzer: These enable program optimization.

+   11. CMISIS Cortex Microcontroller Software Interface Standard: Compliant.

+   12. Reference start-up codes: These are for about 1000 microcontrollers.

+   13. Flash Programming Algorithms.

+   14. Program examples.

A complete configuration of the MDK-ARM® for the Cortex®-M family is shown in Figure 3.6.

To better understand the program development process with Keil® MDK, first let's have a detailed discussion about the general development flow of a user project by using the MDK-Cortex®-M development system.

# 3.4.2 General Development Flow with MDK-ARM®

Figure 3.7 shows a general development process of a user project in the Keil® MDK. Generally, a user project in Keil® MDK can be developed in the following steps:

+   • A new project is created using the Keil® MDK.

+   • The user's source files with source codes, either C or ARM Assembly codes, are added into the project.