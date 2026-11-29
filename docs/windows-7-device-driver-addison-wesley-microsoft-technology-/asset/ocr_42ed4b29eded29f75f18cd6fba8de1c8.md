| Type of Object | Callback Interfaces | Description |
| :--- | :--- | :--- |
| I/O request | IQueueCallbackDeviceIoControl<br>IQueueCallbackIoResume<br>IQueueCallbackIoStop<br>IQueueCallbackRead<br>IQueueCallbackWrite<br>IImpersonateCallback<br>IRequestCallbackCancel<br>IRequestCallbackRequestCompletion | Handles device I/O control requests.<br>Resumes processing an I/O request after its queue has been stopped.<br>Stops processing an I/O request because its queue is stopping.<br>Handles read requests.<br>Handles write requests.<br>Provides impersonation for certain Win32 I/O operations.<br>Handles cancellation of an I/O request.<br>Handles completion of an I/O request. |

# 3.4 UMDF Driver Features

UMDF drivers can call methods in the framework and can use the Win32 API and other Windows user mode features.

Every UMDF driver must do the following:

+   - Support the DllGetClassObject export that is required by COM.
+   - Implement the IClassFactory interface to create a driver object.
+   - Implement the IDriverEntry interface on the driver class.

UMDF drivers are implemented as in-process COM servers. The COM run-time environment requires the DLL export DllGetClassObject, which must return an IClassFactory interface so that UMDF can create the driver callback object.

The IDriverEntry interface includes methods that initialize and uninitialize the driver and perform other required tasks when the device is added to the system. UMDF calls these methods when the driver is loaded