As the preceding sequence shows, the UMDF power-down and removal sequence involves calling the corresponding “undo” callbacks in the reverse order from which UMDF called the methods that it invoked to make the device operational.

# ## 3.13.1 Surprise-Removal Sequence

If the user removes the device without warning, by simply unplugging it without using Device Manager or the Safely Remove Hardware utility, the device is considered surprise removed. When this occurs, UMDF follows a slightly different removal sequence. It also follows the surprise-removal sequence if another driver invalidates the device state (for example, a Kernel Mode Driver calls IoInvalidateDeviceState), even if the device is physically present.

In the surprise-removal sequence, UMDF calls the IPnpCallback::OnSurpriseRemoval callback to notify the driver that the device has unexpectedly been removed. This callback is not guaranteed to occur in any particular order with the other callbacks in the removal sequence.

Drivers for all removable devices must ensure that the callbacks in both the shutdown and startup paths can handle failure, particularly failures that are caused by the removal of the hardware. The reflector times out the driver if an attempt to access the hardware waits indefinitely.

The following sequence shows the surprise-removal sequence.

+   **Device Surprise Removed**
+   **Start here if device is in the working state**
+   1. Suspend self-managed I/O.
+   IPnpCallbackSelfManagedIo::OnSelfManagedIoSuspend
+   2. Stop power-managed queues.
+   IQueueCallbackIoStop::OnIoStop
+   3. Notify driver of state change.
+   IPnpCallback::OnD0Exit
+   **Start here if device is not in the working state**
+   4. Release hardware.
+   IPnpCallbackHardware::OnReleaseHardware
+   5. Purge power-managed queues.
+   IQueueCallbackIoStop::OnIoStop