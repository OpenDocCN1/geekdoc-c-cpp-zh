I/O requests, KMDF (contd.)
request handler, 149-151
request objects, 154
retrieving buffers from, 155-156
I/O requests, UMDF
adaptive time-outs, 66-67
canceled and suspended, 64-66
completing, 66
creating buffers for, 63-64
I/O queues and, 63-64
overview of, 51-56, 60-61
retrieving buffers from, 61
self-managed I/O, 67-69
sending to I/O target, 61-63
I/O requests, WDF
driver framework, 28-30
driver model, 16
integrated queuing and cancellation, 22-26, 232-233
overview of, 24-25
I/O target
creating buffers for I/O requests, 63-64
in KMDF, 156-157
sending I/O requests to, 61-63
IObjectCleanup interface, 48
IOCTL requests, parameter validation and, 180-181
IPnpCallback interface, UMDF
adding device-specific code to Device.cpp, 109
driver callback, 47-48
power management notification, 71
surprise removal sequence, 74-75
IPnpCallbackHardware interface, UMDF
driver callback, 47-48
power management notification, 71
surprise removal sequence, 75
IPnpCallbackSelfManagedIo interface, UMDF
driver callback, 47-48
self-managed I/O callbacks, 67-68
IQueueCallbackCreate interface
create, cleanup, and close in filter drivers, 55
create request in function drivers, 55
driver callback, 47-48
timer creation, 48-49
IQueueCallbackDeviceIoControl interface, 48
IQueueCallbackDeviceIoControl interface, 49

IQueueCallbackIoStop interface, UMDF
defined, 49
I/O request suspension, 65
power-managed queues, 59
IQueueCallbackRead interface, UMDF, 47-49
IQueueCallbackWrite interface, UMDF, 49
IRequestCancelCanceled interface, UMDF
defined, 49
I/O request cancellation, 65
retrieving buffers from I/O requests, 62
IRequestCallbackCompletion interface, UMDF, 62
IRequestCallbackRequestCompletion interface, UMDF, 49
sending to I/O target, 61-63
IRQL (interrupt request level), 23
IRP_MJ_SYSTEM_CONTROL requests, 172-173, 255-256
IRPs (I/O request packets)
accessing from KMDF, 161-162
creating in Windows kernel, 32-33
handling WMI requests, 255-256
I/O request flow to UMDF driver and, 52-53
overview of, 23-24
Windows I/O architecture and, 81
WMI IRPs and system event log, 269
IsEqualIID function, comparing IIDs, 125-126
IUnknown interface, COM
as core COM interface, 112
defined, 82
device callback objects and, 105
implementing UMDF callback objects, 123-125
method names, 95
IWDFDevice interface, UMDF
creating targets, 62
device callback object, 105
self-managed I/O callbacks, 67-68
sending I/O requests to I/O target, 61-62
Skeleton driver, 91
IWDFDeviceInitialize interface, UMDF
configuring automatic forwarding, 54-55
create, cleanup, and dose in filter drivers, 55
device callback object and, 102-105
driver callback object and, 98
Skeleton driver, 91
UMDF driver creating property store, 50-51