# ## 9.4.7 The USB Initializations and Configurations

The USB initializations and configurations process can be divided into three layers:

+   1. Enable and clock the USB controller and related GPIO Ports and pins
+   2. USB control pins configurations
+   3. Endpoint configurations

# ## 9.4.7.1 Enable and Clock the USB Controller and Related GPIO Ports and Pins

Perform the following operations to complete this configuration:

+   - To drive the USB Controller, the clock must be enabled via the RCCGCUSB register. In addition, the clock to the appropriate GPIO module must be enabled via the RCGCGPIO register. Configure the PMx fields in the GPIOPCTL register and AFSEL bits on the GPIOAFSEL register to assign the USB signals to the appropriate pins (refer to Table 9.18).
+   - The initial configuration also requires that the processor enables the USB and USB controller's physical layer interface (PHY) before setting any registers. When the USB module is in operation, MOSC must be the clock source, either with or without using the PLL, and the system clock must be at least 20MHz.
+   - The next step is to enable the USB PLL so that the correct clocking is provided to the PHY. To ensure that the voltage is supplied to the bus correctly, the external power control signal, USB0EPEN, should not be driven on start up by configuring the USB0EPEN and USB0PFLT pins to be controlled by the USB controller and not exhibit their default GPIO behavior. This step is necessary since the USBEPEN is not used in the host mode to control an external power source to supply power to the USB bus.
+   - When used in the OTG mode, USB0VBUS and USB0ID do not require any configuration as they are dedicated pins for the USB controller and directly connect to the USB connector's VBUS and ID signals.
+   - If the USB controller is used as either a dedicated host or device, the DEVMODOTG and DEVMOD bits in the USBGeneral-Purpose Control and Status (USBGPCS) register can be used to connect the USB0VBUS and USB0ID inputs to fixed levels internally, allowing the PBO and PB1 pins for GPIO usage.
+   - For proper self-powered Device operation, the VBUS value must still be monitored to assure that if the host removes VBUS, the self-powered Device disables the D+/D- pull-up resistors. This function can be accomplished by connecting a standard GPIO to VBUS.

# ## 9.4.7.2 USB Control Pins Configurations

When the USB controller is acting as a host, it is controlled by two signals that are attached to an external voltage supply that provides power to VBUS. The host controller uses the USB0EPEN signal to enable or disable the external power to the USB0VBUS pin on the USB connector. An input pin, USB0PFLT, provides feedback when there has been a power fault on VBUS. The USB0PFLT signal can be configured to automatically negate the USB0EPEN signal to disable power, and/or it can generate an interrupt to the interrupt controller to allow software to handle the power fault condition.

Optionally, when using the device controller portion of the USB controller in a system that also provides host functionality, the power to VBUS must be disabled to allow the external Host controller to supply power. Usually, the USB0EPEN signal is used to control