To search the queue for a particular request, the driver calls **WdfIoQueueFindRequest**. This method returns a handle to the request but does not remove the request from the queue. The driver can inspect the request to determine whether it is the one that the driver was seeking. If not, the request stays in the queue and the driver can search again. If so, the driver can dequeue the request by calling **WdfIoQueueRetrieveFoundRequest**.

After the driver has removed a request from the queue, the driver “owns” that request. The driver must complete the request, forward it to another driver, or forward it to a different queue.

# 13.5.1 Code to Find a Request

The following function shows how the **PCIDRV** sample searches its manual device I/O control queue for a request with a particular function code and then retrieves that request. (The code is from the source file `pcidrv\sys\hw\wmi_req.c`, and it has been slightly abridged.)

```
NICGETIoctlRequest (
    IN  WDFQUEUE      Queue,
    IN  ULONG         FunctionCode,
    OUT WDFREQUEST*   Request
    )
{
    NTSTATUS        status = STATUS_UNSUCCESSFUL
    WDF_REQUEST_PARAMETERS  params;
    WDFREQUEST      WdfRequest;
    WDFREQUEST      prevTagRequest;

    WDF_REQUEST_PARAMETER_INIT (&params);

    *Request = NULL;
    prevTagRequest = tagRequest = NULL;

    do
    {
        WDF_REQUEST_PARAMETERS_INIT (&params);
        status = WdfIoQueueFindRequest (Queue,
                                        prevTagRequest,
                                        NULL,
                                        &params,
                                        &tagRequest);
```