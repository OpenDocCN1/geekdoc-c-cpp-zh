SUSPEND mode by setting the RESUME bit in the USB Power (USBPOWER) register. The RESUME bit must be cleared after 10 ms (up to 15 ms) to end RESUME signaling.

# Start-of-Frame

When the USB controller is operating in the device mode, it receives a Start-Of-Frame (SOF) packet from the host once every 1 ms. When the SOF packet is received, the 11-bit frame number contained in the packet is written into the USB Frame Value (USBFRAME) register, and an SOF interrupt is also signaled and can be handled by the application. Once the USB controller has started to receive SOF packets, it expects one for each 1 ms. If no SOF packet is received after 1.00358 ms, the packet is assumed to have been lost, and the USBFRAME register is not updated. The USB controller continues and resynchronizes these pulses to the received SOF packets when these packets are successfully received again.

# USB RESET

When the USB controller works in the device mode and a RESET condition is detected on the USB bus, the USB controller automatically performs the following jobs:

+   1. Clears the USBFADDR register.
+   2. Clears the USB Endpoint Index (USBEPTIDX) register.
+   3. Flushes all endpoint FIFOs.
+   4. Clears all control/status registers.
+   5. Enables all endpoint interrupts.
+   6. Generates a RESET interrupt.

When the application software driving the USB controller receives a RESET interrupt, any open pipes are closed and the USB controller waits for bus enumeration to begin.

# Connect/Disconnect

The USB controller can be connected to the USB bus by software. The USB PHY can be switched between normal mode and nondriving mode by setting or clearing the SOFTCONN bit of the USBPOWER register. When the SOFTCONN bit is set to 1, the USB is placed in its normal mode, and the USBDP/USB0DM lines of the USB bus are enabled. At the same time, the USB controller does not respond to any USB signal except a USB RESET.

When the SOFTCONN bit is cleared, the USB is put into nondriving mode, USBDP/USB0DM lines are tri-stated, and the USB controller appears to be disconnected. The nondriving mode is the default mode so the USB controller appears disconnected until the SOFTCONN bit is set to 1. The application software can then choose when to set the PHY into its normal mode. Systems with a lengthy initialization procedure may use this to ensure that initialization is complete, and the system is ready to perform enumeration before connecting to the USB bus. Once the SOFTCONN bit is set, the USB controller can be disconnected by clearing this bit.

The point to be noted is that the USB controller does not generate an interrupt when the device is connected to the host. However, an interrupt is generated when the host terminates a session.

In summary, to connect a device to the USB bus, the following operations should be performed before it can be connected to the bus:

+   - When the device is in its default mode, nondriving mode, perform all necessary initializations and configurations for the selected device.