
The PCIDRV sample creates two parallel queues and three manual queues, which are used as follows:

- For write requests, the driver creates a parallel queue. If a write request cannot be satisfied immediately, the driver puts the request into an internal manual queue. (The queue is considered internal because only the driver, and not KMDF, adds requests to it.)

- For read requests, the driver creates a manual queue.

- For IOCTL requests, the driver creates a parallel queue. If the IOCTL cannot be satisfied immediately, the driver puts the request into an internal manual queue.

In this driver, each I/O queue is configured for a particular type of I/O request. Therefore, the driver does not create a default queue.

The code to create all the queues is excerpted from the **NICAllocateSoftwareResources** function (in the file **cidrvsys\hwNic_init.c**), which is called from the driver's **EvtDriverDeviceAdd** callback.

## 13.2.1 Code to Create Queues for Write Requests

The following excerpt shows how the PCIDRV sample creates a parallel queue for incoming write requests. While requests are in this queue, KMDF handles cancellation without notifying the driver.

```
NTSTATUS    status;
WDF_IO_QUEUE_CONFIG   ioQueueConfig;
WDF_OBJECT_ATTRIBUTES attributes;
......
WDF_IO_QUEUE_CONFIG_INIT (
    &ioQueueConfig,
    WdfIoQueueDispatchParallel
);
ioQueueConfig.EvtIoWrite = PciDrvEvtIoWrite;
status = WdfIoQueueCreate (
    FdoData->WdfDevice,
    &ioQueueConfig,
    WDF_NO_OBJECT_ATTRIBUTES,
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

if (!NT_SUCCESS (status))
{
    return status;
}
```

To create the manual internal queue for its pending write requests, the driver configures a **WDF_IO_QUEUE_CONFIG** structure, this time setting the queue type to **WdfIoQueueDispatchManual**, which indicates that the driver requests items from the queue when it is ready. It then creates the queue by calling **WdfIoQueueCreate**. The driver does not configure the queue for any particular type of I/O request because the driver itself determines which request to queue. KMDF does not put any request in this queue because the driver did not call **WdfDeviceConfigureRequestDispatching**. However, KMDF handles power management and request cancellation.

## 13.2.2 Code to Create Queues for Read Requests

The driver creates a manual queue for read requests in the same way that it did for write requests. The only difference is that it configures the queue for request dispatching, so that KMDF places read requests directly into the queue. The driver creates the queue as follows:

```
WDF_IO_QUEUE_CONFIG_INIT (
    &ioQueueConfig,
    WdfIoQueueDispatchManual
 );

status = WdfIoQueueCreate (
    FdoData->WdfDevice,
    &ioQueueConfig,
    WDF_NO_OBJECT_ATTRIBUTES,
    &FdoData->PendingReadQueue
 );

if (!NT_SUCCESS (status))
{
    return status;
}

status = WdfDeviceConfigureRequestDispatching (
    FdoData->WdfDevice,
    FdoData->PendingReadQueue,
    WdfRequestTypeRead
 );

if (!NT_SUCCESS (status))
{
    ASSERT (NT_SUCCESS (status));
    return status;
}
```

## 13.2.3 Code to Create Queues for Device I/O Control Requests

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
{
    ASSERT (NT_SUCCESS (status));
    return status;
}

// Create internal queue for pending IOCTL requests.
WDF_IO_QUEUE_CONFIG_INIT (
    &ioQueueConfig,
    WdfIoQueueDispatchManual
);

status = WdfIoQueueCreate (
    FdoData->WdfDevice,
    &ioQueueConfig,
    WDF_NO_OBJECT_ATTRIBUTES,
    &FdoData->PendingIoctlQueue
);

if (!NT_SUCCESS (status))
{
    return status;
}
```

The driver configures these two queues exactly as it did the parallel and manual queues for write requests. The only difference is that it set a callback for EvtDeviceIoControl instead of EvtIoWrite and configures request dispatching for WdfRequestTypeDeviceControl instead of WdfRequestTypeWrite.

## 13.3 Handling Requests from a Parallel Queue

KMDF delivers I/O requests from a parallel queue by calling the appropriate callback function that the driver registered for the queue. For example, the PCIDRV sample configures its parallel device I/O control queue, which accepts only WdfRequestTypeDeviceControl requests, with an EvtIoDeviceControl callback.

The driver's actions in the callback depend on the type of I/O that is required to satisfy the request. If the request required DMA, the driver should retrieve a pointer to the device context area and then set up the DMA transaction.

For I/O requests that do not involve DMA, a driver takes the following steps:

- 1. Gets the parameters for the I/O request.
- 2. Parses the parameters.
- 3. Performs the requested I/O or manually requeues the request for later processing.

## 13.3.1 Code to Handle I/O Requests

The following code shows how the PCIDRV sample handles certain device I/O control requests. The PciDrvEvtIoToDeviceControl function is the driver's EvtIoDeviceControl callback for one of its parallel queues and appears in the pciDrvSys\PciDrv.c source file.

```
VOID
PciDrvEvtIoToDeviceControl (
    IN WDFQUEUE Queue,
    IN WDFREQUEST Request,
    IN size_t OutputBufferLength,
    IN size_t InputBufferLength,
    IN ULONG IoControlCode
    )
{
    NTSTATUS status = STATUS_SUCCESS;
    PPDO_DATA pdoData = NULL;
    WDFDEVICE hDevice;
    WDF_REQUEST_PARAMETERS params;

    UNREFERENCED_PARAMETER (OutputBufferLength);
    UNREFERENCED_PARAMETER (InputBufferLength);

    hDevice = WdfIoQueueGetDevice (Queue);
    fdoData = FdoGetData (hDevice);

    WDF_REQUEST_PARAMETERS_INIT (&params);

    WdfRequestGetParameters (
        Request,
        &params
    );

    switch (IoControlCode)
    {
        case IOCTL_NDISPROT_QUERY_OID_VALUE:
            ASSERT ((IoControlCode & 0x3) ==
                METHOD_BUFFERED);
            NICHandleQueryOldRequest (
                Queue,
                Request,
                &params
                );
            break;

        // code omitted
        // ...

        case IOCTL_NDISPROT_INDICATE_STATUS:
            status = WdfRequestForwardToIoQueue (Request,
                fdoData->PendingIoctlQueue);
            if (!NT_SUCCESS (status))
            {
                WdfRequestComplete (Request, status);
                break;
            }
        break;

        default:
            ASSERTMSG (FALSE, "invalid IOCTL request\n");
            WdfRequestComplete (Request,
                STATUS_INVALID_DEVICE_REQUEST);
            break;
    }

    return;
}
```

The driver requires access to its device object context area, so it starts by calling WdfIoQueueGetDevice, which returns a handle to the device object that is associated with the I/O queue. It then passes the returned handle to FdoGetData, the accessor function for its device context area, which returns a pointer to the context area.

Next, the driver retrieves the parameters that were passed with the I/O request. KMDF defines the WDF_REQUEST_PARAMETERS structure for this purpose. The driver initializes the structure by calling WDF_REQUEST_PARAMETERS_INIT and then passes it to the WdfRequestGetParameters method. This method fills in the requested
