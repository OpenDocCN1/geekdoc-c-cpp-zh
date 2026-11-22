The following debug adaptor interfaces are popular and compatible with the µVision5 Debugger:

+   - The ULINK2 and ULINK-ME Debug adapters interface to JTAG/SWD debug connectors and support trace with the Serial Wire Output (SWO). The ULINKpro Debug/Trace adapter also interfaces to Embedded Trace Macrocell (ETM) trace connectors and uses streaming trace technology to capture the complete instruction trace for code coverage and execution profiling.

+   - The CMSIS-DAP-based USB JTAG/SWD debug interfaces are typically part of an evaluation board or starter kit and offer integrated debug features. In addition, several proprietary interfaces that offer a similar technology are supported.

+   - The MDK supports third-party debug solutions such as Segger J-Link or J-Trace. Some starter kit boards provide the J-Link Lite technology as an on-board solution.

The ULINK2 may be also used for:

+   - On-chip Debugging (using on-chip JTAG, SWD, or SWV).

+   - Flash Memory Programming (using user-configurable Flash programming algorithms).

Using the ULINK2 adapter together with the Keil® µVision5 IDE/Debugger, you can easily create, download, and test embedded applications on target hardware.

# 3.6.3 Tiva™ C Series LaunchPad™ Debug Adaptor and Debug Adaptor Driver

Since we use the Tiva™ C Series LaunchPad evaluation board TM4C123G with this book, we need to emphasize the specified debugger used in this system.

The Tiva™ C Series LaunchPad evaluation board comes with an on-board In-Circuit Debug Interface (ICDI). This interface is mainly composed of a TM4C123GH6PM microcontroller unit (MCU), and it can be considered as a debug controller with a debug adapter. Therefore, we do not need to use any other debug adapter since it has been built on this evaluation board.

As you know, there are two pieces of MCU units, TM4C123GH6PM, on the Tiva™ C Series LaunchPad evaluation board TM4C123G. The one located at the top of this EVB works as a debug controller/adaptor. This debugger, combined with other related debug elements in this EVB, is called an ICDI interface.

The ICDI allows for the programming and debug of the TM4C123GH6PM using the LM Flash Programmer and/or any of the supported tool chains. Note that the ICDI supports only JTAG debugging. An external debug interface can be connected for Serial Wire (SWD) and SWO (trace).

To access the on-board ICDI, a debug adapter driver is needed. A good choice is the Stellaris® ICDI Driver. Depends on the different operating systems the user used, different debug drivers are provided by Stellaris®. Refer to Appendix C to download and install this debug driver on your host computer if you have not done it.

One point to be noted is that the Stellaris® ICDI driver can only work for the JTAG interface.

An illustration block diagram of using the Keil® ULINK2 and Stellaris® ICDI debug interfaces and adapters for the different MCU boards are shown in Figure 3.49.