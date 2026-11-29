# ## 6.7.4 Retrieving Buffers from I/O Requests

The **WDFMEMORY** object encapsulates the I/O buffers that are supplied for an I/O request. To enable device drivers to handle complicated requests with widely scattered buffers, any number of **WDFMEMORY** objects may be associated with a **WDFREQUEST**.

The **WDFMEMORY** object represents a buffer that the framework manages. The object can be used to copy memory to and from the driver and the buffer represented by the **WDFMEMORY** handle. In addition, the driver can use the underlying buffer pointer and its length for complex access, such as casting to a known data structure.

Like other KMDF objects, **WDFMEMORY** objects have reference counts and persist until all references to them have been removed. The buffer that underlies the **WDFMEMORY** object, however, might not be “owned” by the object itself. For example, if the issuer of the I/O request allocated the buffer or if the driver called **WdfMemoryCreatePreallocated** to assign an existing buffer to the object, the **WDFMEMORY** object does not “own” the buffer. In this case, the buffer pointer becomes invalid when the associated I/O request has been completed, even if the **WDFMEMORY** object still exists.

Each **WDFMEMORY** object contains the length of the buffer that it represents. KMDF methods that copy data to and from the buffer validate the length of every transfer to prevent buffer over- and underruns, which can result in corrupt data or security breaches.

Depending on the type of I/O that the device and driver support, the underlying buffer may be any of the following:

+   - For buffered I/O, a system-allocated buffer from the nonpaged pool.
+   - For direct I/O, a system-allocated MDL that points to the physical pages for DMA.
+   - For neither buffered nor direct I/O, an unmapped and unverified user mode buffer address.

The **WDFMEMORY** object supports methods that return each type of buffer from the object and methods to read and write the buffers. For device I/O control requests (IOCTLs), KMDF provides methods to probe and lock user mode buffers. The driver must be running in the context of the process that sent the I/O request to probe and lock a user mode buffer,