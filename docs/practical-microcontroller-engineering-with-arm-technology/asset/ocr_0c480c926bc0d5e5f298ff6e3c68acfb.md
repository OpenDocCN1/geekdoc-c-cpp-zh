# 3.2 The Entire Tiva™ TM4C123G-Based Development System

firmware installed in the host computer. All these functions are performed by accessing various libraries and tools provided by the TivaWare™ firmware and Keil® IDE installed in the host computer.

+   - The EduBASE ARM® Trainer provides all hardware and software interfacing abilities to facilitate the above operations performed in the host computer.

The commands and data communications between the host computer and the EduBASE ARM® Trainer are made through the USB ports, USB Port in the host computer, and the Debug USB Port in the Tiva™ TM4C123GXL EVB, via a USB cable.

For the Tiva™ TM4C123GXL microcontroller evaluation board, more than 15 development platforms are available and they are provided by the different vendors. However, the following platforms and tools are relatively popular:

+   - Keil MDK-ARM Microcontroller Development Kit (MDK)
+   - Texas Instruments' Code Composer Studio™ IDE (CCS)
+   - ARM® DS-5 Development Studio 5
+   - IAR Embedded Workbench for ARM®
+   - Mentor Graphics Sourcery CodeBench
+   - GNU Compiler Collection (GCC)

Among those tools and platforms, one of the popular choices is the Keil® Microcontroller Development Kit for ARM®, or MDK-ARM®. This MDK contains all required components and tools to develop application programs for ARM®-related microcontrollers.

The MDK-ARM® is a complete software development environment for Cortex™-M, Cortex-R4, ARM7™, and ARM9™ processor-based devices. MDK-ARM® is specifically designed for microcontroller applications: it is easy to learn and use and is powerful enough for the most demanding embedded applications.

MDK-ARM® is available in four editions: MDK-Lite, MDK-Cortex-M, MDK-Standard, and MDK-Professional. All editions provide a complete C/C++ development environment, and MDK-Professional includes extensive middleware libraries. Since we are using ARM® Cortex®-M4 MCU, we will concentrate our discussion on the MDK-Cortex-M development system.

As we discussed in Chapter 2, the hardware configuration of the entire Tiva™ TM4C123G development system is composed of the following components:

+   - ARM® Cortex®-M4F MCUs
+   - Tiva™ TM4C123GH6PM MCUs
+   - Tiva™ C Series TM4C123GXL EVB
+   - EduBASE ARM® Trainer
+   - Host Computer

This configuration can be presented in Figure 3.3.

Based on the discussion above, the entire development system for ARM® microcontroller can be composed of the following components or tools:

+   1. Development Kits or Suites
+   2. Debug Adaptor and Drivers
+   3. Specified MCU-related Firmware