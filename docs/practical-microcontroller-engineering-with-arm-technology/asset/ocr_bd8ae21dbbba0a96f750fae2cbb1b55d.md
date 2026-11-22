After the TivaWare™ C Series LaunchPad Evaluation Software Package SW-EK-TM4C123GXL has been installed in your host computer, all related code functions and object libraries files are located at the following folders by default:

+   - Hardware/device-related specified header files: C:/ti/TivaWare_C_Series-<version>/inc
+   - Peripheral driver library files: C:/ti/TivaWare_C_Series-<version>/driverlib/rwmdk
+   - Graphic library files: C:/ti/TivaWare_C_Series-<version>/grlib/rwmdk
+   - Sensor hub library files: C:/ti/TivaWare_C_Series-<version>/sensorlib/rwmdk
+   - USB library files: C:/ti/TivaWare_C_Series-<version>/usblib/rwmdk
+   - All Utilities function files: C:/ti/TivaWare_C_Series-<version>/utils
+   - Compiler specific output directories: C:/ti/TivaWare_C_Series-<version>/driverlib/rwmdk
+   - Loader related codes, include source code and header files: C:/ti/TivaWare _ C_Series-<version>/boot_loader
+   - All example program files: C:/ti/TivaWare_C_Series-<version>/examples/boards/ek-tm4c123gxl
+   - All related documents or user guide files: C:/ti/TivaWare_C_Series-<version>/docs
+   - All related tools files: C:/ti/TivaWare_C_Series-<version>/tools

The <version> tab used in these folders is the actual version of the software package installed in your host computer. In our case, it is 2.0.1.11577, which means that the <version> should be replaced by 2.0.1.11577.

An example of the documents and user guide folder docs is shown in Figure 3.54.

An illustration block diagram that contains complete components, including hardware and software, for our project development system is shown in Figure 3.55.

Next let's discuss one of the most important properties applied on the TivaWare™ for C Series LaunchPad™ system, TivaWare™ for C Series CMSIS support.

# ## 3.8 THE TIVAWARE™ FOR C SERIES UTILITIES AND OTHER SUPPORTS

Texas Instruments, with the C Series of ARM® Cortex®-M microcontrollers (MCUs), provides various supports to most different embedded devices developments. Most of these supports are either involved in the TivaWare™ for C Series Utilities or included in different tools. The major Utilities included in the TivaWare™ for C Series are:

+   - The PinMux Utility
+   - The LMFlash Programmer
+   - The UniFlash
+   - The ICDI Drivers
+   - The FTDI Drivers
+   - The IQMath Library