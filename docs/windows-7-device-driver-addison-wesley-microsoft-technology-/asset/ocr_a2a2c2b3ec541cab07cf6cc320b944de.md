objects such as memory buffers. After the driver that was called completes the request, it must not attempt to access the request object or any of its child objects.

# ## 3.7.1 Retrieving Buffers from I/O Requests

The IWDFMemory interface exposes a memory object, which encapsulates an I/O buffer that is associated with an I/O request. The memory object can be used to copy data from the driver to the buffer and vice versa. The driver can also create its own memory object by calling IWDFDriver::CreatePreallocatedWdfMemory and can then associate that memory device with the buffer that is supplied in an I/O request.

Like other UMDF objects, memory objects have reference counts and persist until all references to them have been removed. The buffer that underlies the memory object, however, might not be “owned” by the object itself. For example, if the issuer of the I/O request allocated the buffer or if the driver called CreatePreallocatedWdfMemory to assign an existing driver-created buffer to the object, the memory object does not “own the buffer.” In this case, the buffer pointer becomes invalid when the associated I/O request has been completed, even if the memory object still exists.

Each memory object contains the length of the buffer that it represents. IWDFMemory methods that copy data to and from the buffer validate the length of every transfer to prevent buffer overruns and underruns, which can result in corrupt data or security breaches.

Each memory object also controls access to the buffer and allows the driver to write only buffers that support I/O from the device to the buffer. A buffer that is used to receive data from the device (as in a read request) is writable. The memory object does not allow write access to a buffer that only supplies data (as in a write request).

# ## 3.7.2 Sending I/O Requests to an I/O Target

If a driver cannot satisfy an I/O request by itself, it typically forwards the request to an I/O target. An I/O target represents a device object to which the driver sends an I/O request. The default I/O target is typically the next lower driver in the device stack. A UMDF driver can access the default I/O target through the IWDFIoTarget interface; it gets a pointer to this interface by calling the IWDFDevice::GetDefaultIoTarget method.