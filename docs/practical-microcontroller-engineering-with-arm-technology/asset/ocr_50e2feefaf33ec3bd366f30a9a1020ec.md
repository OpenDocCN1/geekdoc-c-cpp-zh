![](bbox=[0.105, 0.095, 0.815, 0.475])

Figure 6.11. The functional block diagram of the EEPROM. (Reprinted with the permission of the Texas Instruments Incorporated.)

Figure 6.11 shows a functional block diagram of this EEPROM module.

All these 32 blocks are controlled and managed by 16 EEPROM Control Registers.

Under the controls of these registers, the EEPROM can perform the following functions:

+   - The whole EEPROM body, including 32 blocks, can be performed in accessing, reading, and writing operations by EEPROM Protection (EEPROT) register.
+   - Each block can be individually protected in accessing, reading, and writing operations.
+   - The password model allows the application to lock one or more EEPROM blocks to control access on 16-word boundaries by EEPROM Password (EEPASS0–EEPASS2) registers.
+   - Each block is addressable as an offset within the EEPROM, using a block select register. Each word is offset addressable within the selected block. The EEPROM Read–Write (EEDRWR) register is used to read or write the EEPROM word at the address pointed to by the EEPROM Current Block (EEBLOCK) and EEPROM Current Offset (EEOFFSET) registers.
+   - After enabling or resetting the EEPROM module, software must wait until the WORKING bit in the EEPROM Done Status (EEDONE) register is clear before accessing any EEPROM registers.
+   - The current block is selected by the EEBLOCK register. The current offset is selected by the EEOFFSET register. The application may write the EEOFFSET register any time, and it is also automatically incremented when the EEPROM Read–Write with Increment (EEDRWRINC) register is accessed.
+   - Blocks are individually protected and any attempt to read from a block for which the application does not have permission returns 0xFFFF_FFFF. Attempts to write into a block for which the application does not have permission results in an error in the EEDONE register.