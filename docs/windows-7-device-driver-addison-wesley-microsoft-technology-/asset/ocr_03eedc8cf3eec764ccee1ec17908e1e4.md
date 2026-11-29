wake signal. KMDF transitions the device out of the D0 state soon after the wake signal is successfully enabled. The driver should not yet perform any tasks related to power state change; KMDF calls the driver's EvtDeviceDOExit function to do that.

The EvtDeviceDisarmWakeFromS0 and EvtDeviceDisarmWakeFromSx callbacks should undo any device-specific tasks that the driver performed to enable the wake signal for its device. KMDF calls the disarm callbacks after EvtDeviceDOEntry has returned the device to the D0 state.

The Featured Toaster sample registers the ToasterEvtDeviceWakeArm function for both the EvtDeviceArmWakeFromS0 and EvtDeviceArmWakeFromSx events. Likewise, it registers ToasterEvtDeviceWakeDisarm for both the EvtDeviceDisarmWakeFromS0 and EvtDeviceDisarmWakeFromSx events.

In the Featured Toaster sample, these callbacks are stubs.

If the device triggers a wake signal when the system is in S0 or Sx, the EvtDeviceWakeFromS0Triggered and EvtDeviceWakeFromSxTriggered events occur, respectively. KMDF calls these functions after the driver's EvtDeviceDOEntry callback and before the EvtDeviceDisarmWakeFromS0 or EvtDeviceDisarmWakeFromSx callback. The wake-triggered callback should perform any tasks that are required after the wake signal is triggered, but should not disarm the wake signal.

The Featured Toaster sample registers the ToasterEvtDeviceWakeTriggered callback for both the EvtDeviceWakeFromS0Triggered and EvtDeviceWakeFromSxTriggered events. In the sample, this callback is a stub.