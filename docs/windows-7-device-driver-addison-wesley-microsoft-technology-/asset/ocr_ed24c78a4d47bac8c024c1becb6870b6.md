# Device Operational End Sequence

+   1. Enable self-managed I/O, if driver supports it.
+   IPnpCallbackSelfManagedIo::OnSelfManageIoInit or OnSelfManagedIoRestart
+   2. Start power-managed queues.
+   (Called only if UM DF earlier invoked IQueueCallbackIoStop::OnIoStop during power-down.)
+   IQueueCallbackIoResume::OnIoResume
+   3. Notify driver of state change.
+   IPnpCallback::OnD0Entry
+   Restart from here if device is in low-power state
+   4. Prepare hardware for power.
+   IPnpCallbackHardware::OnPrepareHardware
+   Restart from here if rebalancing resources
+   5. Create device object.
+   IDRiverEntry::OnDeviceAdd
+   Device Arrived
+   Start Sequence Above

At the bottom of the preceding steps, the device is not present on the system. When the user plugs it in, UMDF begins by calling the driver's IDRiverEntry::OnDeviceAdd callback so the driver can create a device object to represent the device. UMDF continues calling the driver's callback routines by progressing up through the sequences above until the device is operational. If the device was stopped because the PnP manger was rebalancing system resources or if the device was physically present but not in the working state, not all of the steps are required, as the sequence shows.

# 3.13 Device Power-Down and Removal

UMDF might remove a device from the operational state for several reasons:

+   To put the device in a low-power state because the system is entering a sleep state