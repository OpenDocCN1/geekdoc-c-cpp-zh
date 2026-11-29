```
&FdoData->WriteQueue // queue handle
);

if (!NT_SUCCESS (status))
{
    return status;
}

status = WdfDeviceConfigureRequestDispatching (
    FdoData->WdfDevice,
    FdoData->WriteQueue,
    WdfRequestTypeWrite );

if (!NT_SUCCESS (status))
{
    ASSERT (NT_SUCCESS (status));
    return status;
}
```

The driver calls WDF_IO_QUEUE_CONFIG_INIT to initialize the queue as a parallel queue. The queue holds only write requests, so the driver sets only an EvtIoWrite callback in the IO queue Config structure. It creates the queue, and then calls WdfDeviceConfigureRequestDispatching to configure the queue for requests of type WdfRequestTypeWrite only. All other I/O requests are directed to a queue that is configured for them or, if the driver has not configured a queue for them, are handled by the framework without being sent to the driver.

The PCIDRV sample also creates a manual queue into which to place pending write requests. The driver's EvtIoWrite callback places an I/O request in this internal queue when it cannot handle the request immediately.

The driver creates this queue as follows:

```
WDF_IO_QUEUE_CONFIG_INIT (
    &IoQueueConfig,
    WdfIoQueueDispatchManual
    );

status = WdfIoQueueCreate (
    FdoData->WdfDevice,
    &IoQueueConfig,
    WDF_NO_OBJECT_ATTRIBUTES,
    &FdoData->PendingWriteQueue
    );
```