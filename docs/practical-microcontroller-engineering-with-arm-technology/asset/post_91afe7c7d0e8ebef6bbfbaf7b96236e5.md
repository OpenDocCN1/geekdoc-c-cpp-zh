
another device's bulk OUT endpoint at the same time. This configuration effectively gives the application one dedicated control endpoint for IN or OUT control transactions on endpoint 0, and three, seven, or fifteen IN endpoints and three, seven, or fifteen OUT endpoints, depending on the total number of endpoints on the device.

The USB controller has a global FIFO memory space that can be allocated to endpoints. The overall size of the FIFO RAM is 2048 bytes. It is important to note that the first 64 bytes of this memory are dedicated to endpoint 0 for control transactions.

The remaining 894 bytes are configurable based on the application requirements. The FIFO configuration is usually set up at the beginning of the application and cannot be modified once the USB controller is in use. The FIFO configuration uses the USBFIFOConfig() API to configure the starting address and the size of the FIFOs that are dedicated to each endpoint.

### 9.4.9.1 The USBClock and USBMode API Functions

Four API functions are covered by this group:

- USBClockEnable() — Enable the clocking to the USB controller's PHY
- USBClockDisable() — Disable the clocking to the USB controller's PHY
- USBModeConfig() — Change the operating mode of the USB controller
- USBModeGet() — Get the current operating mode of the USB controller

Table 9.23 shows these API functions and their prototypes.

| API Function | Parameter | Description |
|---|---|---|
| void USBClockEnable(uint32_t ui32Base, uint32_t u32USBClock) | ui32Base specifies the USB module base address. u32USBClock specifies the divider for the input clock. | Configure and enable the USB clock as an input to the USB controller or output to an external connected PHY. The u32USBClock parameter specifies the clock source with the following values: USB_CLOCK_INTERNAL uses the internal clock for the USB PHY clock. USB_CLOCK_EXTERNAL uses an external clock for the USB PHY clock. USB_CLOCK_PLL uses the internal PLL clock source. The u32USBClock is used to specify a divider for the internal clock (480 MHz) if the USB_CLOCK_INTERNAL specified. If the USB_CLOCK_EXTERNAL is used, then u32USBClock is ignored. When the USB_CLOCK_INTERNAL is specified, the u32USBClock value must be set so that the PLL 480-MHz clock source can be divided into an appropriate value. |
| void USBClockDisable(uint32_t ui32Base) | ui32Base specifies the USB module base address. | Disable the USB PHY clock input or output. |
| void USBModeConfig(uint32_t ui32Base, uint32_t u32Mode, uint32_t u32OTG) | ui32Base specifies the USB module base address. u32Mode specifies the operating mode of the USB OTG pins. | Change the operating modes of the USB controller. The u32Mode value should be one of the following values: USB_MODE_HOST, USB_MODE_DEVICE, USB_MODE_OTG, USB_MODE_HOST, USB_MODE_DEVICE, USB_MODE_OTG |
| uint32_t USBModeGet(uint32_t ui32Base) | ui32Base specifies the USB module base address. | Return the current operating mode on USB controllers with OTG or Dual mode functionality. |

### 9.4.9.2 The USBDev API Functions

The following API functions are covered by this group:

- USBDevAddrSet() — Set the address in device mode.
- USBDevConnect() — Connect the USB controller to the bus in device mode.
- USBDevEndpointConfig() — Set the configuration for a device endpoint.
- USBDevEndpointDataAck() — Acknowledge that data was read from the given endpoint’s FIFO in device mode.
- USBDevEndpointStatusClear() — Clear the status bits in this endpoint in device mode.
- USBDevMode() — Change the mode of the USB controller to device.
- USBDevSpeedGet() — Return the current speed of the USB controller in device mode.

Table 9.24 shows these API functions and their prototypes. All of these API functions must be called in the device mode.

Table 9.24. The USBDev API functions.

| API Function | Parameter | Description |
| :--- | :--- | :--- |
| `void USBDevAddrSet(uint32_t ui32Base, uint32_t ui32Address)` | `ui32Base` specifies the USB module base address. `ui32Address` is the address to use for a device. | Configure the device address on the USB bus. This address was likely received via a SET ADDRESS command from the host controller. This function may only be called in the device mode. |
| `void USBDevConnect(uint32_t ui32Base)` | `ui32Base` specifies the USB module base address. | Cause the soft connect feature of the USB controller to be enabled. Calling `USBDevDisconnect()` to remove the USB device from the bus. |
| `void USBDevEndpointConfigSet(uint32_t ui32Base, uint32_t ui32Endpoint, uint32_t ui32MaxPacketSize, uint32_t ui32Flags)` | `ui32Base` specifies the USB module base address. `ui32Endpoint` is the endpoint to access. `ui32MaxPacketSize` is the maximum packet size for this endpoint. `ui32Flags` are used to configure other endpoint settings. | Set the basic configuration for an endpoint in device mode. Endpoint 0 does not have a dynamic configuration, so this function may not be used with that endpoint. Some aspects of the configuration are the other parameters provide the rest. The `USB_EP_MODE` flag defines what the type is for the given endpoint. `USB_EP_MODE_CTRL` is a control endpoint. `USB_EP_MODE_ISOC` is an isochronous endpoint. `USB_EP_MODE_BULK` is a bulk endpoint. `USB_EP_MODE_INT` is an interrupt endpoint. When configuring an IN endpoint, the bit `USB_EP_AUTO_SET` indicates that the `USBDevEndpointDataAck()` call should be made as soon as `ui32MaxPacketSize` bytes of data have been written into the FIFO for this endpoint. When configuring an OUT endpoint, the bit `USB_EP_AUTO_REQUEST` indicates that the `USBDevEndpointDataAck()` call should be made as soon as `ui32MaxPacketSize` bytes of data have been received into the endpoint FIFO. `USB_EP_DMA_FLAG` indicates that this endpoint's data should be accessed via DMA. `USB_EP_AUTO_CLEAR` can be used to clear the data packet ready flag automatically once the data has been read from the FIFO. If this option is not used, the data packet ready must be cleared by calling `USBDevEndpointStatusClear()`. |
| `void USBDevMode(uint32_t ui32Base)` | `ui32Base` specifies the USB module base address. | Change the mode of the USB controller to device mode. This function may only be called on microcontrollers that support OTG operation and have the `DEVMODOTG` bit in the `USBGPCS` register. |
| `void USBDevEndpointDataAck(uint32_t ui32Base, uint32_t ui32Endpoint, bool bLastPacket)` | `ui32Base` specifies the USB module base address. `ui32Endpoint` is the endpoint to access. `bLastPacket` indicates if this packet is the last one. | Acknowledge that the data was read from the endpoint's FIFO. The `bLastPacket` is set to a true value if this is the last in a series of data packets for this endpoint. This function is used for endpoints other than endpoint 0. This call can be used if processing is required between reading the data and acknowledging that the data has been read. |
| `void USBDevEndpointStatusClear(uint32_t ui32Base, uint32_t ui32Endpoint, uint32_t ui32Flags)` | `ui32Base` specifies the USB module base address. `ui32Endpoint` is the endpoint to access. `ui32Flags` are the status bits that are cleared. | Clear the status of any bits that are passed in the `ui32Flags` parameter. The `ui32Flags` can take the value returned from the `USBEndpointStatus()` call. |
| `uint32_t USBDevSpeedGet(uint32_t ui32Base)` | `ui32Base` specifies the USB module base address. | Return the operating speed of the connection to the USB host controller. This function returns either `USB_HIGH_SPEED` or `USB_FULL_SPEED` to indicate the connection speed in device mode. |

### 9.4.9.3 The USBHost API Functions

The following API functions are covered by this group:

- USBHostAddrSet() — Set the address in host mode.
- USBHostEndpointConfig() — Set the base configuration for a host endpoint.
- USBHostEndpointDataAck() — Acknowledge that data was read from the given endpoint’s FIFO in host mode.
- USBHostEndpointStatusClear() — Clear the status bits in this endpoint in host mode.
- USBHostMode() — Change the mode of the USB controller to host.
- USBHostPwrDisable() — Disable the external power pin.
- USBHostRequestIN() — Schedule a request for an IN transaction on an endpoint in host mode.
- USBHostRequestINClear() — Clear a scheduled IN transaction for an endpoint in host mode.
- USBHostRequestStatus() — Issue a request for a status IN transaction on endpoint zero.
- USBHostReset() — Generate a USB bus reset condition.
- USBPHYPowerOn() — Power on the USB PHY.
- USBPHYPowerOff() — Power off the USB PHY.

Table 9.25 shows these API functions and their prototypes. All of these API functions must be called in the host mode.

Table 9.25. The USBHost API functions.

| API Function | Parameter | Description |
| :--- | :--- | :--- |
| void USBHostAddrSet( uint32_t ui32Base, uint32_t ui32Addr, uint32_t ui32Flags) | ui32Base specifies the USB module base address. ui32Addr is the functional address assigned to the USB controller for use for this endpoint. ui32Flags determines if this is an IN or OUT endpoint. | Configure the functional address for a device that is using this endpoint for communication. This ui32Addr parameter is the address of the target device that this endpoint is communicating with. The ui32Flags parameter indicates if the IN or OUT endpoint is set. |
| void USBHostEndpointConfig( uint32_t ui32Base, uint32_t ui32Endpoint, uint32_t ui32MaxPayload, uint32_t ui32NAKPollInterval, uint32_t ui32Flags) | ui32Base specifies the USB module base address. ui32Endpoint is the endpoint to access. ui32MaxPayload is the maximum payload to be sent or received on this endpoint. ui32NAKPollInterval is either the NAK timeout in terms of the polling interval, dependent on the type of endpoint. ui32Flags are used to configure other endpoint settings. | Set the basic configuration for the transmit or receive portion of an endpoint in host mode. The ui32Flags parameter determines the type of endpoint, and whether it is a full- or low-speed endpoint. The ui32Flags parameter determines whether this is an IN endpoint (USB_EP_HOST_IN or USB_EP_DEV_OUT IN) or an OUT endpoint (USB_EP_HOST_OUT or USB_EP_DEV_IN). The ui32MaxPayload is the maximum payload to be sent or received on this endpoint. USB_EP_SPEED_FULL, USB_EP_SPEED_LOW, or a Low speed (USB_EP_SPEED_LOW) endpoint. USB_EP_MODE_CTRL is a control endpoint. USB_EP_MODE_ISOC is an isochronous endpoint. USB_EP_MODE_BULK is a bulk endpoint. USB_EP_MODE_INT is an interrupt endpoint. There are two special time out values that can be specified when setting the ui32NAKPollInterval value: The first is USB_EP_NAK_LIMIT_2G, which indicates that there is no limit on the number of NAKs. The second is USB_EP_NAK_LIMIT_2G, which indicates that there is no limit on the number of NAKs. |
