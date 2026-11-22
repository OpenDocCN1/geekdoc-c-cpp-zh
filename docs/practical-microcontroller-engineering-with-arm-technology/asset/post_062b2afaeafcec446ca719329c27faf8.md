
![](img/29c1e26d256d271a32813b5132218e81_122_0.png)

Figure 3.3. The configuration of the EduBASE ARM Trainer hardware.

- 4. Program Examples
- 5. Development or Evaluation Boards

Since the development evaluation board has been discussed in the last chapter, now let's discuss the top four components in the following section one by one. However, before we can continue our discussions for these components, we need first to download and install them in the host computer.

## 3.3 DOWNLOAD AND INSTALL DEVELOPMENT SUITE AND SPECIFIED FIRMWARE

The first three components—development kits, specified firmware, and debug adaptor drivers—are three different components and can be downloaded and installed separately. The program examples are MCU-related and they can be installed with the specified firmware together.

Refer to Appendix A to download and install Keil® MDK-ARM™ 5.1. This installation process not only installs the MDK Core, but also installs some Software Packs. An icon of installed Keil® MDK, Keil μVision5, will be added into your desktop when the installation is complete. The default installation location of this development suite on your host PC is: /Keil_v5.

Refer to Appendix B to download and install Tiva™ C Series specified firmware-TivaWare SW-EK-TM4C123GXL Package. The default C location of this firmware in your host computer is: C:/ti/TivaWare_C_Series-2.0.1.11577.

(ICDI) and Virtual COM Port. The installation location for this ICDI device driver is in the folder Stellaris® In-Circuit Debug Interface, which is under the Device Manager in the Control Panel in your host computer.

Now let's discuss these four components in the following section one by one. Since the MDK Core contains the Debugger, we will discuss these two components together.

## 3.4 INTRODUCTION TO THE INTEGRATED DEVELOPMENT ENVIRONMENT—KEIL® MDK μVision5

The Keil® MDK is the most comprehensive software development environment for ARM®-based microcontrollers. MDK Version 5 is now split into the MDK Core and Software Packs which makes new device support and middleware updates independent from the toolchain.

The entire Keil® MDK development system can be divided into the following key components:

- The MDK Core
  - μVision® IDE with Source Editor and GUI
  - Pack Installer
  - ARM® C/C++ Compiler
  - μVision® Debugger with Trace Function
- Software Packs
  - Device Drivers for Serial Peripheral Interface (SPI), USB and Ethernet
  - The Cortex Microcontroller Software Interface Standard (CMSIS) support, including the CMSIS-CORE, CMSIS-DSP, and CMSIS-RTOS
  - MDK Middleware support
  - Example programs

### MDK Core

The MDK Core contains all development tools including μVision IDE, Compiler, and Debugger. By using the MDK Core, you can create, build, and debug an embedded application for Cortex-M processor-based microcontroller devices. The new Pack Installer adds and updates Software Packs for devices, CMSIS, and middleware. The purpose of the new added Pack Installer is to manage Software Packs that can be added any time to the MDK Core. This makes new device support and middleware updates independent from the toolchain. Software Packs that add support for a complete microcontroller family are called Device Family Packs.

An illustration block diagram of the MDK Core and its components is shown in Figure 3.4.

### Software Packs

Software Packs contain device support, CMSIS libraries, middleware, board support, code templates, and example projects. Among all components included in the Software Packs, two components, CMSIS and Middleware, need to be explained in more detail.

![](img/29c1e26d256d271a32813b5132218e81_123_0.png)

Figure 3.4. The components included in the MDK Core. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

![](img/29c1e26d256d271a32813b5132218e81_124_0.png)

Figure 3.5. Components in the Software Packs. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

The CMSIS provides a ground-up software framework for embedded applications that run on Cortex-M-based microcontrollers. The CMSIS enables consistent and simple software interfaces to the processor and the peripherals, simplifying software reuse and reducing the learning curve for microcontroller developers.

The CMSIS application software components include:

- CMSIS-CORE: Defines the API for the Cortex-M processor core and peripherals and includes a consistent system startup code. The software components CMSIS-CORE and Device Startup are all you need to create and run applications on the native processor that uses exceptions, interrupts, and device peripherals.
- CMSIS-RTOS: Provides standard real-time operating systems and therefore enables software templates, middleware, libraries, and other components that can work across supported RTOS systems.
- CMSIS-DSP: Is a library collection for digital signal processing (DSP) with over 60 functions for various data types: fixed point (q7, q15, q31) and single precision floating point (32 bits).

The MDK Professional Middleware offers a wide range of communication peripherals to meet many embedded design requirements, and it is essential to make efficient use of these complex on-chip peripherals. The MDK Professional Middleware provides a Software Pack that includes royalty-free middleware with components for TCP/IP networking, USB Host and USB Device communication, file system for data storage, and a Graphical User Interface.

A complete block diagram including all Software Packs components is shown in Figure 3.5.

Because the MDK is a powerful development suite with great amount of components, we will divide our discussions for these components in different chapters. In this chapter, we will concentrate our discussions on the MDK Core, especially on the MDK-Cortex-M family. Two components, μVision IDE and Debugger, are main topics to be discussed in this chapter.

First let's have a closer look at the Keil® MDK-ARM® working for the Tiva™ C Series LaunchPad™ evaluation board.

### 3.4.1 The Keil® MDK-ARM® for the MDK-Cortex-M Family

Similar to Keil® MDK-ARM®, the MDK-Cortex-M family contains the following components:

- 1. μVision5 Integrated Development Environment (IDE): Provides a GUI with all general required development tools, such as debugger and simulation environment.

![](img/29c1e26d256d271a32813b5132218e81_125_0.png)

- 2. ARM Compilation Tools: These tools include C/C++ Compiler, ARM® Assembler, Linker, and other utilities.

- 3. Debugger: Provides debug functions for ARM® microcontroller programs.

- 4. Simulator: Provides simulation environment to enable users to build and run program without any real hardware.

- 5. Keil RTX Real-Time Operating System Kernel: Provides a real operating system kernel.

- 6. TCP/IP Networking Suite: Offers multiple protocols and various applications.

- 7. USB Device and USB Host stacks: These are provided with standard driver classes.

- 8. ULINKpro: This enables on-the-fly analysis of running applications and records every executed Cortex-M instruction.

- 9. Complete Code Coverage: Information about your program's execution.

- 10. Execution Profiler and Performance Analyzer: These enable program optimization.

- 11. CMSIS Cortex Microcontroller Software Interface Standard: Compliant.

- 12. Reference start-up codes: These are for about 1000 microcontrollers.

- 13. Flash Programming Algorithms.

- 14. Program examples.

A complete configuration of the MDK-ARM® for the Cortex®-M family is shown in Figure 3.6.

To better understand the program development process with Keil® MDK, first let's have a detailed discussion about the general development flow of a user project by using the MDK-Cortex®-M development system.

### 3.4.2 General Development Flow with MDK-ARM®

Figure 3.7 shows a general development process of a user project in the Keil® MDK. Generally, a user project in Keil® MDK can be developed in the following steps:

- • A new project is created using the Keil® MDK.
- • The user's source files with source codes, either C or ARM Assembly codes, are added into the project.
