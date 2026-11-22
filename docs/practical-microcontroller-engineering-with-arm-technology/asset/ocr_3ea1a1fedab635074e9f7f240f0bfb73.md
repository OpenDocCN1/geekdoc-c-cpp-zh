![](bbox=[0.196, 0.096, 0.903, 0.34])

+   * Depending on your source codes, the armcc (ARM® Compiler) or the armasm (ARM® Assembler) is called and executed to translate the user's source codes to the object codes and stored in the host computer. The start-up codes with Project Settings will be involved into this compiling or assembling process.
+   * The object code files will be linked with all other system library files or MCU-related library files and converted to the executable files, or image file in the ARM terminology, and downloaded into flash memory or RAM in the EVB.
+   * Finally the executable codes can be sent to the debugger to perform the debugging or executing operations. In fact, the compiler, linker and loader are integrated into one unit, the Builder in the ARM μVision® IDE.
+   * Alternatively, the executable file can also be converted to the binary file or text file for the users' reference.

To successfully build a basic user project with Keil® MDK, one needs to use the following two key components:

+   1. Keil® MDK Core
+   2. CMSIS Core

The MDK Core provides all development tools including μVision IDE, Compiler, and Debugger. The CMSIS-CORE defines the API for the Cortex-M processor core and peripherals and includes a consistent system startup code. The software components CMSIS: CORE and Device : STARTUP are all you need to create, build, and run applications on the native processor that uses exceptions, interrupts, and device peripherals. All user source codes can be written in C; however, the startup codes that are provided by MCU users and generally included in the Keil® MDK installation process are ARM® assembly codes. The users also need to use some library files provided by the MCU vendor—in our case, the firmware TivaWare™ SW-EK-TM4C123GXL Package provided by Texas Instruments. This situation is shown in Figure 3.8. As shown in Figure 3.8, to build and develop an ARM® application project, a native Cortex-M Core with CMSIS Core should be used. In fact, one CMSIS Core component CMSIS : CORE, which should be used together with the software component