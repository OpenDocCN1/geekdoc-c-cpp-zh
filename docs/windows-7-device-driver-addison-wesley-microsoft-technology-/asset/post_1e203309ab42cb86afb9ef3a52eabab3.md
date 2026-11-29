
Initially, the names **WdfMemoryCopyFromBuffer** and **WdfMemoryCopyToBuffer** might appear somewhat confusing. Remember that the word “Memory” in the name means that the function acts on a **WDFMEMORY** object and copies data to or from a program buffer into that object. Thus, **WdfMemoryCopyFromBuffer** copies data from the driver’s internal buffer into a **WDFMEMORY** object, so it is used for read requests. **WdfMemoryCopyToBuffer** copies data to the driver’s internal buffer, so it is used for write requests.

When the driver has satisfied the I/O request, it calls **WdfRequestCompleteWithInformation**, which completes the underlying I/O request with the specified status and passes the number of bytes read or written.

The Simple Toaster sample’s **EvtIoRead**, **EvtIoWrite**, and **EvtIoDeviceControl** callbacks are essentially stubs. Although the **ToasterEvtIoRead** function calls **WdfRequestRetrieveOutputBufferMemory** to get the output buffer and the **ToasterEvtIoWrite** function calls **WdfRequestRetrieveInputMemory** to get the input buffer, neither function reads, writes, or returns any data. Therefore, none of these I/O event callbacks is reproduced here.

## 9.5 Sample Software-Only Driver

The **Featured Toaster** sample extends the **Simple Toaster** sample by adding support for the following features:

- File create and close requests.
- Additional device object attributes.
- Plug and Play and power management events.
- Windows management instrumentation (WMI).

This sample is supplied in **ToasterFuncFeatured** and supports the same features as the **Featured2 Toaster** sample for WDM, which is provided in the WDK.

## 9.5.1 File Create and Close Requests

File object events occur when applications and kernel-mode components that open a handle to the device issue create, close, and cleanup requests on the device. Drivers that handle such requests must configure the device object with the appropriate callbacks.

To handle events, a driver can either receive the events from a queue or can supply an event callback that is invoked immediately. The driver's options are the following:

- To be called immediately, the driver supplies an EvtDeviceFileCreate callback and registers it from the EvtDriverDeviceAdd callback by calling WdfDeviceInitSetFileObjectConfig.
- To configure a queue to receive the requests, the driver calls WdfDeviceConfigureRequestDispatching and specifies WdfRequestTypeCreate. If the queue is not manual, the driver must register an EvtIoDefault callback, which is called when a create request arrives.

Queuing takes precedence over the EvtDeviceFileCreate callback—that is, if the driver both registers for EvtDeviceFileCreate events and configures a queue to receive such requests, KMDF queues the requests and does not invoke the callback. KMDF does not queue requests to a default queue; the driver must explicitly configure a queue to receive them.

In a function or bus driver, if a create request arrives for which the driver has neither registered an EvtDeviceFileCreate callback function nor configured a queue to receive create request, KMDF opens a file object to represent the device and completes the request with STATUS_SUCCESS. Therefore, any function or bus driver that does not accept create or open requests from user-mode applications—and thus does not register a device interface—must register an EvtDeviceFileCreate callback that explicitly fails such requests. Supplying a callback to fail requests ensures that a rogue user-mode application cannot gain access to the device.

If a filter driver does not handle create requests, KMDF by default forwards all create, cleanup, and close requests to the default I/O target (the next lower driver).

Filter drivers that handle create requests should perform whatever filtering tasks are required and then forward such requests to the default I/O target. If the filter driver completes a create request for a file object, it should set AutoForwardCleanupClose to WdfFalse in the file object configuration so that KMDF completes cleanup and close requests for the file object instead of forwarding them.

To handle file close and cleanup requests on a device handle, the driver supplies the EvtFileClose and EvtFileCleanup callbacks. It registers both of these callbacks in its EvtDriverDeviceAdd function.

### 9.5.1.1 Register EvtDeviceFileCreate and EvtFileClose Callbacks

The following code is excerpted from the **Featured Toaster's ToasterEvtDeviceAdd** function. It shows how the driver registers the EvtDeviceFileCreate and EvtFileClose callbacks.

```
WDF_FILEOBJECT_CONFIG_INIT(
    &fileConfig,
    ToasterEvtDeviceFileCreate,
    ToasterEvtFileClose,
    WDF_NO_EVENT_CALLBACK // not interested in Cleanup
);

WdfDeviceInitSetFileObjectConfig(DeviceInit,
    &fileConfig,
    WDF_NO_OBJECT_ATTRIBUTES);
```

As the example shows, the driver initializes a WDF_FILEOBJECT_CONFIG structure by calling the configuration function and supplying pointers to its EvtDeviceFileCreate and EvtFileClose callbacks. The driver does not implement the EvtFileCleanup callback, so it supplies WDF_NO_EVENT_CALLBACK instead of a third function pointer.

It then calls WdfDeviceInitSetFileObjectConfig to record these settings in the WDFDEVICE_INIT structure (DeviceInit), which the framework uses later when it creates the device object.

The EvtDeviceFileCreate and EvtFileClose functions are stubs in the Featured Toaster driver, so they are not shown here.

## 9.5.2 Additional Device Object Attributes

The Featured Toaster sample sets three more attributes for the device object than the Simple Toaster sample does:

- Synchronization scope
- Execution level
- An EvtCleanupCallback function

### 9.5.2.1 Synchronization Scope

The synchronization scope determines which of the callbacks for a device or queue object KMDF calls concurrently and which it calls sequentially. The following are the possible scopes:

- Device scope (WdfSynchronizationScopeDevice) means that KMDF does not make concurrent calls to certain I/O event callbacks for the queue or file objects that are children of the device object.
- Queue scope (WdfSynchronizationScopeQueue) means that KMDF does not call certain I/O event callbacks concurrently for the individual queue objects that are children of the object.
- No scope (WdfSynchronizationScopeNone) means that KMDF does not acquire any locks and can call any event callback concurrently with any other event callback. This is the default value for the WDFDRIVER object, which is the root object.
- Default scope (WdfSynchronizationScopeInheritFromParent) means that the object uses the same scope as its parent object. This is the default value for all objects other than the WDFDRIVER object.

By setting synchronization scope to device level (WdfSynchronizationScopeDevice), a driver tells KMDF to synchronize calls to certain I/O event callbacks (such as EvtIoRead, EvtIoWrite, and so forth) for queue and file objects that are children of the device object so that only one such callback executes at any given time. In effect, the callbacks execute synchronously. Because only one callback runs at a time, the driver is not required to hold locks to protect data that the callbacks share, such as the device context area.

Drivers can use these KMDF synchronization techniques (sometimes called frameworks locking) to synchronize access to their own hardware and their internal data. However, drivers should not use these techniques when calling externally, particularly to WDM drivers, because KMDF might hold a lock when the WDM driver does not expect it. This problem can occur because of IRQL restrictions or when the WDM driver eventually calls back into the KMDF driver, which results in a deadlock.

### 9.5.2.2 Execution Level

The execution level indicates the IRQL at which KMDF should call the event callback for the object. A driver can select PASSIVE_LEVEL (WdfExecutionLevelPassive), DISPATCH_LEVEL (WdfExecutionLevelDispatch), or the default level (WdfExecutionLevelDefault). If the driver sets the default execution level for an object, KMDF does not require callbacks at a particular IRQL, but can call them at any IRQL <= DISPATCH_LEVEL. For example, KMDF would call the routines at DISPATCH_LEVEL if an upper-level driver or KMDF itself already holds a spin lock.

Setting dispatch execution level for an object does not force its callbacks to occur at DISPATCH_LEVEL. Instead, it indicates that the callbacks are designed to be called at DISPATCH_LEVEL and so do not take any actions that might cause a page fault. If such a callback requires synchronization, KMDF uses a spin lock, which raises IRQL to DISPATCH_LEVEL.

Selecting passive execution level means that KMDF calls the callbacks at PASSIVE_LEVEL, even if it must queue a work item to do so. This level is typically useful only for very basic drivers, such as the Toaster sample. The Featured Toaster driver specifies WdfExecutionLevelPassive, thus ensuring that certain callbacks are called at PASSIVE_LEVEL so it can use pageable data in all such callbacks.

Most drivers must coexist in a stack with WDM drivers and therefore should accept the default.

### 9.5.2.3 EvtCleanupCallback Function

KMDF calls the object's EvtCleanupCallback callback when the object is being deleted, so that the driver can perform any cleanup related to the object. Device objects are typically deleted during device removal processing, so the EvtCleanupCallback for a device object is not called unless the device is removed.

If the device explicitly takes out a reference on an object (by calling WdfObjectReference), it must implement EvtCleanupCallback for that object so that it can release the reference. This callback also typically deallocates memory buffers that the driver previously allocated on a per-object basis and stored in the object context area.
