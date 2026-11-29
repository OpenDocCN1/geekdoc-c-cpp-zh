
Drivers should implement the OnIoStop method for any request that might take a long time to complete or that might not complete, such as a request for asynchronous input. OnIoStop provides a good user experience for laptops and other power-managed systems.

## 3.7.5 Completing I/O Requests

To complete an I/O request, a driver calls IWDFIoRequest::Complete or CompleteWithInformation. In response, UMDF completes the underlying I/O request from the system and then deletes the I/O request object and any child objects. If the driver implements the IObjectCleanup::OnCleanup method for the request object, UMDF invokes that method before completing the underlying system I/O request, so that the system I/O request itself is still valid when the call-back runs. Because the underlying request is still valid, the UMDF driver has access to its parameters and memory buffers.

After Complete or CompleteWithInformation returns, the I/O request object and its resources have been released. The driver must not attempt to access the object or any of its resources, such as parameters and memory buffers that were passed in the request.

If the request was dispatched from a sequential queue, the driver's call to complete the request might cause UMDF to deliver the next request in the queue. (If the queue is configured for parallel dispatching, UMDF can deliver another request at any time.) If the driver holds any locks while it calls Complete or CompleteWithInformation, it must ensure that its event callback methods for the queue do not use the same locks because a deadlock might occur. In practice, this is difficult to ensure, so the best practice is not to call Complete or CompleteWithInformation while holding a lock.

## 3.7.6 Adaptive Time-outs

Drivers for Windows 7 should follow the Windows guidelines for I/O completion and cancellation, which require that drivers:

- Support cancellation for I/O requests that might take an indefinite period of time to complete.
- Complete I/O requests within a reasonable period (generally, 10 seconds or less) after cancellation.
- Do not block I/O thread for an unreasonable period while performing I/O. UMDF I/O threads are a limited resource, so blocking on such a thread for a long time can decrease driver performance.

To aid User Mode Drivers in conforming to these guidelines, UMDF supports adaptive time-outs. UMDF tracks the progress on critical I/O operations that can hold up the system if delayed. Critical operations include cleanup, close, cancellation, and Plug and Play and power requests.

When the reflector passes a critical request to the driver host process, it watches for progress to ensure that I/O operations are proceeding. While such a request is pending, the User Mode Driver must complete an operation at regular intervals until it has completed the critical request. If the time-out period expires, the reflector terminates the host process and reports the problem through Windows Error Reporting (WER). By default, the time-out is currently one minute. If the driver must perform operations that take a long time to complete, it should handle them asynchronously, create a separate thread to handle them, or handle them in a user work item.

## 3.8 Self-Managed I/O

Some drivers have I/O paths that do not go through queues or are not subject to power management. UMDF provides self-managed I/O features to support these requirements.

The self-managed I/O callbacks correspond directly to Plug and Play and power management state changes, and the automatic queuing feature in UMDF is built around the same mechanism. These routines are called with a pointer to the IWDFDevice interface and no other parameters. If a driver implements the IPnpCallbackSelfManagedIo interface, UMDF calls its methods at the designated times so that the driver can perform whatever actions it requires.

Table 3.4 lists the methods of this interface and indicates when each is called.

## Table 3.4 Self-Managed I/O Methods

| Method | When Called |
| :--- | :--- |
| OnSelfManagedIoCleanup | During device removal, after calling OnSelfManagedIoSuspend |
| OnSelfManagedIoFlush | After device removal has completed. |
| OnSelfManagedIoInit | During device start-up, after the framework has called the driver's IPnpCallback::OnDoEntry callback function for the first time. |
| OnSelfManagedIoRestart | When the device returns from a low-power state to its working (D0) state; called only if UMDF previously called the driver's OnSelfManagedIoSuspend method. |
| OnSelfManagedIoStop | Suspend method. Not currently called. |
| OnSelfManagedIoSuspend | When one of the following is true:<br>* The device is about to enter a low-power state.<br>* The device is being removed or was surprise-removed.<br>* The Plug and Play manager is preparing to redistribute the system's hardware resources among the system's attached devices. |

## 3.9 Synchronization Issues

Because Windows is a preemptive, multitasking operating system, multiple threads can try to access shared data structures or resources concurrently and multiple driver routines can run concurrently. To ensure data integrity, all drivers must synchronize access to shared data structures.

For UMDF drivers, ensuring proper synchronization requires attention to several areas:

- The number of concurrently active requests that are dispatched from a particular queue.
- The number of concurrently active callbacks for a particular device object.
- The driver utility functions that access object-specific data.

The dispatch method for an I/O queue controls the number of requests from the queue that can concurrently be active in the driver, as described in “Dispatch Type” earlier. Limiting concurrent requests does not, however, resolve all potential synchronization issues. Concurrently active callbacks on the same object might require access to shared object-specific data. Similarly, driver utility functions might share object-specific data with callbacks. For example, a driver’s cleanup and cancellation methods often use the same data as its dispatch (read, write, and device I/O control) callbacks.

UMDF provides configurable concurrency control, called the synchronization model or locking constraint, for the callbacks of several types of objects. An object’s synchronization model determines whether UMDF invokes certain event callbacks on the object concurrently.

UMDF defines two synchronization models: device scope and no scope.

Device Scope means that UMDF does not call certain I/O event callbacks concurrently for an individual device object or any file objects or queues that are children of the device object. Specifically, device scope applies to the following event callbacks:

- IFileCallbackCleanup::OnCleanupFile
- IFileCallbackClose::OnCloseFile
- IQueueCallbackCreate::OnCreateFile
- IQueueCallbackDefaultIoHandler::OnDefaultIoHandler
- IQueueCallbackDeviceIoControl::OnDeviceIoControl
- IQueueCallbackIoResume::OnIoResume
- IQueueCallbackIoStop::OnIoStop
- IQueueCallbackRead::OnRead
- IQueueCallbackStateChange::OnStateChange
- IQueueCallbackWrite::OnWrite
- IRequestCallbackCancel::OnCancel

However, callbacks for different device objects that were created by the same driver can be called concurrently. By default, UMDF uses device scope.

No Scope means that UMDF can call any event callback concurrently with any other event callback. The driver must create and acquire all its own locks.

A driver sets the synchronization mode by calling the SetLockingConstraint method of the IWDFDeviceInitialize interface before it creates the device object.

## 3.10 Locks

In addition to the synchronization for the configurable synchronization model, UMDF provides a lock for each device and I/O queue object. A driver can acquire and release this lock by using the IWDFObject::AcquireLock and IWDFObject::ReleaseLock methods. These methods are supported for IWDFDevice and IWDFIoQueue, which inherit from IWDFObject.

Driver code that runs outside an event callback sometimes must synchronize with code that runs inside an event callback. After acquiring the lock, the driver can safely access the object and perform other actions that affect the object. However, to prevent a deadlock, the driver must release the lock before calling any methods in the framework, such as IWDFRequest::CompleteWithInformation.

## 3.11 Plug and Play and Power Management Notification

UMDF implements integrated Plug and Play and power management support as an internal state machine. An event is associated with the transition to each state, and a driver can supply callbacks that are invoked at specific state changes.

UMDF is designed to work with drivers on an “opt-in” basis. A UMDF driver implements Plug and Play callback interfaces for only the events that affect its device. For example, some devices require intervention immediately after they are turned on and immediately before they are turned off. The driver for such a device can implement the
