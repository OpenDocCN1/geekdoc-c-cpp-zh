+   1. Program Lab6_1 lets you build a flash memory project to use API functions provided by the TivaWare™ Peripheral Driver Library to perform data words erasing and writing operations by using the Software Driver (SD) programming model.

+   2. Program Lab6_2 enables students to build an EEPROM project to access the desired EEPROM block and offset to perform words writing and reading operations, and control some LEDs, PB0~PB1 in the EduBASE Trainer to indicate the completion of those operations. You need to use the API functions provided by the TivaWare™ Peripheral Driver Library to build this project.

+   3. Program Lab6_3 allows students to become familiar with the bit-band technology by building a bit-band-related project to perform some bit-band operations.

After completion of these programs, you should understand the basic architecture and operational procedure for most popular memory devices, including the flash memory and EEPROM, installed in the TM4C123GH6PM MCU system. You should be able to code some programs to access the desired memory devices to perform popular operations, such as erasing, writing, and reading, on EEPROM and flash memory.

# 6.1 Lab6_1

# 6.1.1 Goal

In this project, students need to build a flash memory project to use API functions provided by the TivaWare™ Peripheral Driver Library to perform data words erasing and writing operations by using the Software Driver (SD) programming model.

Two API functions, FlashErase() and FlashProgram(), will be used to build this project. These API functions are located at the TivaWare™ Peripheral Driver Library driverlib.lib file. Refer to Table 6.17 in Section 6.6.1 to get more details about these functions.

# 6.1.2 Data Assignment and Hardware Configuration

No hardware configuration is needed in this project.

To use these API functions, one needs to include the related system header files, flash.h, which contains all definitions for macros and functions used in those API functions.

# 6.1.3 Development of the Source Code

Only a C code file is used in this project since it is a simple application without needing any header file.

+   1. Create a new folder named Lab6_1 under the folder C:\ARM Lab Projects\ Chapter 6 in the Windows Explorer.

+   2. Create a new uVision5 project named Lab6_1 and save this project to the folder Lab6_1 that is created in step 1 above.

+   3. On the next wizard, you need to select the device (MCU) for this project. Expand three icons, Texas Instruments, Tiva C Series, and TM4C123x Series, and select the target device TM4C123GH6PM from the list by clicking it. Click on the OK to close this wizard.

+   4. Next the Software Components wizard is opened, and you need to set up the software development environment for your project with this wizard. Expand two icons, CMSIS and Device, check the CORE and Startup checkboxes in the Sel. column, and click on the OK button since we need these two components to build our project.