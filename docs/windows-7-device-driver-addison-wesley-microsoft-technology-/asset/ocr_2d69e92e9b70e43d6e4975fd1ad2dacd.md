Although implementing synchronization is much less complicated in KMDF drivers than in WDM drivers, you should nevertheless be familiar with the basics of Windows IRQL, synchronization, and locking.

# ## 7.4.1 Synchronization Scope

KMDF provides configurable concurrency control, called *synchronization scope*, for the callbacks of several types of objects. An object's synchronization scope determines whether KMDF invokes certain event callbacks on the object concurrently.

KMDF define the following synchronization scopes:

+   ■ Device scope means that KMDF does not call certain I/O event callbacks concurrently for an individual device object or any file objects or queues that are children of the device object. Specifically, device scope applies to the following event callbacks: EvtDeviceFileCreate, EvtFileCleanup, EvtFileClose, EvtIoDefault, EvtIoRead, EvtIoWrite, EvtIoDeviceControl, EvtIoInternalDeviceControl, EvtIoStop, EvtIoResume, EvtIoQueueState, EvtIoCanceledOnQueue, and EvtRequestCancel. However, callbacks for different device objects that were created by the same driver object can be called concurrently. Internally, KMDF creates a *synchronization lock* for each device object. To implement device synchronization scope, KMDF acquires this lock before invoking any of the device callbacks.

+   ■ Queue scope means that KMDF does not call certain I/O callbacks concurrently on a per-queue basis. If a Kernel Mode Driver specifies queue scope for a device object, some callbacks for the device object and its queues can run concurrently. However, the following callbacks for an individual EvtIoDefault, EvtIoRead, EvtIoWrite, EvtIoDeviceControl, EvtIoInternalDeviceControl, EvtIoStop, EvtIoResume, EvtIoQueueState, EvtIoCanceledOnQueue, and EvtRequestCancel. If the driver specifies queue scope, KMDF creates a synchronization lock for each queue object and acquires this lock before invoking any of the listed callbacks.

+   ■ No scope means that KMDF does not acquire any locks and can call any event callback concurrently with any other event callback. The driver must create and acquire all its own locks. By default,