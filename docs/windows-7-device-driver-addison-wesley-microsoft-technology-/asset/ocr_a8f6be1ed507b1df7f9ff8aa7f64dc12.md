C++ template libraries, UMDF drivers using, 112
callbacks
code for registering, 245-248
code for setting self-managed I/O, 315-316
creating and deleting objects, 33-55, 147, 239-240
device callback object, 100-106
driver callback object, 96-100
EvtInterruptDpc callback, 281-282
EvtInterruptIsr callback, 279-281
interfaces for UMDF driver, 47-49
I/O request suspension, 65
Plug and Play support and, 227
power management notification, 71
for power-up and power-down, 250-251
registering for Plug and Play and power management, 243-245
retrieving buffers from I/O requests, 62
self-managed I/O, 67-68, 161
surprise removal sequence, 75
UMDF driver installation and, 122-125
wake signal support, 251-252
cancellation
guidelines for I/O requests, 66-67
integrated I/O queuing and, 22-26
of I/O request, 64-65
CAS (certificate authorities), obtaining signed certificate file from, 194
catalog files (.cat)
in KMDF driver package, 190
obtaining for driver package, 193-194
certificate authorities (CAs), obtaining signed catalog file from, 194
checked builds, types of builds, 185
class factories, implementing UMDF drivers with, 122
class IDs (CLSIDs), used by COM, 112
class member variables, defining abstract data classes type representations as, 9
classes
definition of, 8
implementing objects as, 10
Skeleton driver, 89-90
troubleshooting WMI, 265
WMI class name, 257-260

cleanup requests
deleting objects, 147, 239-240
device callback, 105
driver callback, 48
in filter driver, 55
I/O requests in KMDF, 149-150
UMDF drivers handling, 53-55
client-server model, COM based on, 82
close requests
devices, 105
files, 48, 235-237
in filter driver, 55
COM (Component Object Model)
CLSIDs (class IDs), used by COM, 112
CMyDriver skeleton driver, 91
CMyDriver::CreateInstance method, 96-98
co-install DLL, WDF, 191
co-installer section, INF file, 76
COM (component object model)
UMDF driver development and, 81-82
UMDF interfaces based on, 45
UMDF objects based on, 19-20, 45
User Mode Driver host process, 44-45
COM (component model), creating UMDF drivers
basic infrastructure implementation, 120-126
COM fundamentals and, 112-114
getting started, 111-112
HRESULT, 114-116
overview of, 111
using COM objects, 116-120
COM (component object model), UMDF support for device callback object, 100-106
callback object, 96-100
IClassFactory methods, 96
IUnknown methods, 95
overview of, 95
COM clients, 116
Complete or CompleteWithInformation method, IWDFIoRequest, 65-66
component defined, 7
KMDF, 131-132
software components, 11-12