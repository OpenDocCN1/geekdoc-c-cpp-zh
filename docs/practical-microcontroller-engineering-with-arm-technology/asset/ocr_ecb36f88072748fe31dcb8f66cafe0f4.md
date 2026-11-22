basic functions of most popular or required components, their block diagrams and interfaces in this MCU. Following this style, we try to avoid some details for those optional components in this MCU to reduce the learning curves and to save the reader's precious time.

# 2.2 INTRODUCTION TO ARM® CORTEX®-M4 MCU

The ARM® Cortex®-M is a group of 32-bit Reduced Instruction Set Computing (RISC) ARM® processor cores licensed by ARM® Holdings. The cores are intended for microcontroller use, and they consist of the Cortex®-M0, Cortex®-M0+, Cortex®-M1, Cortex®-M3, and Cortex®-M4. Table 2.1 shows a development history for ARM® MCUs family.

Table 2.1. Development history of the ARM® MCUs family.

| Architecture | Bit Width | Cores Designed by ARM Holdings | Cores Designed by Third Parties | Cortex Profile |
|---|---|---|---|---|
| ARMv1 | 32/26 | ARM1 | | |
| ARMv2 | 32/26 | ARM2, ARM3 | Amber, STORM Open Soft Core | |
| ARMv3 | 32 | ARM6, ARM7 | | |
| ARMv4 | 32 | ARM8 | StrongARM, FA526 | |
| ARMv4T | 32 | ARM7TDMI, ARM9TDMI | | |
| ARMv5 | 32 | ARM7EJ, ARM9E, ARM10E | XScale, FA626TE, Feroceon, PJ1/Mohawk | |
| ARMv6 | 32 | ARM11 | | |
| ARMv6-M | 32 | ARM Cortex-M0, ARM Cortex-M0+, ARM Cortex-M1 | | Microcontroller |
| ARMv7-M | 32 | ARM Cortex-M3 | | Microcontroller |
| ARMv7E-M | 32 | ARM Cortex-M4 | | Microcontroller |
| ARMv7-R | 32 | ARM Cortex-R4, ARM Cortex-R5, ARM Cortex-R7 | | Real-time |
| ARMv7-A | 32 | ARM Cortex-A5, ARM Cortex-A7, ARM Cortex-A8, ARM Cortex-A9, ARM Cortex-A12, ARM Cortex-A15, ARM Cortex-A17 | Krait, Scorpion, PJ4/Sheeva, Apple A6/A6X | Application |
| ARMv8-A | 64/32 | ARM Cortex-A53, ARM Cortex-A57 | X-Gene, Denver, Apple A7 (Cyclone), K12 | Application |
| ARMv8-R | 32 | No announcements yet | | Real-time |