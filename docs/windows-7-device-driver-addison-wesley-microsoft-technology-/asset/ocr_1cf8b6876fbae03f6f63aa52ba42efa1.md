The PCIDRV sample creates two parallel queues and three manual queues, which are used as follows:

+   For write requests, the driver creates a parallel queue. If a write request cannot be satisfied immediately, the driver puts the request into an internal manual queue. (The queue is considered internal because only the driver, and not KMDF, adds requests to it.)

+   For read requests, the driver creates a manual queue.

+   For IOCTL requests, the driver creates a parallel queue. If the IOCTL cannot be satisfied immediately, the driver puts the request into an internal manual queue.

In this driver, each I/O queue is configured for a particular type of I/O request. Therefore, the driver does not create a default queue.

The code to create all the queues is excerpted from the **NICAllocateSoftwareResources** function (in the file **cidrvsys\hwNic_init.c**), which is called from the driver's **EvtDriverDeviceAdd** callback.

# 13.2.1 Code to Create Queues for Write Requests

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
```