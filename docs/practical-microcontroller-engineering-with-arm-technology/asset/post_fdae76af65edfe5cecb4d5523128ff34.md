
## Table 9.20c (Continued)

| Bit | Name | Reset | Function |
|---|---|---|---|
| 2 | STALLED | 0 | Endpoint Status. 0: No handshake has been transmitted. 1: A STALL handshake has been transmitted. Software must clear this bit. |
| 1 | TXRDY | 0 | Transmit Packet Ready. 0: No transmit packet is ready. 1: Software set this bit after loading an IN data packet into the TX FIFO. This bit is cleared by the USBTXCSRL register. It is also set in this situation. The bit is cleared automatically when the data packet has been transmitted. |
| 0 | RXRDY | 0 | Receive Packet Ready. 0: No received packet has been received. 1: Indicates that a data packet has been received in the RX FIFO. Software must clear this bit when the packet has been unloaded from the RX FIFO. Software must clear this bit after the packet has been read from the FIFO to acknowledge that the data has been read from the FIFO. This bit is cleared by writing a 1 to the RXRDY bit. |

## USB Control and Status Endpoint 0 High (USBCSR0H) Register-OTG/A/host

| Bit | Name | Reset | Function |
|---|---|---|---|
| 7:3 | Reserved | 0 | Reserved. |
| 2 | DTWE | 0 | Data Toggle Write Enable. 0: This bit cannot be written. 1: Enables the current state of the endpoint 0 data toggle to be written (see DT bit). |
| 1 | DT | 0 | Data Toggle. When read, this bit indicates the current state of the endpoint 0 data toggle. If DTWE is High, this bit may be written with the required setting of the data toggle. If DTWE is Low, this bit cannot be written. Care should be taken when writing to this bit as it should only be changed to RESET USB endpoint 0. |
| 0 | FLUSH | 0 | Flush FIFO. 0: No effect. 1: Flushes the next packet to be transmitted/read from the endpoint 0 FIFO. The FIFO pointer is reset and the TXRDY/RXRDY bit is cleared. |

## USB Control and Status Endpoint 0 High (USBCSR0H) Register-OTG/B/Device

| Bit | Name | Reset | Function |
|---|---|---|---|
| 7:1 | Reserved | 0 | Reserved. |
| 0 | FLUSH | 0 | Flush FIFO. 0: No effect. 1: Flushes the next packet to be transmitted/read from the endpoint 0 FIFO. The FIFO pointer is reset and the TXRDY/RXRDY bit is cleared. |

## USB Receive Byte Count Endpoint 0 (USBCOUNT0) Register-OTG/A/host and OTG/B/Device

| Bit | Name | Reset | Function |
|---|---|---|---|
| 7 | Reserved | 0 | Reserved. |
| 6:0 | COUNT | 0 | FIFO Count. Count is a read-only value that indicates the number of received data bytes in the endpoint 0 FIFO. |

## USB Transmit Control and Status Endpoint 1-7 Low (USBTXCSRL1-7) Registers-OTG/A/host

| Bit | Name | Reset | Function |
|---|---|---|---|
| 7 | NAKTO | 0 | NAK Timeout. 0: No timeout. 1: Indicates that endpoint is halted following the receipt of NAK responses for longer than the time set by the NAKLMT field in the USBTXINTERVAL register. Software must clear this bit to allow the endpoint to continue. |
| 6 | CLRDT | 0 | Clear Data Toggle. Writing a 1 to this bit clears the DT bit in the USBTXCSRH register. |
| 5 | STALLED | 0 | Endpoint Stalled. 0: No STALL handshake has been received. 1: A STALL handshake has been received. Software must clear this bit. |
| 4 | SETUP | 0 | Setup Packet. 0: No SETUP token is sent. 1: Sends a SETUP token instead of an OUT token for the transaction. This bit should be set at the same time as the TXRDY bit is set. |
| 3 | FLUSH | 0 | Flush FIFO. 0: No effect. 1: Flushes the latest packet from the endpoint transmit FIFO. The FIFO pointer is reset and the TXRDY bit is cleared. The EPn bit in the USBTXIS register is also set. |
| 2 | ERROR | 0 | Error. 0: No error. 1: Three attempts have been made to send a packet with no response from the peripheral. The bit is cleared when the EPn bit in the USBTXIS register is set, and the FIFO is completely flushed in this situation. |
| 1 | FIFONE | 0 | FIFO Not Empty. 0: The FIFO is empty. 1: At least one packet is in the transmit FIFO. |
| 0 | TXRDY | 0 | Transmit Packet Ready. 0: No transmit packet is ready. 1: Software set this bit after loading a data packet into the TX FIFO. This bit is cleared automatically when a data packet has been transmitted. The EPn bit in the USBTXIS register is also set at this point. TXRDY is automatically cleared prior to loading a second packet into a double-buffered FIFO. |

## USB Transmit Control and Status Endpoint 1-7 Low (USBTXCSRL1-7) Registers-OTG/B/Device

| Bit | Name | Reset | Function |
|---|---|---|---|
| 7 | Reserved | 0 | Reserved. |
| 6 | CLRDT | 0 | Clear Data Toggle. Writing a 1 to this bit clears the DT bit in the USBTXCSRH register. |
| 5 | STALLED | 0 | Endpoint Stalled. 0: The endpoint does not have a stalled condition. 1: The STALL handshake has been transmitted. The FIFO is flushed and the TXRDY bit is cleared. Software must clear this bit. |
| 4 | STALL | 0 | Send STALL. 0: No effect; 1: Issues a STALL handshake to an IN token. |
| 3 | FLUSH | 0 | Flush FIFO. 0: No effect; 1: Flushes the latest packet from the endpoint transmit FIFO. The FIFO pointer is reset and the TXRDY bit is cleared. The EPn bit in the USBTXIS register is also set. |
| 2 | UNDRN | 0 | Underrun. 0: No effect; 1: An IN token has been received when TXRDY is not set. |
| 1 | FIFONE | 0 | FIFO Not Empty. 0: The FIFO is empty; 1: At least one packet is in the transmit FIFO. |
| 0 | TXRDY | 0 | Transmit Packet Ready. 0: No transmit packet is ready; 1: Software sets this bit after loading a data packet into the TX FIFO. The bit is cleared automatically once a data packet has been transmitted. The EPn bit in the USBTXIS register is also set at this point. TXRDY is also automatically cleared prior to loading a second packet into a double-buffered FIFO. |

## USB Transmit Control and Status Endpoint 1-7 High (USBTXCSRH1-7) Registers-OTG/A/host

| Bit | Name | Reset | Function |
|---|---|---|---|
| 7 | AUTOSET | 0 | Auto Set. 0: The TXRDY bit must be set manually. 1: Enables the TXRDY bit to be automatically set when data of the maximum packet size (value in USBTXMAXPn) is loaded into the transmit FIFO. If a packet of less than the maximum packet size is loaded, the TXRDY bit must be set manually. |
| 6 | Reserved | 0 | Reserved. |
| 5 | MODE | 0 | Mode 0: Enables the endpoint direction as RX; 1: Enables the endpoint direction as TX. |
| 4 | DMAEN | 0 | DMA Request Enable. 0: Disables the DMA request for the transmit endpoint. 1: Enables the DMA request for the transmit endpoint. |
| 3 | FDT | 0 | Force Data Toggle. 0: No effect; 1: Forces the endpoint DT bit to switch and the data packet to be cleared from the FIFO, regardless of whether an ACK was received. This bit can be used by interrupt transmit endpoints that are used to communicate rate feedback for isochronous endpoints. |
| 2 | DMAAMOD | 0 | DMA Request Mode. 0: An interrupt is generated after every DMA packet transfer. 1: An interrupt is generated only after the entire DMA transfer is complete. |
| 1 | DTWE | 0 | Data Toggle Write Enable. 0: The DT bit cannot be written. 1: Enables the current state of the endpoint data toggle to be written (see DT bit). |
| 0 | DT | 0 | Data Toggle. When read, this bit indicates the current state of the endpoint data toggle. If HW_DTE is Low, this bit may be written with the required setting of the data toggle. If DTWE is Low, this bit cannot be written. Care should be taken when writing to this bit as it should only be changed to RESET USB endpoint 0. |

## USB Transmit Control and Status Endpoint 1-7 High (USBTXCSRH1-7) Registers-OTG/B/Device

| Bit | Name | Reset | Function |
|---|---|---|---|
| 7 | AUTOSET | 0 | Auto Set. 0: The TXRDY bit must be set manually. 1: Enables the TXRDY bit to be automatically set when data of the maximum packet size (value in USBTXMAXPn) is loaded into the transmit FIFO. If a packet of less than the maximum packet size is loaded, the TXRDY bit must be set manually. |
| 6 | ISO | 0 | 0: Enables the transmit endpoint for bulk or interrupt transfers. 1: Enables the transmit endpoint for isochronous transfers. |
| 5 | MODE | 0 | Mode 0: Enables the endpoint direction as RX; 1: Enables the endpoint direction as TX. |
| 4 | DMAEN | 0 | DMA Request Enable. 0: Disables the DMA request for the transmit endpoint. 1: Enables the DMA request for the transmit endpoint. |
