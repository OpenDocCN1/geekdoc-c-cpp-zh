| Bit | Name | Reset | Function |
|---|---|---|---|
| | | | USB Transmit Control and Status Endpoint 1~7 Low (USBTXCSRL1~7) Registers-OTG B/Device |
| 7 | Reserved | 0 | Reserved. |
| 6 | CLRDT | 0 | Clear Data Toggle:
Writing a 1 to this bit clears the DT bit in the USBTXCSRH register. |
| 5 | STALLED | 0 | Endpoint Stalled:
0: The endpoint does not have a stalled condition.
1: The STALL handshake has been transmitted. The FIFO is flushed and the TXRDY bit is cleared. Software must clear this bit. |
| 4 | STALL | 0 | Send STALL:
0: No effect; 1: Issues a STALL handshake to an IN token. |
| 3 | FLUSH | 0 | Flush FIFO:
0: No effect; 1: Flushes the latest packet from the endpoint transmit FIFO. The FIFO pointer is reset and the TXRDY bit is cleared. The EPn bit in the USBTXIS register is also set. |
| 2 | UNDRN | 0 | Underrun:
0: No effect; 1: An IN token has been received when TXRDY is not set. |
| 1 | FIFONE | 0 | FIFO Not Empty:
0: The FIFO is empty; 1: At least one packet is in the transmit FIFO. |
| 0 | TXRDY | 0 | Transmit Packet Ready:
0: No transmit packet is ready; 1: Software sets this bit after loading a data packet into the TX FIFO.
The bit is cleared automatically once a data packet has been transmitted. The EPn bit in the USBTXIS register is also set at this point. TXRDY is also automatically cleared prior to loading a second packet into a double-buffered FIFO. |
| | | | USB Transmit Control and Status Endpoint 1~7 High (USBTXCSRH1~7) Registers-OTG A/Host |
| 7 | AUTOSET | 0 | Auto Set:
0: The TXRDY bit must be set manually.
1: Enables the TXRDY bit to be automatically set when data of the maximum packet size (value in USBTXMAXPn) is loaded into the transmit FIFO. If a packet of less than the maximum packet size is loaded, the TXRDY bit must be set manually. |
| 6 | Reserved | 0 | Reserved. |
| 5 | MODE | 0 | Mode 0: Enables the endpoint direction as RX; 1: Enables the endpoint direction as TX. |
| 4 | DMAEN | 0 | DMA Request Enable:
0: Disables the DMA request for the transmit endpoint.
1: Enables the DMA request for the transmit endpoint. |
| 3 | FDT | 0 | Force Data Toggle:
0: No effect; 1: Forces the endpoint DT bit to switch and the data packet to be cleared from the FIFO, regardless of whether an ACK was received. This bit can be used by interrupt transmit endpoints that are used to communicate rate feedback for isochronous endpoints. |
| 2 | DMAAMOD | 0 | DMA Request Mode:
0: An interrupt is generated after every DMA packet transfer.
1: An interrupt is generated only after the entire DMA transfer is complete. |
| 1 | DTWE | 0 | Data Toggle Write Enable:
0: The DT bit cannot be written.
1: Enables the current state of the endpoint data toggle to be written (see DT bit). |
| 0 | DT | 0 | Data Toggle:
When read, this bit indicates the current state of the endpoint data toggle.
If HW_DTE is Low, this bit may be written with the required setting of the data toggle. If DTWE is Low, this bit cannot be written. Care should be taken when writing to this bit as it should only be changed to RESET USB endpoint 0. |
| | | | USB Transmit Control and Status Endpoint 1~7 High (USBTXCSRH1~7) Registers-OTG B/Device |
| 7 | AUTOSET | 0 | Auto Set:
0: The TXRDY bit must be set manually.
1: Enables the TXRDY bit to be automatically set when data of the maximum packet size (value in USBTXMAXPn) is loaded into the transmit FIFO. If a packet of less than the maximum packet size is loaded, the TXRDY bit must be set manually. |
| 6 | ISO | 0 | 0: Enables the transmit endpoint for bulk or interrupt transfers.
1: Enables the transmit endpoint for isochronous transfers. |
| 5 | MODE | 0 | Mode 0: Enables the endpoint direction as RX; 1: Enables the endpoint direction as TX. |
| 4 | DMAEN | 0 | DMA Request Enable:
0: Disables the DMA request for the transmit endpoint.
1: Enables the DMA request for the transmit endpoint. |