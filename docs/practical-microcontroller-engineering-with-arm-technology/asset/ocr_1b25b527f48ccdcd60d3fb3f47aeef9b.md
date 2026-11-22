# 5.6 CHAPTER SUMMARY

This chapter concentrates mainly on exceptions and interrupts that belong to the ARM® Cortex®-M4 MCU system. All exceptions and interrupts related to the ARM® Cortex®-M4 processor are introduced, but only interrupts are discussed in detail in this chapter since most exceptions belong to system faults or errors, and they should be processed and handled by the system itself.

First an overview and introduction about the general interrupts are given with a function block diagram of a most popular interrupt processing procedure. Then the exceptions and interrupts involved in the ARM® Cortex®-M4 MCU system is introduced. These discussions include the following basic interrupt elements:

+   - Interrupt sources
+   - Interrupt masks
+   - Interrupt priorities
+   - Interrupt vector table
+   - Interrupt handler or ISR

Then the fundamental interrupt processing procedure for the ARM® Cortex®-M4 processor is provided, which includes the following:

+   - Interrupt request is established
+   - Interrupt is accepted or pended
+   - Interrupt is responded
+   - Interrupt is processed

Popular interrupt processing API functions provided by two software packages, the TivaWare™ Software Package and the CMSIS Core Software Package, are introduced and discussed in detail. These discussions include the API function protocols, syntax, operational principle, and possible running results. The main interrupt control unit, Nested Vectored Interrupt Controller (NVIC), is also introduced in detail.

Following these basic introductions and discussions, all exceptions and interrupts related to the TM4C123GH6PM MCU system is provided. The peripheral GPIO is used as an example to illustrate how to generate, respond, and process interrupts coming from any GPIO Port.

Two major interrupt processing modes and functions provided by the TivaWare™ Peripheral Driver Library and the CMSIS Core package, are discussed and analyzed with some examples. Both the TivaWare™ library and the CMSIS Core package provide a set of API functions to map NVIC-related registers to facilitate the interrupt configuration and processing.

Four types of interrupt processing methods are introduced with that four actual example projects, and these methods include the following:

+   1. Use the Direct Register Access (DRA) model to configure GPIO Port pins to accept and handle a related interrupt that occurred on the desired pins with the selected GPIO Port.
+   2. Use CMSIS Core macros defined for NVIC Interrupt Control Registers to configure and handle interrupts that occurred on the desired pins with the selected GPIO Ports.
+   3. Use the TivaWare™ Peripheral Driver Library API functions to configure and handle interrupts that occurred on desired pins on the selected GPIO Ports.