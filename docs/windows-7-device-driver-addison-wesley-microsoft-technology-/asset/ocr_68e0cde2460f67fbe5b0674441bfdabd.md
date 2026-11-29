object model, KMDF
creating objects, 146-147, 220-221
deleting objects, 146-147, 239-240
driver structure and concepts and, 219
hierarchical structure of, 141-144
methods, properties, and events, 139-141
object attributes, 144-145
object context, 145-146, 221-222
object types, 18-19
overview of, 139
setting object attributes, 144-145, 237,
240-241
types of objects, 142-144
Object-Oriented Analysis and Design with
UML (Unified Modeling Language), 10
Object-Oriented Programming (OOP)
evolution into object model, 10
software techniques, 7
objects
COM, 112-113
creating driver objects, 225-227
defining software, 8-9
driver callback, 47-49
nature of, 7-8
Skeleton driver, 90-91
software components, 11-12
UMDF driver, 45-47
understanding, 10-11
OnCancel method, IRequestCallbackCancel,
62, 65
OnCompletion method,
IRequestCallbackCompletion, 62
OnCreateFile method, IQueueCallbackCreate,
UMDF create request in function
drivers, 55
OnDefaultIo method, IDriverEntry,
85, 98
OnDeviceAdd method, IDriverEntry,
adding device-specific code to Driver.cpp, 109
creating driver callback object, 98-100
creating driver enumeration and startup, 72
device enumeration and startup, 85-87
UMDF driver functionality, 72
OnPersonalization method, UMDF drivers, 50
OnInitialize method, IDriverEntry, 85-87, 98
OnIoStop method, IQueueCallbackIoStop,
59, 65

OnReleaseHardware method,
IPnpCallbackHardware, 75
OnSurpriseRemoval method, IPnpCallback, 47,
74-75
OOP (Object Oriented Programming)
evolution into object model, 10
software techniques, 7
Operation, in KMDF object model, 139
P
PAGED_CODE macro, 218
parallel dispatch type
creating parallel queues, 294
handling requests from parallel queues,
298-299
I/O queues and, 58
KMDF supported, 154, 291-292
parameter validation, KMDF security, 180-181
parent/child relationships, in KMDF object
model, 141-144
passive execution level, KMDF synchronization,
177
PCIDRV driver. See also programming KMDF
hardware drivers, 273
PDOs (physical device objects)
in KMDF, 137-138
overview of, 135
power-down and removal, 169-170
power managed queues and, 152-153
power-up/power-down, 251
startup sequence for, 166-167
performance goals, impacting device driver
authors, 2-3
persistence, implementing in software object, 12
PFD (PREFast for Drivers). See PREfast
debugging tool
physical device objects. See PDOs (physical
device objects)
Plug and Play characteristics of objects and concepts, 7
Plug and Play and power management
flow of I/O control requests, 56-57
integrated I/O queuing and cancellation,
22-26, 55
I/O queues and, 59-60
overview of, 20-22
programming. See Programming Plug and Play
and power management