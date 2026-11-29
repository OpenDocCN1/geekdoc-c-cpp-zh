The driver calls WdfDeviceInitSetPowerPolicyEventCallbacks to record these callbacks in the DeviceInit structure. Finally, it passes the DeviceInit structure in its call to WdfDeviceCreate to create the WDFDEVICE object. (The excerpt shown here omits the code that registers file object events and sets additional device object attributes; this code was shown previously.)

# 10.2 Managing Power Policy

After the driver creates the device object, it sets additional power policy options related to idling and wake signals before its EvtDriverDeviceAdd callback returns. The idle settings include the following:

+   - Idle time-outs, so that KMDF can transition the device out of the working state when it is not being used.
+   - The power state in which to idle the device.
+   - A Boolean that indicates whether a user can change the idle settings.

The WDF_DEVICE_POWER_POLICY_IDLE_SETTINGS_INIT function initializes the structure that holds the idle settings. The driver passes a pointer to the structure and an enumerator that describes whether the device can generate a wake signal when the system is in S0 (the fully powered, operational state). The IdleCannotWakeFromS0 enumerator indicates that the device and driver do not support wake-up for SO. IdleCanWakeFromS0 indicates that the device and driver support wake-up from S0. USB drivers that support Selective Suspend specify IdleUsbSelectiveSuspend.

The driver also sets a 60-second idle time-out, which indicates that the framework will attempt to put the device in a low-power state when it has been idle for more than 60 seconds.

By default, KMDF puts the driver in state D3 when idle and enables the user to control the idle settings. A driver can change these defaults by setting values for the DxState field and the UserControlOfIdleSettings field in the WDF_DEVICE_POWER_POWER_IDLE_SETTINGS structure.