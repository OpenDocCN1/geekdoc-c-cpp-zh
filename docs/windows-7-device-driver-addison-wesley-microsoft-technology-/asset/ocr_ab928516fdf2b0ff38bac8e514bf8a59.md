powered up, and the other occurs when the device is removed or powered down. The following are the two most commonly used pairs:

+   EvtDeviceDOEntry and EvtDeviceDOExit, which are called immediately after the device enters the working state and before it exits the working state.

+   EvtDevicePrepareHardware and EvtDeviceReleaseHardware, which are called before the device enters the working state and after it exits the working state. Typically, drivers map and unmap hardware resources in these callbacks.

KMDF defines the WDF_PNPPOWER_EVENT_CALLBACKS structure to hold the Plug and Play and power settings and provides a function to record the information from that structure into the WDFDEVICE_INIT structure. It also includes a method to set the Plug and Play and power management callbacks. Thus, to register its Plug and Play and power management callbacks, a driver

+   1. Calls WDF_PNPPOWER_EVENT_CALLBACKS_INIT to initialize a WDF_PNPPOWER_EVENT_CALLBACKS structure.

+   2. Sets entry points in the WDF_PNPPOWER_EVENT_CALLBACKS structure for its Plug and Play and power management event callbacks.

+   3. Calls WdfDeviceInitSetPnpPowerEventCallbacks, passing pointers to the WDFDEVICE_INIT structure and the completed WDF_PNPPOWER_EVENT_CALLBACKS structure.

A driver that manages power policy for its devices also must provide callback functions for power policy events, such as arming and disarming wake signals. The following are the power policy event callbacks:

+   EvtDeviceArmWakeFromS0, which is called to arm the device to wake the system from S0, the system working state.

+   EvtDeviceDisarmWakeFromS0, which is called to disarm wake signals from S0.

+   EvtDeviceWakeFromS0Triggered, which is called when the system is in S0 and the wake signal is triggered.

+   EvtDeviceArmWakeFromSx, which is called to arm the device to wake the system from one of the lower-powered system sleep states.