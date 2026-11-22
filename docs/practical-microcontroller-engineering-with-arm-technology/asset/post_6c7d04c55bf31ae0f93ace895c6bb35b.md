
## II. Multiple Choices

- 1. All embedded systems or microcontrollers contain the ______ components.
  - a. CPU
  - b. Memory device
  - c. I/O Ports
  - d. All of the above

- 2. The ARM® Cortex™-M4 MCU contains ______.
  - a. No memory
  - b. 32-KB RAM
  - c. 256-KB Flash Memory
  - d. 2-KB EEPROM

- 3. Two bus interfaces between the TM4C123GH6PM MCU and external components are ______.
  - a. Advanced Peripheral Bus (APB) and General Peripheral Bus (GPB)
  - b. Advanced High-performance Bus (AHB) and Advanced Microcontroller Bus (AMB)
  - c. Advanced Peripheral Bus (APB) and Advanced High-performance Bus (FPHB)
  - d. Advanced High-performance Bus (AHB) and General Peripheral Bus (GPB)

- 4. The TM4C123GH6PM MCU memory map system includes ______.
  - a. 256-KB Flash Memory
  - b. 32-KB SRAM
  - c. 2-KB EEPROM and Internal ROM
  - d. All of the above

- 5. The Internal ROM includes ______.
  - a. Peripheral device driver library and Graphical library
  - b. USB library and Sensor Hub library
  - c. TivaWare™ Boot Loader
  - d. All of the above

- 6. Any of the following clock sources can work as the system clock except ______.
  - a. Precision Internal Oscillator (PIOSC)
  - b. Main Oscillator (MOSC)
  - c. Hibernate RTC Oscillator (RTCOSC)
  - d. Phase-Locked Loop (PLL)

- 7. One prerequisite job of using any GPIO Port is to ______.
  - a. Configure the operational mode of the GPIO Port
  - b. Configure the interrupt control registers on NVIC
  - c. Enable the system clock to be connected to the selected GPIO Port
  - d. Include and use the related peripheral driver library

- 8. Although each GPIO control register is 32 bits, only the ______ is used to provide a control byte function.
  - a. Lowest 8 bits
  - b. Highest 8 bits
  - c. Lower 16 bits
  - d. Highest 16 bits

- 9. Because of the APB and AHB accessing mode, each GPIO Port can be accessed by using ____ of address(es).
  - a. 1 set
  - b. 2 sets
  - c. 3 sets
  - d. 4 sets

- 10. To save power, the TM4C123GH6PM MCU can run in ____ mode(s), it is (they are) ____.
  - a. 1, Run-Mode
  - b. 2, Run-Mode and Sleep Mode
  - c. 3, Run-Mode, Sleep-Mode, and Deep Sleep-Mode
  - d. 4, Run-Mode, Sleep-Mode, Deep Sleep-Mode, and Hibernate Mode

## III. Exercises

- 1. Provide a brief description about basic components used in an embedded system or a micro-controller system.
- 2. Provide a brief description about basic components used in an ARM® Cortex®-M4 MCU.
- 3. Explain the functions of 13 general purpose registers and 3 special registers in the register bank inside an ARM® Cortex®-M4 CPU.
- 4. Explain the operational procedure of stack memory used in TM4C123GH6PM MCU.
- 5. Provide a description about general procedure to configure the GPIO Ports.
- 6. Explain the initialization and configuration process for TM4C123GH6PM GPIO Port with desired registers.

## ARM® Microcontroller Development Kits

This chapter provides general information on software development tools and platforms used for Tiva™ TM4C123GXL evaluation board.

### 3.1 OVERVIEW AND INTRODUCTION

Texas Instruments' Tiva™ C Series MCUs offer the industry's most popular ARM® Cortex®-M4 core with scalable memory and package options, unparalleled connectivity peripherals, and advanced analog integration. From Ethernet connectivity to basic UARTs, the Tiva™ C Series MCUs offer a variety of solutions for networking, displays, sensor hubs, industrial automation, and much more.

One of the most popular Tiva™ C Series microcontroller evaluation boards is the Tiva™ C Series TM4C123G LaunchPad evaluation platform from Texas Instruments. These low-cost kits provide developers with everything you need to start designing new applications. The award-winning Tiva™ C Series LaunchPad™ and the newly released Tiva™ C Series Connected LaunchPad™ are an ideal introduction to the world of ARM® Cortex®-M4 microcontrollers.

Many commercial development tools, including the Integrated Development Environment (IDE), debug adapters, compilers, loaders, and runners, are available for the ARM® Cortex®-M4 microcontrollers. Generally, there are different layers of software used for each different microcontroller system. Figure 3.1 shows an example configuration of using a Tiva™ TM4C123G LaunchPad™ evaluation board platform.

Basically the whole development kit can be divided into two layers: (1) the Keil® MDK-ARM® Suite that provides a graphic user interface (GUI) with all general required development tools and (2) the TivaWare™ for C Series LaunchPad™ firmware that provides specified software and libraries for Tiva™ C Series TM4C123G evaluation board.

It can be found from Figure 3.1 that two dashed lines are pointed to the Debug Adaptor. This means that both Keil® MDK and TivaWare™ provide a related device driver for the debug adaptor that is connected between the host computer and the evaluation board: the ULINK2 and the Tiva™ In-Circuit Debug Interface (ICDI). The former is a device driver for the Debug Adaptor developed by the Keil® MDK,

![](img/29c1e26d256d271a32813b5132218e81_120_0.png)

Figure 3.1. Configuration of a Tiva TM4C123G-based EVB.

and the latter is a device driver built by the Texas Instruments. This debug adaptor is used to perform some necessary communications between the software development tools and the microcontroller hardware—in this case, TM4C123G EVB. These communications include the debugging user's programs and downloading the compiled programs to the EVB, either to RAM or to Flash memory.

### 3.2 THE ENTIRE TIVA™ TM4C123G-Based Development System

As we mentioned, we will use a Tiva™ TM4C123G-based evaluation trainer, EduBASE ARM™ Trainer, which is composed of a Tiva™ TM4C123GXL EVB and some other useful peripheral devices, to get a powerful trainer. The hardware setup and connection for the whole evaluation system is shown in Figure 3.2.

It can be found from Figure 3.2 that the entire Tiva™ TM4C123G-based development system, EduBASE ARM™ Trainer, is composed of two pieces of important hardware components: the host computer (PC) that works as a control unit and the EduBASE ARM™ Trainer Evaluation Board. The components and functions of these two pieces of hardware are as follows:

- The host computer works as an interface to enable users to create, assemble, debug, and test the user's program in the EduBASE ARM™ Trainer using the Keil® IDE and TivaWare™ firmware installed in the host computer. All these functions are performed by accessing various libraries and tools provided by the TivaWare™ firmware and Keil® IDE installed in the host computer.

![](img/29c1e26d256d271a32813b5132218e81_120_1.png)

Figure 3.2. The setup and connection of entire Tiva TM4C123G-based development system.

- The EduBASE ARM® Trainer provides all hardware and software interfacing abilities to facilitate the above operations performed in the host computer.

The commands and data communications between the host computer and the EduBASE ARM® Trainer are made through the USB ports, USB Port in the host computer, and the Debug USB Port in the Tiva™ TM4C123GXL EVB, via a USB cable.

For the Tiva™ TM4C123GXL microcontroller evaluation board, more than 15 development platforms are available and they are provided by the different vendors. However, the following platforms and tools are relatively popular:

- Keil MDK-ARM Microcontroller Development Kit (MDK)
- Texas Instruments' Code Composer Studio™ IDE (CCS)
- ARM® DS-5 Development Studio 5
- IAR Embedded Workbench for ARM®
- Mentor Graphics Sourcery CodeBench
- GNU Compiler Collection (GCC)

Among those tools and platforms, one of the popular choices is the Keil® Microcontroller Development Kit for ARM®, or MDK-ARM®. This MDK contains all required components and tools to develop application programs for ARM®-related microcontrollers.

The MDK-ARM® is a complete software development environment for Cortex™-M, Cortex-R4, ARM7™, and ARM9™ processor-based devices. MDK-ARM® is specifically designed for microcontroller applications: it is easy to learn and use and is powerful enough for the most demanding embedded applications.

MDK-ARM® is available in four editions: MDK-Lite, MDK-Cortex-M, MDK-Standard, and MDK-Professional. All editions provide a complete C/C++ development environment, and MDK-Professional includes extensive middleware libraries. Since we are using ARM® Cortex®-M4 MCU, we will concentrate our discussion on the MDK-Cortex-M development system.

As we discussed in Chapter 2, the hardware configuration of the entire Tiva™ TM4C123G development system is composed of the following components:

- ARM® Cortex®-M4F MCUs
- Tiva™ TM4C123GH6PM MCUs
- Tiva™ C Series TM4C123GXL EVB
- EduBASE ARM® Trainer
- Host Computer

This configuration can be presented in Figure 3.3.

Based on the discussion above, the entire development system for ARM® microcontroller can be composed of the following components or tools:

- 1. Development Kits or Suites
- 2. Debug Adaptor and Drivers
- 3. Specified MCU-related Firmware
