
![](img/29c1e26d256d271a32813b5132218e81_805_0.png)

## Table 9.22. Bit value and its function for USB interrupts related registers.

| Bit | Name | Reset | Function |
|---|---|---|---|
| | USB Interrupt Enable Register (USBIE) - OTG A/Host | | |
| 7 | VBUSERR | 0 | Enable VBUS Error Interrupt: 0: The VBUSERR interrupt is suppressed and not sent to the interrupt controller. 1: An interrupt is sent to interrupt controller when VBUSERR bit in the USBIS register is set. |
| 6 | SESSREQ | 0 | Enable Session Request: 0: The SESSREQ interrupt is suppressed and not sent to the interrupt controller. 1: An interrupt is sent to interrupt controller when SESSREQ bit in the USBIS register is set. |
| 5 | DISCON | 0 | Enable Disconnect Interrupt: 0: The DISCON interrupt is suppressed and not sent to the interrupt controller. 1: An interrupt is sent to interrupt controller when DISCON bit in the USBIS register is set. |
| 4 | CONN | 0 | Enable Connect Interrupt: 0: The CONN interrupt is suppressed and not sent to the interrupt controller. 1: An interrupt is sent to interrupt controller when the CONN bit in the USBIS register is set. |
| 3 | SOF | 0 | Enable Start-of-Frame Interrupt: 0: The SOF interrupt is suppressed and not sent to the interrupt controller. 1: An interrupt is sent to interrupt controller when the SOF bit in the USBIS register is set. |
| 2 | BABBLE | 0 | Enable Babble Interrupt: 0: The BABBLE interrupt is suppressed and not sent to the interrupt controller. 1: An interrupt is sent to interrupt controller when the BABBLE bit in the USBIS register is set. |
| 1 | RESUME | 0 | Enable Resume Interrupt: 0: The RESUME interrupt is suppressed and not sent to the interrupt controller. 1: An interrupt is sent to interrupt controller when the RESUME bit in the USBIS register is set. |
| 0 | Reserved | 0 | Reserved. |
| | USB Interrupt Enable Register (USBIE) - OTG B/Device | | |
| 7-6 | Reserved | 0(h) | Reserved. |
| 5 | DISCON | 0 | Enable Disconnect Interrupt: 0: The DISCON interrupt is suppressed and not sent to the interrupt controller. 1: An interrupt is sent to interrupt controller when DISCON bit in the USBIS register is set. |
| 4 | Reserved | 0(h) | Reserved. |
| 3 | SOF | 0 | Enable Start-of-Frame Interrupt: 0: The SOF interrupt is suppressed and not sent to the interrupt controller. 1: An interrupt is sent to interrupt controller when the SOF bit in the USBIS register is set. |
| 2 | RESET | 0 | Enable RESET Interrupt: 0: The RESET interrupt is suppressed and not sent to the interrupt controller. 1: An interrupt is sent to interrupt controller when RESET bit in the USBIS register is set. |
| 1 | RESUME | 0 | Enable Resume Interrupt: 0: The RESUME interrupt is suppressed and not sent to the interrupt controller. 1: An interrupt is sent to interrupt controller when the RESUME bit in the USBIS register is set. |
| 0 | SUSPEND | 0 | Enable SUSPEND Interrupt: 0: The SUSPEND interrupt is suppressed and not sent to the interrupt controller. 1: An interrupt is sent to interrupt controller when SUSPEND bit in the USBIS register is set. |

## Table 9.22 (Continued)

| Bit | Name | Reset | Function |
|---|---|---|---|
| USB Transmit Interrupt Enable (USBTXIE) - OTG A/Host and OTG B/Device | | | |
| 15:8 | Reserved | 0x00 | Reserved. |
| 7 | EP7 | 0 | TX Endpoint 7 Interrupt Enable: 0: The EP7 transmit interrupt is suppressed and not sent to the interrupt controller. 1: An interrupt is sent to the interrupt controller when EP7 bit in the USBTXIS register is set. |
| 6:0 | EP6:EP0 | 0x0 | TX Endpoints 6-0 Interrupts Enable: Same definitions as EP7. |
| USB Receive Interrupt Enable (USBRXIE) - OTG A/Host and OTG B/Device | | | |
| 15:8 | Reserved | 0x00 | Reserved. |
| 7 | EP7 | 0 | RX Endpoint 7 Interrupt Enable: 0: The EP7 receive interrupt is suppressed and not sent to the interrupt controller. 1: An interrupt is sent to the interrupt controller when EP7 bit in the USBRXIS register is set. |
| 6:0 | EP6:EP0 | 0x0 | RX Endpoints 6-0 Interrupts Enable: Same definitions as EP7. |
| USB Transmit Interrupt Status (USBTXIS) - OTG A/Host and OTG B/Device | | | |
| 15:8 | Reserved | 0x00 | Reserved. |
| 7 | EP7 | 0 | TX Endpoint 7 Interrupt Status: 0: No interrupt. 1: An endpoint 7 transmit interrupt is generated. |
| 6:0 | EP6:EP0 | 0x0 | TX Endpoints 6-0 Interrupts Status: Same definitions as EP7. |
| USB Receive Interrupt Status (USBRXIS) - OTG A/Host and OTG B/Device | | | |
| 15:8 | Reserved | 0x00 | Reserved. |
| 7 | EP7 | 0 | RX Endpoint 7 Interrupt Status: 0: No interrupt. 1: An endpoint 7 receive interrupt is generated. |
| 6:0 | EP6:EP0 | 0x0 | RX Endpoints 6-0 Interrupts Status: Same definitions as EP7. |
| USB General Interrupt Status (USBIS) - OTG A/Host | | | |
| 7 | VBUSERR | 0 | VBUS Error Interrupt Status: 0: No interrupt. 1: A VBUS error interrupt is generated. |
| 6 | SESSREQ | 0 | Session Request Interrupt Status: 0: No interrupt. 1: A Session Request interrupt is generated. |
| 5 | DISCON | 0 | Disconnect Interrupt Status: 0: No interrupt. 1: A Disconnect interrupt is generated. |
| 4 | CONN | 0 | Connect Interrupt Status: 0: No interrupt. 1: A Connect interrupt is generated. |
| 3 | SOF | 0 | Start-of-Frame Interrupt Status: 0: No interrupt. 1: A Start-of-Frame interrupt is generated. |
| 2 | BABBLE | 0 | Babble Interrupt Status: 0: No interrupt. 1: A Babble interrupt is generated. |
| 1 | RESUME | 0 | RESUME Interrupt Status: 0: No interrupt. 1: A RESUME interrupt is generated. |
| 0 | Reserved | 0 | Reserved. |
| USB General Interrupt Status (USBIS) - OTG B/Device | | | |
| 7:6 | Reserved | 0x00 | Reserved. |
| 5 | DISCON | 0 | Disconnect Interrupt Status: 0: No interrupt. 1: A Disconnect interrupt is generated and the device has been disconnected from the host. |
| 4 | Reserved | 0 | Reserved. |
| 3 | SOF | 0 | Start-of-Frame Interrupt Status: 0: No interrupt. 1: A Start-of-Frame interrupt is generated and a new frame starts. |
| 2 | RESET | 0 | Reset Interrupt Status: 0: No interrupt. 1: A RESET interrupt occurred. |
| 1 | RESUME | 0 | RESUME Interrupt Detected: 0: No interrupt: 1: A RESUME interrupt is detected. |
| 0 | SUSPEND | 0 | SUSPEND Interrupt Detected: 0: No interrupt: 1: A SUSPEND interrupt is detected. |

## 9.4.7 The USB Initializations and Configurations

The USB initializations and configurations process can be divided into three layers:

- Enable and clock the USB controller and related GPIO Ports and pins
- USB control pins configurations
- Endpoint configurations

### 9.4.7.1 Enable and Clock the USB Controller and Related GPIO Ports and Pins

Perform the following operations to complete this configuration:

- To drive the USB Controller, the clock must be enabled via the RCCGCUSB register. In addition, the clock to the appropriate GPIO module must be enabled via the RCGCGPIO register. Configure the PMx fields in the GPIOPCTL register and AFSEL bits on the GPIOAFSEL register to assign the USB signals to the appropriate pins (refer to Table 9.18).
- The initial configuration also requires that the processor enables the USB and USB controller's physical layer interface (PHY) before setting any registers. When the USB module is in operation, MOSC must be the clock source, either with or without using the PLL, and the system clock must be at least 20MHz.
- The next step is to enable the USB PLL so that the correct clocking is provided to the PHY. To ensure that the voltage is supplied to the bus correctly, the external power control signal, USB0EPEN, should not be driven on start up by configuring the USB0EPEN and USB0PFLT pins to be controlled by the USB controller and not exhibit their default GPIO behavior. This step is necessary since the USBEPEN is not used in the host mode to control an external power source to supply power to the USB bus.
- When used in the OTG mode, USB0VBUS and USB0ID do not require any configuration as they are dedicated pins for the USB controller and directly connect to the USB connector's VBUS and ID signals.
- If the USB controller is used as either a dedicated host or device, the DEVMODOTG and DEVMOD bits in the USB General-Purpose Control and Status (USBGPCS) register can be used to connect the USB0VBUS and USB0ID inputs to fixed levels internally, allowing the PB0 and PB1 pins for GPIO usage.
- For proper self-powered Device operation, the VBUS value must still be monitored to assure that if the host removes VBUS, the self-powered Device disables the D+/D- pull-up resistors. This function can be accomplished by connecting a standard GPIO to VBUS.

### 9.4.7.2 USB Control Pins Configurations

When the USB controller is acting as a host, it is controlled by two signals that are attached to an external voltage supply that provides power to VBUS. The host controller uses the USB0EPEN signal to enable or disable the external power to the USB0VBUS pin on the USB connector. An input pin, USB0PFLT, provides feedback when there has been a power fault on VBUS. The USB0PFLT signal can be configured to automatically negate the USB0EPEN signal to disable power, and/or it can generate an interrupt to the interrupt controller to allow software to handle the power fault condition.

Optionally, when using the device controller portion of the USB controller in a system that also provides host functionality, the power to VBUS must be disabled to allow the external Host controller to supply power. Usually, the USB0EPEN signal is used to control
