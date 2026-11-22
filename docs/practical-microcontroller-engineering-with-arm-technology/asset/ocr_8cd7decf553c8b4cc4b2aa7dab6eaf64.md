+   - RMode (Bits 23 and 22): These two bits are used to set up the specified rounding mode that is used by all floating-point operational instructions. The values of these bits are:
+     - 00—Round to Nearest (RN) mode (default).
+     - 01—Round to Plus Infinity (RP) mode.
+     - 10—Round to Minus Infinity (RM) mode.
+     - 11—Round to Zero (RZ) mode.
+   - IDC (Bit 7): This bit is used to monitor whether a floating-point exception has occurred or not. A 1 indicated that a floating-point exception has happened, and the result is not within the normalized value range. A 0 means that no floating point exception occurred. This bit can be cleared by writing 0 to it.
+   - IXC (Bit 4): This bit is used to detect whether an Inexact Cumulative exception occurred or not. A 1 in this bit indicated that a floating exception has occurred; otherwise a 0 means that no floating-point exception occurred. This bit can be cleared by writing 0 to it.
+   - UFC (Bit 3): This bit is the Underflow Cumulative exception status bit. A 1 in this bit indicated that an Underflow Cumulative exception has occurred. Otherwise if this bit is 0, it means that no Underflow Cumulative exception has occurred. This bit can be cleared by writing 0 to it.
+   - OFC (Bit 2): This bit is the Overflow Cumulative exception status bit. A 1 in this bit indicated that an Overflow Cumulative exception has occurred. Otherwise if this bit is 0, it means that no Overflow Cumulative exception has occurred. This bit can be cleared by writing 0 to it.
+   - DZC (Bit 1): This bit is the Divided by Zero Cumulative exception status bit. A 1 in this bit indicated that a Divided by Zero Cumulative exception has occurred. Otherwise if this bit is 0, it means that no Divided by Zero Cumulative exception has occurred. This bit can be cleared by writing 0 to it.
+   - IOC (Bit 0): This bit is the Invalid Operation cumulative exception status bit. A 1 in this bit indicated that an Invalid Operation Cumulative exception has occurred. Otherwise if this bit is 0, it means that no Invalid Operation Cumulative exception has occurred. This bit can be cleared by writing 0 to it.

Next let's take a look at the memory architecture in Cortex®-M4 system.

# ## 2.3 THE MEMORY ARCHITECTURE

As we discussed in Section 2.2, the Cortex®-M4 MCU utilizes a 32-bit data bus and an address bus. These bus systems greatly improved the performances and the operation efficiency of the MCU as well as the entire microcontroller system. With these advantages in mind, the Cortex®-M4 memory system provides the following special features:

+   - With the 32-bit address bus, the maximum searchable memory capacity in the Cortex®-M4 system can be up to 4 GB. The bus interface between the MCU and external memory is the Advanced High-performance Bus (AHB), which provides interfaces and connections to various 32/16/8-bit memory devices.
+   - In order to access and control a 4 GB memory space effectively and easily, the entire 4 GB memory space in the Cortex®-M4 system is divided into the different regions for various pre-defined memory and peripheral devices uses. With the help of the multiple bus interfaces provided by the Cortex®-M4, the Cortex®-M4 processor can access different memory regions, such as from the CODE region stored program codes to DATA region in the SRAM or