# Table 6.1. Bit value and its function for BOOTCFG register.

| Bit | Name | Reset | Function |
| :--- | :--- | :--- | :--- |
| 31 | NW (Not Written) | 0x1 | 0: the content of this register cannot be changed. 1: the content of this register can be changed from 1 to 0. |
| 30 : 16 | Reserved | 0xFFFF | |
| 15 : 13 | PORT | 0x7 | Indicates which Port to enable ROM Boot Loader at Reset: 0x0: Port A; 0x1: Port B; 0x2: Port C; 0x3: Port D; 0x4: Port E; 0x5: Port F; 0x6: Port G; 0x7: Port H |
| 12 : 10 | PIN | 0x7 | Indicate which Port Pin to enable ROM Boot Loader at Reset: 0x0: Pin 0; 0x1: Pin 0x2; Pin 2: 0x3: Pin 3; 0x4: Pin 4; 0x5: Pin 5; 0x6: Pin 6; 0x7: Pin 7 |
| 9 | POL (Boot GPIO Polarity) | 0x1 | 0: A LOW level is selected for the GPIO Pin to enable ROM Boot Loader at Reset. 1: A HIGH level is selected for the GPIO Pin to enable ROM Boot Loader at Reset. |
| 8 | EN (Boot GPIO Enable) | 0x1 | 0: Enable the use of a GPIO pin to enable the ROM Boot Loader at reset. 1: The contents of address 0x00000004 are checked to see if the Flash memory has been programmed. If the contents are not 0xFFFFFFFF, the core executes from Flash memory. If the Flash has not been programmed, the core executes from ROM. |
| 7 : 5 | Reserved | 0x7 | |
| 4 | KEY (Key Select) | 0x1 | Chooses between using the value 0xA442 or 0x71D5 as the WRKEY value in FMC/FMC2 register. 0: The value 0x71D5 is used as the WRKEY in the FMC/FMC2 register. Write to the FMC/FMC2 register with a 0xA442 key is ignored. 1: The 0xA442 is used as the WRKEY in the FMC/FMC2 register. Write to the FMC/FMC2 register with a 0x71D5 key is ignored |
| 3 : 2 | Reserved | 0x3 | |
| 1 | DBG1 (Debug Control 1) | 0x1 | The DBG1 bit must be 1 and DBG0 must be 0 for debug to be available. |
| 0 | DBG0 (Debug Control 0) | 0x0 | The DBG1 bit must be 1 and DBG0 must be 0 for debug to be available. |

It can be found from Table 6.1 that bit 31, Not Written (NW) is used to control whether the content of this register can be changed or not. If this bit is set to 1, the content of this register can be changed from 1 to 0 only. Generally we do not need to modify this register for our most general applications.