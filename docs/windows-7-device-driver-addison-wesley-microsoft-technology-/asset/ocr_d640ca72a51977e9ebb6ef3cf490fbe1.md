```
if (!NT_SUCCESS (status))
{
    ASSERT (NT_SUCCESS (status));
    return status;
}
```

# 13.2.3 Code to Create Queues for Device I/O Control Requests

The driver creates a second pair of parallel and internal manual queues for IRP_MJ_DEVICE_IO_CONTROL requests, just as it did for write requests, as follows:

```
WDF_IO_QUEUE_CONFIG_INIT (
    &ioQueueConfig,
    WdfIoQueueDispatchParallel
);

ioQueueConfig.EvtIoDeviceControl =
    PciDrvEvtIoDeviceControl;

status = WdfIoQueueCreate (
    FdoData->WdfDevice,
    &ioQueueConfig,
    WDF_NO_OBJECT_ATTRIBUTES,
    &FdoData->IoctlQueue
);

if (!NT_SUCCESS (status))
{
    return status;
}

status = WdfDeviceConfigureRequestDispatching (
    FdoData->WdfDevice,
    FdoData->IoctlQueue,
    WdfRequestTypeDeviceControl
);

if (!NT_SUCCESS (status))
```