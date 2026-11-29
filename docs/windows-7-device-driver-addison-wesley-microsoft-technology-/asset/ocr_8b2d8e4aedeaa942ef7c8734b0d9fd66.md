# 13.7.3 Implementing a Watchdog Timer

The PCIDRV sample uses self-managed I/O to implement a watchdog timer, which is used during hardware link detection to check for hangs. Implementing the watchdog timer involves the following driver tasks:

+   - Setting callbacks for the self-managed I/O events.
+   - Initializing the timer in EvtDeviceSelfManagedIoInit.
+   - Stopping the timer in EvtDeviceSelfManagedIoSuspend.
+   - Restarting the timer in EvtDeviceSelfManagedIoRestart.
+   - Deleting the timer and resources in EvtDeviceSelfManagedIoCleanup.

The PCIDRV sample does not implement the EvtDeviceSelfManagedIoFlush callback because no I/O requests are involved in its self-managed I/O. The suspend and clean-up callbacks are sufficient.

A driver registers its self-managed I/O callbacks by setting their entry points in the WDF_PNP_POWER_CALLBACKS structure along with the other Plug and Play and power event callbacks (such as EvtDxeDeviceDOEntry and EvtDxeDeviceDOExit, among others). The driver sets these in the EvtDriverDeviceAdd callback, before it creates the WDFDEVICE object.

# 13.7.3.1 Code to Set Self-Managed I/O Callbacks

The PCIDRV sample registers these callbacks in the PciDrvEvtDeviceAdd function in pciDrv.c:

```
WDF_PNPPOWER_EVENT_CALLBACKS pnpPowerCallbacks;

//
// Initialize the PnpPowerCallbacks structure.
//
WDF_PNPPOWER_EVENT_CALLBACK_INIT (&pnpPowerCallbacks);

//
// Set entry points for self-managed I/O callbacks.
//
pnpPowerCallbacks.EvtDeviceSelfManagedIoInit =
    PciDrvEvtDeviceSelfManagedIoInit;
pnpPowerCallbacks.EvtDeviceSelfManagedIoCleanup =
    PciDrvEvtDeviceSelfManagedIoCleanup;
```