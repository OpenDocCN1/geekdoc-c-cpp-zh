LM Flash Programmer is also compatible with a Stellaris® microcontroller custom board if the board has a serial (UART) interface, Ethernet interface, USB interface, or a standard JTAG connector. For the JTAG connector, a Stellaris® evaluation board can be used as an In-Circuit Debug Interface.

# 3.8.1.2 The UniFlash

The UniFlash provides a graphic interface for users to program their Flash targets, as well as to perform Flash Operations. Not only does the GUI provide a graphical way to interact with the UniFlash application, it also provides extra functionality like automatic session saving, providing the most recently used list, the ability to view the installed versions of each component, and, in the future, the ability to update the application using the provided dialog.

Once you have downloaded the UniFlash installer from the Download site, you can install the UniFlash application using the provided executable. During installation, on top of choosing where you would like to install the application, you will also be able to choose to install the Complete Feature Set, or choose specific product family of devices and communication interface support to meet your needs. The final disk usage is determined by the number of device and communication interface support you choice.

After successfully installing, there are three main ways to interact with the application:

+   1. Graphical User Interface (GUI)—Provides a graphic interface for users to program their Flash targets, as well as to perform Flash Operations.

+   2. Scripting—Provides JavaScript based scripting support for Flash Programming or Operations.

+   3. Command Line—Single line interface for quick access to Flash Programming/Operations.

# 3.8.1.3 The FTDI Drivers

The FTDI provides application-specific integrated circuit (ASIC) design services. They also provide consultancy services for product design, specifically in the realm of electronic devices. The hardware related to the FTDI is an FTDI Chip, an integrated circuit which is a common component on electronic devices using microcontrollers, such as the Arduino physical computing platform (up to before Arduino Uno).

Stellaris® evaluation kits such as the DK-LM3S9D96 come with an integrated Stellaris® In-Circuit Debug Interface (ICDI) which allows for the programming and debugging of the onboard (target) LM3S microcontroller, using the LM Flash Programmer and/or any of the supported tool chains such as TI’s Code Composer Studio™. Both JTAG and Serial Wire Debug (SWD) are supported. In order to use the onboard FTDI-based ICDI interface, Stellaris® FTDI drivers must be first installed on the host computer.

# 3.8.1.4 The IQMath Library

The Texas Instruments™ Stellaris® IQmath Library is a collection of highly optimized and highprecision mathematical functions for C/C++ programmers to seamlessly port a floating-point algorithm into fixed-point code on Stellaris® devices. These routines are typically used in computationally intensive real-time applications where optimal execution speed and high