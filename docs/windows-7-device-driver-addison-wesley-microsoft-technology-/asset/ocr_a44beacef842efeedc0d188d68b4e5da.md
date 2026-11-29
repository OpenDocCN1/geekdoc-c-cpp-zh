a corresponding callback. As a result, a WDF driver includes code to handle only those events for which it requires device-specific support. All other events can be handled by WDF defaults. Furthermore, Plug and Play and power management support are integrated throughout the framework so that other aspects of the driver operate properly when state transitions occur. For example, a driver can configure its I/O queues so that the framework stops dispatching requests while the device is in a low-power state.

# ## 2.7 Integrated I/O Queuing and Cancellation

WDF integrates Plug and Play and power management support with the queuing of I/O requests and, in turn, integrates queuing with request cancellation.

Both the KMDF and UMDF provide configurable I/O queues. The driver creates the queues and configures them for specific I/O request, power management characteristics, and dispatching requirements. The framework queues and dispatches requests according to the driver's specifications: sequentially (one at a time), in parallel (as soon as they arrive), or manually (at the driver's explicit request). When Plug and Play or power management events affect queuing, WDF can start, stop, or resume queuing as appropriate, depending on how the driver configured the queue.

Because Windows I/O is inherently asynchronous, handling the cancellation of an I/O request is often complex. The driver must cope with several potential race conditions and one or more locks, and the required code is typically scattered among several driver routines.

WDF relieves drivers of much of this burden by managing the locks for the I/O queues and by canceling queued requests without driver intervention. (A driver can, however, register for notification when a request is canceled.) By default, requests that are in a queue can be canceled. Requests that have been removed from a queue and dispatched to a driver cannot be canceled unless the driver specifically marks them so. WDF drivers that use these defaults typically require little if any cancellation code.

# ## 2.7.1 Concurrency

Managing concurrent operations is another challenge in writing a Windows driver. Because Windows is a pre-emptive, multitasking