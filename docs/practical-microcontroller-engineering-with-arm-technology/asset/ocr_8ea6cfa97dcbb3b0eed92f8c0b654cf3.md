![](bbox=[0.196, 0.102, 0.903, 0.168])

Figure 10.12. The bit-field configuration of the CANIF1CRQ register.

# 10.2.6.2 The CAN Interface 1 Registers

The following registers are involved in this group:

+   - CANIF1CRQ—Control the message transfer starting command and transfer status.
+   - CANIF1CMSK—Provide the mask bits to enable or disable the control commands.
+   - CANIF1MCTL—Hold the control information of the message object to be sent to the Message RAM.
+   - CANIF1MSK1—Provide Identifications masks for 29-bit identifier.
+   - CANIF1MSK2 – Provide Identifications masks for 11-bit identifier.
+   - CANIF1ARB1 – Hold the ID for 29-bit identifier.
+   - CANIF1ARB2 – Hold the ID for 11-bit identifier.
+   - CANIF1DA1, CANIF1DA2, CANIF1DB1, CANIF1DB2—Contain the data to be sent or the data has been received (8-byte).

# 10.2.6.2.1 CAN IF1 Command Request Register (CANIF1CRQ)

This is a 32-bit register but only the bit 15 (bit BUSY) and lower 6 bits, bits MNUM (bits 5:0), are used to hold the number of the current message object and the transfer status of the message object, as shown in Figure 10.12. As soon as a valid message object number is written into the MNUM bit field and the bit TXRQST in the CANIF1MCTL register is set, a message object transfer starts. During this transferring process, the BUSY bit in this register is automatically set to indicate that a transfer between the CAN Interface Registers and the internal message RAM is in progress. This BUSY bit is reset to 0 when the transfer process between the interface registers and the message RAM is complete. A point to be noted is that this BUSY bit is a read-only bit without any writing ability.

The valid value range of the bit-field MNUM is from 0x01 to 0x20, which covered 1~ 32 message object numbers. The range 0x21~0x3F is reserved and all other numbers are invalid.

# 10.2.6.2.2 CAN IF1 Command Mask Register (CANIF1CMSK)

This is a 32-bit register but only the lowest 8 bits (bits 7:0) are used to either read the command mask status or write the command mask to indicate the transfer direction and data source or data target. The bit-field configuration of this register is shown in Figure 10.13, and bit functions are shown in Table 10.7.

![](bbox=[0.196, 0.85, 0.903, 0.915])

Figure 10.13. The bit-field configuration of the CANIF1CMSK register.