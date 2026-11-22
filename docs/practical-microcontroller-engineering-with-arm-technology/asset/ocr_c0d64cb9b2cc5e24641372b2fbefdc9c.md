for this project. Therefore we need to do nothing with this step. However, in some other projects where either a static or dynamic link library, such as TivaWare™ Peripheral Driver Library, is used, you must do this step. Otherwise you cannot run your project at all.

4.5.7.2.5.7 Compile and Link Project to Create the Image or Executable File Go to Project\Build Target menu item to compile and link this sample project with system files to make our project image or executable file. A message displaying 0 Error (s) with 0 Warning(s) should be displayed in the Build Output window at the bottom if nothing wrong with this sample project.

4.5.7.2.5.8 Download the Image File into the Flash Memory and Run the Project By using FlashDownload menu item, you can download the project image file into the flash memory. Now you can run this program by going to the Debug\Run menu item. As the program is running, you can find that the green color LED will be flashing forever. Make sure that the debugger you are using is the Stellaris® ICDI, which can be checked from the Debug tab in the Options for Target 'Target 1' item under the Project menu.

Next let's discuss how to use the Software Driver (SD) model to call the driver library functions to perform this LED flashing function.

# 4.5.7.3 The Peripheral Driver Library and API Functions

The Driver Library is installed in the internal ROM space in the On-Chip memory, and it also is included in the TivaWare™ for the C Series software package and can be downloaded and installed in the user's host computer.

This library contains more than 35 drivers for related peripherals. The most popular drivers included in this library are:

+   1. GPIO Ports
+   2. Analog Comparators
+   3. Analog To Digital Converters (ADC)
+   4. Advanced Encryption Standard (AES)
+   5. Controller Area Network (CAN)
+   6. EEPROM
+   7. External Peripheral Interface (EPI)
+   8. Fan Controller
+   9. Flash Memory
+   10. Floating Point Unit (FPU)
+   11. Interrupt Controller (NVIC)
+   12. LCD Controller (LCD)
+   13. Pulse-Width Modulator (PWM)
+   14. Quadrature Encoder (QEI)
+   15. Synchronous Serial Interface (SSI)
+   16. System Control