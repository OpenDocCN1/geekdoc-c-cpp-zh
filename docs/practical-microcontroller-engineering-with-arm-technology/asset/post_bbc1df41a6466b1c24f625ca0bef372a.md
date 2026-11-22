
## 9.4.9.5 The USBFIFO API Functions

The following API functions are covered by this group:

- USBFIFOAddrGet() – Returns the absolute FIFO address for a given endpoint.
- USBFIFOConfigGet() – Returns the FIFO configuration for an endpoint.
- USBFIFOConfigSet() – Sets the FIFO configuration for an endpoint.
- USBFIFOFlush() – Forces a flush of an endpoint’s FIFO.
- USBFrameNumberGet() – Get the current frame number.

Table 9.27 shows these API functions and their prototypes.

## 9.4.9.6 The USBInterrupt API Functions

The following API functions are covered by this group:

- USBIntEnableControl() – Enable control interrupts on a given USB controller.
- USBIntDisableControl() – Disable control interrupts on a given USB controller.
- USBIntEnableEndpoint() – Enable endpoint interrupts on a given USB controller.
- USBIntDisableEndpoint() – Disable endpoint interrupts on a given USB controller.
- USBIntRegister() – Register an interrupt handler for the USB controller.
- USBIntStatusControl() – Return the control interrupt status on a given USB controller.
- USBIntStatusEndpoint() – Return the endpoint interrupt status on a given USB controller.
- USBIntUnregister() – Unregister an interrupt handler for the USB controller.

Table 9.28 shows these API functions and their prototypes. To save space, we only discuss the Enable and Register API functions.

### Table 9.27. The USBFIFO API functions.

| API Function | Parameter | Description |
| :--- | :--- | :--- |
| uint32_t USBFIFOAddrGet(uint32_t ui32Base, uint32_t ui32Endpoint) | ui32Base specifies the USB module base address. ui32Endpoint specifies which endpoint's FIFO address to return. | Return the actual physical address of the FIFO. This address is needed when the USB is used in conjunction with the uDMA controller and the source or destination address must be set to the physical FIFO address for a given endpoint. |
| void USBFIFOConfigGet(uint32_t ui32Base, uint32_t ui32Endpoint, uint32_t *pui32FIFOAddress, uint32_t *pui32FIFOSize, uint32_t *pui32Flags) | ui32Base specifies the USB module base address. ui32Endpoint is the starting endpoint for the FIFO. pui32FIFOSize is the size of the FIFO specified by one of the USB_FIFO_SZ_... values. ui32Flags specifies what information to retrieve from the FIFO configuration. | Return the starting address and size of the FIFO for a given endpoint. The pui32FIFOAddress parameter returns the starting address for the endpoint's FIFO. The ui32Flags parameter specifies whether the endpoint's OUT endpoint IN FIFO or OUT FIFO size is returned. If the USB_DEV_OPTION_OTG_DEV option is set, the ui32Flags parameter must be either USB_EP_DEV_OUT or USB_EP_DEV_IN. |
| void USBFIFOConfigSet(uint32_t ui32Base, uint32_t ui32Endpoint, uint32_t ui32Address, uint32_t ui32FIFOSize, uint32_t ui32Flags) | ui32Base specifies the USB module base address. ui32Endpoint is the starting endpoint for the FIFO. ui32Address is the starting address of the FIFO. ui32FIFOSize is the size of the FIFO specified by one of the USB_FIFO_SZ_... values. ui32Flags specifies what information to set in the FIFO configuration. | Configure the starting FIFO RAM address and size of the FIFO for the given endpoint. The endpoint must have a dynamically configurable FIFO, so its function must not be called for endpoint 0. The ui32FIFOSize must be one of the values in USB_FIFO_SZ_... The ui32Address value must be a multiple of 8 bytes and the ui32FIFOSize value must be a multiple of 8 bytes and directly indicate starting address in the USB controller's internal RAM. The ui32Flags parameter indicates that the FIFO is shared for both IN and OUT endpoints (USB_FIFO_SZ_SHARED) or specifies whether the FIFO memory. |
| void USBFIFOFlush(uint32_t ui32Base, uint32_t ui32Endpoint) | ui32Base specifies the USB module base address. ui32Endpoint is the endpoint to access. | Force the USB controller to flush out the data in the FIFO. The function can be called by either host or device controllers and will only affect the FIFO for the given endpoint. |
| uint32_t USBFrameNumberGet(uint32_t ui32Base) | ui32Base specifies the USB module base address. | This function returns the last frame number received. |

### Table 9.28. The USBInterrupt API functions.

| API Function | Parameter | Description |
| :--- | :--- | :--- |
| void USBIntEnableControl(uint32_t ui32Base, uint32_t ui32EPFlags) | ui32Base specifies the USB module base address. ui32EPFlags specifies which control interrupts to enable. | Enable the control interrupts for the USB controller specified by the ui32Base parameter. The ui32EPFlags specifies which control interrupts to enable. The flag passed in the ui32EPFlags parameters must be the flags that start with USB_INTCTRL_ and not any other USB_INT flags. |
| void USBIntEnableEndpoint(uint32_t ui32Base, uint32_t ui32EPFlags) | ui32Base specifies the USB module base address. ui32EPFlags specifies which endpoint interrupts to enable. | Enables endpoint interrupts for the USB controller specified by the ui32Base parameter. The ui32EPFlags specifies which endpoint interrupts to enable. The flag passed in the ui32EPFlags parameters must be the flags that start with USB_INTEP_ and not any other USB_INT flags. |
| void USBIntRegister(uint32_t ui32Base, void (*pfnHandler)(void)) | ui32Base specifies the USB module base address. pfnHandler is a pointer to the function to be called when the USB interrupt occurs. | Register the handler to be called when a USB interrupt occurs and enables the global USB interrupt in the interrupt controller. The specific device interrupt must be enabled via a separate call to USBIntEnable(). It is the interrupt handler's responsibility to clear the interrupt source. USBIntStatusControl() and USBIntStatusEndpoint() and USBIntStatusEndpoint() can be used to determine the interrupt source. |
| uint32_t USBIntStatusControl(uint32_t ui32Base) | ui32Base specifies the USB module base address. | Read control interrupt status for a USB controller. This call returns the current status for control interrupts only, the endpoint interrupt status is returned by calling USBIntStatusEndpoint(). The bit values returned are defined in the second list of values. This call clears the source of all of the control status interrupts. The following are the meanings of all USB_INTCTRL_ flags and the node from which they are sourced: USB_INTCTRL_ALL - All of the status interrupts. USB_INTCTRL_CONTROL() - Some of these flags are only valid in Host mode, some are only valid in Device mode, and some are valid in both modes. USB_INTCTRL_BABBLE - A USB device has detected that USB_INTCTRL_VBUS_ERR - A VBUS error has occurred (Host Only). USB_INTCTRL_RESUME - Session Request Detected on A-side of cable USB_INTCTRL_SESSION - Session End Detected (Device Only) USB_INTCTRL_DISCONNECT - Device Disconnected Detected (Host Only) USB_INTCTRL_CONNECT - Device Connected Detected (Host Only) USB_INTCTRL_SOF - Start of Frame Detected USB_INTCTRL_BABBLE - USB controller detected a device signaling past the end of a frame (Host Only) USB_INTCTRL_RESET - Reset signaling detected by device (Device Only) USB_INTCTRL_RESUME - Resume signaling detected. USB_INTCTRL_SUSPEND - Suspend signaling detected by device (Device Only) USB_INTCTRL_DETECT - OTG cable mode detect has completed (OTG Only) USB_INTCTRL_POWER_FAULT - Power fault detected (Host Only) |
| uint32_t USBIntStatusEndpoint(uint32_t ui32Base) | ui32Base specifies the USB module base address. | Read endpoint interrupt status for a USB controller. This call returns the current status for endpoint interrupts only, the control interrupt status is returned by calling USBIntStatusControl(). The bit values returned are defined in the second list of values. This call clears the source of all of the endpoint interrupts. The bit values returned are defined in the USB_INTEP_ values. USB_INTEP_RX - All of the receive endpoint interrupts USB_INTEP_TX - All of the transmit endpoint interrupts USB_INTEP_EP0 - Handle both host and device modes with all endpoints. This call clears the source of all of the endpoint interrupts. |
