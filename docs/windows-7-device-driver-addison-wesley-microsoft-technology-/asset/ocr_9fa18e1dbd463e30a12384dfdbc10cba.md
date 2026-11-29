The UNREFERENCED_PARAMETER is defined in the standard WDK header file ntdef.h, which is included by ntdll.h. It disables compiler warnings about unreferenced parameters. It can be used in any Kernel Mode Driver.

# 9.3 KMDF Driver Structure and Concepts

KMDF drivers are object-oriented, event-driven drivers that link dynamically with the Kernel Mode Driver Framework at run time. This discussion provides a brief overview of KMDF concepts.

The KMDF object model defines object types to represent common driver constructs. Each object exports methods (functions) and properties (data) that drivers can access and is associated with object-specific events, which drivers can support by providing event callbacks. The objects themselves are opaque to the driver. KMDF and the driver instantiate the objects that are required to service the device. The driver provides callbacks for the events for which the KMDF defaults do not suit its device and calls methods on the object to get and set properties and perform any additional actions. Thus, a KMDF driver consists of a DriverEntry function, callback routines for events that affect the driver or its devices, and whatever utility functions the driver requires.

All KMDF drivers create a WDFDRIVER object to represent the driver and a WDFDEVICE object to represent each device that the driver supports. Most drivers also create one or more WDFQUEUE objects to represent the driver’s I/O queues. KMDF places I/O requests into the queues until the driver is ready to handle them.

Drivers can create additional objects as their device hardware and driver features require. KMDF objects are organized hierarchically, with the WDFDRIVER object as the root. The object hierarchy defines the object’s lifetime—each object is deleted when its parent is deleted.

All KMDF objects are created in the same way, by using KMDF-defined initialization functions and an object creation method. Any KMDF object has one or more driver-defined object context areas, in which the driver can store data that is specific to that particular instance of the object.

The following discussions provide more information on object creation and context areas and on I/O queues and requests, which are fundamental to KMDF drivers.