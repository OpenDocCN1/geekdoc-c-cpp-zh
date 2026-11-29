Initially, the names **WdfMemoryCopyFromBuffer** and **WdfMemoryCopyToBuffer** might appear somewhat confusing. Remember that the word “Memory” in the name means that the function acts on a **WDFMEMORY** object and copies data to or from a program buffer into that object. Thus, **WdfMemoryCopyFromBuffer** copies data from the driver’s internal buffer into a **WDFMEMORY** object, so it is used for read requests. **WdfMemoryCopyToBuffer** copies data to the driver’s internal buffer, so it is used for write requests.

When the driver has satisfied the I/O request, it calls **WdfRequestCompleteWithInformation**, which completes the underlying I/O request with the specified status and passes the number of bytes read or written.

The Simple Toaster sample’s **EvtIoRead**, **EvtIoWrite**, and **EvtIoDeviceControl** callbacks are essentially stubs. Although the **Toaster-EvtIoRead** function calls **WdfRequestRetrieveOutputBuffer-Memory** to get the output buffer and the **ToasterEvtIoWrite** function calls **WdfRequestRetrieveInputMemory** to get the input buffer, neither function reads, writes, or returns any data. Therefore, none of these I/O event callbacks is reproduced here.

# 9.5 Sample Software-Only Driver

The **Featured Toaster** sample extends the **Simple Toaster** sample by adding support for the following features:

+   - File create and close requests.
+   - Additional device object attributes.
+   - Plug and Play and power management events.
+   - Windows management instrumentation (WMI).

This sample is supplied in **ToasterFuncFeatured** and supports the same features as the **Featured2 Toaster** sample for WDM, which is provided in the WDK.

# 9.5.1 File Create and Close Requests

File object events occur when applications and kernel-mode components that open a handle to the device issue create, close, and cleanup requests