
accuracy is critical. By using the IQmath library, it is possible to achieve execution speeds considerably faster than equivalent code written using floating-point math.

The following tool chains and IDEs are supported:

- Keil® RealView® Microcontroller Development Kit
- CodeSourcery Sourcery G++ for Stellaris® EABI
- IAR Embedded Workbench®
- Code Red Technologies tools
- Texas Instruments Code Composer Studio™

The following functions are provided by this library:

- IQmath Data Type
- Calling IQmath Functions From C
- Calling IQmath Functions From C++
- Selecting the GLOBAL_Q Format
- Converting An IQmath Application To Floating-Point
- IQmath Function Groups

## 3.8.1.5 TivaWare™ for C Series CMSIS Support

Texas Instruments, with the C Series of ARM® Cortex®-M microcontrollers (MCUs), supports the ARM® Cortex® Microcontroller Software Interface Standard (CMSIS), a standardized hardware abstraction layer for the Cortex-M processor series. The CMSIS enables consistent and simple software interfaces to the processor core and simple basic MCU peripherals for silicon vendors and middleware providers, simplifying software re-use, reducing the learning curve for new microcontroller developers, and reducing the time to market for new devices.

The CMSIS DSP library includes source code and example applications, and saves time by including common DSP algorithms such as complex arithmetic, vector operations, and filters and control functions. The ARM® Cortex®-M4 core uses the DSP SIMD instruction set and floating-point hardware that enhances the Tiva™ C Series microcontroller algorithm capabilities for digital signal control applications.

A standardized software interface allows developers to make the switch from a competitive MCU to TI's Tiva™ C Series microcontrollers and more easily migrate the existing software to any C Series microcontroller.

Many microcontroller-based applications can benefit from the use of an efficient digital signal processing (DSP) library. To that end, ARM® has developed a set of functions called the CMSIS DSP library that is compatible with all Cortex®-M3 and -M4 processors and that is specifically designed to use ARM® assembly instructions to quickly and easily handle various complex DSP functions. Currently, ARM® supplies example projects for use in their Keil® µVision IDE that are meant to show how to build their CMSIS DSP libraries and run them on an M3 or M4.

The basic idea of using this TivaWare™ for C Series support to CMSIS is to develop a set of interface functions to access the CMSIS DSP Library files developed by the ARM® in the Keil® ARM-MDK environment from the TivaWare™ for C Series evaluation boards.

![](img/29c1e26d256d271a32813b5132218e81_187_0.png)

Figure 3.56. The example programs.

## 3.9 PROGRAM EXAMPLES

When you finished downloading and installing TivaWare™ for C Series software package, SW-EK-TM4C123GXL, a group of example programs is also installed in your host computer. These example programs are categorized into three subfolders:

- Boards
- Peripherals
- Project

Depend on different evaluation boards and peripheral devices used in your project, the example programs are located at different folders, as shown in Figure 3.56. Under the boards folder, four kinds of evaluation boards, DK-4M123G, DK-4M129X, EK-TM4C1232, and EK-TM4C123GXL, related to four different example programs are stored in those folders.

Under the peripherals folder, different example programs related to those devices are located at different subfolders.

Currently only some example programs are provided for the CCS IDE, therefore only one subfolder, ccs, is located under the project folder.

## 3.10 CHAPTER SUMMARY

The main topics in this chapter are about the microcontroller device development environments and kits.

To successfully develop and build your embedded application software for specified microcontroller unit (MCU), you need the following kits or tools:

- Microcontroller Development Kits (MDK)
- Application specified development kits
- Software examples

Since we used the Keil® ARM® Microcontroller Development Kits (MDK) and TivaWare™ for C Series evaluation kits in this book, we concentrated our discussions on these two components.

The contents on this chapter include:

- 1. An overview and introduction to the MDK and related kits.
- 2. The entire Tiva TM4C123G based development kits.
- 3. The related development suite and specified firmware.
- 4. An introduction to the Integrated Development Environment - Keil® MDK µVision5.
- 5. Embedded software development procedure.
- 6. The ARM-MDK µVision5 debugger and debug process.
- 7. The TivaWare™ for C Series software suite.
- 8. The TivaWare™ for C Series Utilities and other supports.
- 9. Program examples

In Section 3.4, detailed introductions and discussions about the Keil® ARM-MDK µVision5 are given since this kit is a key to build our user projects. These discussions include:

- A step-to-step introduction to each menu and menu items in the Keil® ARM-MDK µVision5 IDE.
- A real sample project MyProject, which is used to facilitate the introductions to those menus.

In Section 3.7, a detailed discussion about the TivaWare™ for C Series software development package and related firmware is provided with the TM4C123GXL Evaluation Board used in this book.

## HOMEWORK

### 1. True/False Selections

- 1. To successfully develop a microcontroller project, one needs the general-purpose development kits and the specified EVB related development kits.
- 2. The ICDI built-in debugger in the TM4C123GXL EVB is not compatible with the JTAG interface.
- 3. The Keil MDK µVision5 kit includes an Integrated Development Environment (IDE) and a debug driver.
- 4. The debug driver is a piece of software used to perform the debug functions only.
- 5. One needs to use both debug adapter and debug driver to perform debug related functions.
- 6. In TivaWare for C Series LaunchPad EVB, the debug adapter is built-in unit on the EVB.
- 7. Starting Keil MDK µVision5, the kit is split into MDK Core and Software Packs. The MDK Core includes a µVision IDE with editor, a C/C++ compiler and a debugger.
- 8. One needs to use MDK Core, CMSIS Core and Device Startup to successfully build a basic ARM-MDK project.
- 9. JTAG is the industry-standard interface used to download and debug programs on a target processor, as well as many other functions.
- 10. The TivaWare for C Series software package includes two libraries. Peripheral Driver Library and USB Library.

### II. Multiple Choices

- 1. The Tiva™ C Series TM4C123G evaluation board is composed of ______ TM4C123GH6PM MCU(s).
  - a. 1
  - b. 2
  - c. 3
  - d. 4

- 2. To build a basic microcontroller project, one needs ______.
  - a. Development Kits
  - b. Debug Adapter and Drivers
  - c. Specified MCU-related Firmware
  - d. Development or Evaluation Boards
  - e. All of the above

- 3. The Keil MDK Core contains ______.
  - a. µVision IDE with Source Editor and GUI
  - b. ARM® C/C++ Compiler and Pack Installer
  - c. µVision Debugger
  - d. All of the above

- 4. Two important components in the MDK Software Packs are ______.
  - a. Device Supports and Middleware
  - b. CMSIS libraries and Middleware
  - c. Board support and Code Templates
  - d. CMSIS and Device Supports

- 5. The CMSIS application software components include ______.
  - a. CMSIS-CORE, CMSIS:RTOS
  - b. CMSIS:CORE, CMSIS:DSP
  - c. Device:Startup, CMSIS:CORE
  - d. CMSIS:CORE, CMSIS:RTOS, CMSIS:DSP

- 6. The µVision debugger in the Keil MDK Core can ______.
  - a. Perform the debugging functions for the user's program
  - b. Download the user's image files into the flash ROM in the EVB
  - c. Both a and b
  - d. None of the above

- 7. The µVision offers a ______ for creating applications and a ______ for debugging applications.
  - a. Debug Mode and Running Mode
  - b. Debug Mode and Download Mode
  - c. Build Mode and Debug Mode
  - d. Build Mode and Running Mode

- 8. When the Load Application at Startup checkbox in the Debug tab under the Options for Target Project menu is selected, your image file will be automatically downloaded to the flash ROM as the ______.
  - a. Flash/Download menu item is selected
  - b. Debug process begins
  - c. Debug process is done
  - d. Debug/Run menu item is selected

- 9. The TivaWare C Series Software Package includes ______.
  - a. Code functions and object libraries
  - b. Utilities and RTOS
  - c. Boot Loader and In-System Programming
  - d. All of the above

- 10. Tiva™ C Series TM4C123G LaunchPad Evaluation Kit is composed of the following components:
  - a. SW-EK-TM4C123GXL TivaWare for C Series Software Package
  - b. EK-TM4C123GXL TivaWare for C Series Evaluation Board
  - c. On-board In-Circuit Debug Interface (ICDI) and USB Cable
  - d. All of the above

### III. Exercises

- 1. Provide a brief description about components to be used to develop a basic microcontroller project.
- 2. Provide a brief description about components used to build a microcontroller project with Keil® MDK µVision IDE and running in the TivaWare™ for C Series Evaluation Board EK-TM4C123GXL.
- 3. Explain the debugging components used in Keil® µVision5 debugger and TivaWare™ built-in ICDI in the TM4C123G Evaluation Board.
- 4. Explain the relationship between the general-purpose development kit (Keil® MDK) and specified TivaWare™ for C Series LaunchPad™ software package.
- 5. Explain the development steps used to build a basic microcontroller project with Keil® MDK µVision5 IDE.
