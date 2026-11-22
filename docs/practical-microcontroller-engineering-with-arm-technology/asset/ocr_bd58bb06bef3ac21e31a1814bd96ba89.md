After each packet has been unloaded, the RXRDY bit must be cleared to allow further packets to be received. If the AUTOCL bit in the USBRXCSRHn register is set and a maximum-sized packet is unloaded from the FIFO, the RXRDY bit is cleared automatically. For packet sizes less than the maximum, RXRDY must be cleared manually. If the FULL bit is set when RXRDY is cleared, the USB controller first clears the FULL bit and then sets RXRDY again to indicate that there is another packet waiting in the FIFO to be unloaded.

Double-packet buffering is disabled if an endpoint’s corresponding EPn bit is set in the USB Receive Double Packet Buffer Disable (USBRXDPKTBUFDIS) register. This bit is set by default, so it must be cleared to enable double-packet buffering.

# 9.4.5.1.3 Other Device Functions

Stalling Control When any of the following conditions occurred, the USB controller automatically issues a STALL handshake to terminate a transfer:

+   The host sends more data during an OUT data period of a control transfer than was specified in the Device request during the SETUP phase. This condition is detected by the USB controller when the host sends an OUT token after the last OUT packet has been unloaded and the DATAEND bit in the USB Control and Status Endpoint 0 Low (USBCSRL0) register has been set.

+   The host requests more data during an IN data period of a control transfer than was specified in the Device request during the SETUP phase. This condition is detected by the USB controller when the host sends an IN token after the CPU has cleared TXRDY and set DATAEND in response to the ACK issued by the host to what should have been the last packet.

+   The host sends more than USBRXMAXPn bytes of data with an OUT data token.

+   The host sends more than a zero length data packet for the OUT STATUS phase.

A zero-length OUT data packet is to indicate the end of a control transfer. In normal operation, such packets should only be received after the entire length of the device request has been transferred.

However, if the host sends a zero-length OUT data packet before the entire length of device request has been transferred, it is signaling the premature end of the transfer. In this case, the USB controller automatically flushes any IN token ready for the data phase from the FIFO and sets the DATAEND bit in the USBCSRL0 register.

Setting the Device Address When a host is trying to enumerate the USB device, it requests the device to change its address from zero to some other value. The address is changed by writing the value that the host requested to the USB Device Functional Address (USBFADDR) register. However, it should be careful when writing to the USBFADDR register to avoid changing the address before the transaction is complete. This register should only be set after the SET_ADDRESS command is complete.

Working in the SUSPEND Mode When no any action has occurred on the USB bus for 3 ms, the USB controller automatically enters SUSPEND mode. If the SUSPEND interrupt has been enabled in the USB Interrupt Enable (USBIE) register, an interrupt is generated at this time. In the SUSPEND mode, the USB physical layer interface (PHY) also goes into SUSPEND mode. When a RESUME signal is detected, the USB controller exits SUSPEND mode and takes the PHY out of SUSPEND. If the RESUME interrupt is enabled, an interrupt is generated. The USB controller can also be forced to exit