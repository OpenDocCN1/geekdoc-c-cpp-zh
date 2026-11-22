
### CAN IF1 Message Control Register (CAN1IF1MCTL)

![](img/29c1e26d256d271a32813b5132218e81_863_0.png)

Figure 10.14. The bit field configuration of the CAN1IF1MCTL register.

writing is performed and the data is written into the message RAM, exactly to the message object stored in the message RAM, via the interface registers.

### 10.2.6.2.3 CAN IF1 Message Control Register (CAN1IF1MCTL)

This is a 32-bit register but only the lower 13 bits are used to hold the control information associated with the message object to be sent to the Message RAM. The bit-field configuration of this register is shown in Figure 10.14, and the bit functions are shown in Table 10.8.

Table 10.8. Bit value and its function for CAN1IF1MCTL register.

| Bit | Name | Reset | Function |
| :--- | :--- | :--- | :--- |
| 31:16 | Reserved | 0x0 | Reserved. |
| 15 | NEWDAT | 0 | New Data: 0: No new data has been written into the data portion of this message object by the Message handler since the last time this flag was cleared by the CPU. 1: The message handler CPU wrote new data into the data portion of this message object. |
| 14 | MSGLST | 0 | Message Lost: 0: No message was lost since the last time this bit was cleared by the CPU. 1: The message handler stored a new message into this object when NEWDAT was set; the CPU has still not served the last message. |
| 13 | INTPND | 0 | Interrupt Pending: 0: This message object is not the source of an interrupt. 1: This message object is the source of an interrupt. The interrupt identifier in the CANINT register points to this message object if no other higher priority interrupt source. |
| 12 | UMASK | 0 | Use Acceptance Mask: 0: Mask is ignored. 1: Use mask (MSK, MXTD, and MDIR bits in the CAN1IFnMSKn registers for acceptance filtering. |
| 11 | TXIE | 0 | Transmit Interrupt Enable: 0: The INTPND bit in the CAN1IFnMCTL register is unchanged after a successful transmission. 1: The INTPND bit in the CAN1IFnMCTL register is set after a successful transmission. |
| 10 | RXIE | 0 | Receive Interrupt Enable: 0: The INTPND bit in the CAN1IFnMCTL register is unchanged after a successful reception. 1: The INTPND bit in the CAN1IFnMCTL register is set after a successful reception of a frame. |
| 9 | RMTEN | 0 | Remote Enable: 0: At the reception of a remote frame, the TXRQST bit in the CAN1IFnMCTL register is not changed. 1: At the reception of a remote frame, the TXRQST bit in the CAN1IFnMCTL register is set. |
| 8 | TXRQST | 0 | Transmit Request: 0: This message object is not waiting for transmission. 1: The transmission of this message object is requested and is not yet done. |
| 7 | EOB | 0 | End of Buffer: 0: Message object belongs to a FIFO Buffer and is not the last message object on FIFO Buffer. 1: Single message object or last message object of a FIFO Buffer. |
| 3:0 | DLC | 0x0 | Data Length Code: 0x0-0x8: Specifies the number of bytes in the data frame. 0x9-0xF: Default to a data frame with 8 bytes. |

![](img/29c1e26d256d271a32813b5132218e81_864_0.png)

### 10.2.6.2.4 CAN IF1 Mask 1 Register (CANIF1MSK1)

This is a 32-bit register but only the lower 16 bits, MSK bits (bits 15:0), are used to hold the mask bits (15:0) of the ID for a 29-bit identifier to enable or disable the ID filtering function. These 16-bit masks are used with the ID bit in the CANIF1ARB1 register for acceptance filtering. When reset, all of these MSK bits are set to 1 to enable all masks for all ID.

When using a 29-bit identifier, these 16 bits are used for bits [15:0] of the ID of a message object. When a bit in this MSK field is set to 1, this means that the corresponding ID is used for acceptance filtering. Otherwise the related ID is not used for acceptance filtering.

The MSK field in the CANIF1MSK2 register are used for bits [28:16] of the ID of a message object. When using an 11-bit identifier, these 16 mask bits are ignored.

### 10.2.6.2.5 CAN IF1 Mask 2 Register (CANIF1MSK2)

This register holds extended mask information that accompanies the CANIF1MSK1 register. In fact, the lower 11 bits, MSK bits (bits 12:2), in this register are used for bits [10:0] of the ID when an 11-bit identifier is used. The bit-field configuration of this register is shown in Figure 10.15, and the bit functions are shown in Table 10.9.

When using a 29-bit identifier, these bits are used for bits [28:16] of the ID. The MSK field in the CANIF1MSK1 register are used for bits [15:0] of the ID. When using an 11-bit identifier, MSK[12:2] are used for bits [10:0] of the ID.

### 10.2.6.2.6 CAN IF1 Arbitration 1 Register (CANIF1ARB1)

This is a 32-bit register but only the lower 16 bits, ID bits (bits 15:0), are used to hold the identifiers for acceptance filtering.

Table 10.9. Bit value and its function for CANIF1MSK2 register.

| Bit | Name | Reset | Function |
|---|---|---|---|
| 31:16 | Reserved | 0x0 | Reserved |
| 15 | MXTD | 0 | Mask Extended Identifier:<br>0: The extended identifier bit XTD in the CANIF1ARB2 register has no effect on the acceptance filtering.<br>1: The extended identifier bit XTD is used for acceptance filtering. |
| 14 | MDIR | 0 | Mask Message Direction:<br>0: The message direction bit DIR in the CANIFnARB2 register has no effect for acceptance filtering.<br>1: The message direction bit DIR is used for acceptance filtering. |
| 12:0 | MSK | 0 | Identifier Mask:<br>0: The corresponding identifier field (ID) in the message object is not used.<br>1: The corresponding identifier field (ID) is used for acceptance filtering. |

### CAN IF1 Mask 2 Register (CANIF1MSK2)

![](img/29c1e26d256d271a32813b5132218e81_865_0.png)

Figure 10.16. The bit-field configuration of the CANIF1ARB2 register.

This 16-bit ID field is used with another 16-bit ID field in the CAN1IF1ARB2 register to create 32 message identifiers. When using a 29-bit identifier, bits 15:0 on this register are [15:0] of the ID, while bits 12:0 on the CAN1IF1ARB2 register are [28:16] of the ID. When using an 11-bit identifier, these 16 ID bits are not used. The reset value for this ID field is 0x00, which means that no any ID has been used.

### 10.2.6.2.7 CAN IF1 Arbitration 2 Register (CANIF1ARB2)

This is a 32-bit register but only the lower 16 bits are used to hold information for acceptance filtering and ID for an 11-bit identifier. The bit-field configuration of this register is shown in Figure 10.16, and the bit functions are shown in Table 10.10.

A point to be noted is that all unused message objects should have the MSGVAL bit cleared during initialization and before clearing the INIT bit in the CANCTL register.

The MSGVAL bit must also be cleared before any of the following bits are modified or if the message object is no longer required: the ID fields in the CAN1IF1ARB1 and CAN1IF1ARB2 registers, the XTD and DIR bits in the CAN1IF1ARB2 register, or the DLC field in the CAN1IF1MCTL register.

### 10.2.6.2.8 CAN IF1 Data A2, CAN IF1 Data B1, CAN IF1 Data B2 (CANIF1DA1~CANIF1DA2, CANIF1DB1~CANIF1DB2) Registers

These are 32-bit registers but only the lower 16 bits are used for each of them to contain 8 bytes data

Table 10.10. Bit value and its function for CANIF1ARB2 register.

| Bit | Name | Reset | Function |
| :--- | :--- | :--- | :--- |
| 31:16 | Reserved | 0x0 | Reserved |
| 15 | MSGVAL | 0 | Message Valid:<br>0 : The message object is invalid and ignored by the message handler.<br>1 : The message object is configured and ready to be considered by the message handler within the CAN controller. |
| 14 | XTD | 0 | Extended Identifier:<br>0 : An 11-bit Standard Identifier is used for this message object.<br>1 : A 29-bit Extended Identifier is used for this message object. |
| 13 | DIR | 0 | Message Direction:<br>0 : Receive. When the TXRQST bit in the CANIF1MCTL register is set, a remote frame with the identifier of this message object is received. On reception of a data frame with matching identifier, that message is stored in this message object.<br>1 : Transmit. When the TXRQST bit in the CANIF1MCTL register is set, the respective message object is transmitted as a data frame. On reception of a remote frame with matching identifier, the TXRQST bit of this message object is set (if RMTEN = 1). |
| 12:0 | ID | 0 | Message Identifier:<br>This bit field is used with the ID field in the CAN1IF1ARB2 register to create the message identifier.<br>When using a 29-bit identifier, ID[15:0] of the CAN1IFnARB1 register are [15:0] of the ID, while these bits, ID[12:0], are [28:16] of the ID. When using an 11-bit identifier, ID[12:2] are used for bits [10:0] of the ID. The ID field in the CAN1IFnARB1 register is ignored. |
