
| KMDF Feature | Sample |
| :--- | :--- |
| Buffered I/O | Ndisprot |
| Child device enumeration | OsrUsbFx2, Toaster bus |
| Collection | PCIDRV, Toaster bus |
| Direct I/O | Ramdisk |
| DMA | AMCC5933, PCIDRV, PLX9x5x |
| DPC | PCIDRV, PLX9x5x |
| Event tracing | AMCC5933, NonPnP, OsrUsbFx2, PCIDRV |
| Functional device object (FDO) interface | All samples |
| File object | NonPnP |
| Filter driver | Firefly, Kbfiltr |
| I/O request cancellation | Echo |
| I/O requests and I/O queues (serial/parallel/manual) | All samples |
| I/O target objects | 1394, Firefly, NdisEdge, OsrUsbFx2 |
| Idle detection | PCIDRV, serial |
| In-process callback to handle events in caller's thread context | NonPnP |
| Interrupt handling | PLX9x5x, Serial |
| Memory pool | All samples |
| METHOD_NEITHER I/O | NonPnP |
| Non-Plug and Play, NT 4.0 style device objects (also called control device objects) | Ndisprot |
| Physical Device object (PDO) interface | Kbfiltr, OsrUsbFx2/EnumSwitches, Toaster bus |
| Plug and Play device interface | AMCC5933, PCIDRV, PLX9x5x, Toaster function |
| Plug and Play hardware resources | PCIDRV, PLX9x5x, AMCC5933 |
| Plug and Play query interfaces | Toaster bus |
| Power policy owner | PCIDRV |

## Table 9.3 KMDF Feature Support in Samples (continued)

| KMDF Feature | Sample |
| :--- | :--- |
| Preprocessing callbacks for IRP_MJ_FLUSH_BUFFERS, IRP_MJ_QUERY_INFORMATION, and IRP_MJ_SET_INFORMATION | Serial |
| Raw PDO | Kbfiltr, OsrUsbFx2 |
| Registry | Fakemodem, PCIDRV, Ramdisk, Serial, Toaster bus |
| Self-managed I/O | Echo, PCIDRV |
| Symbolic links to device names | Fakemodem, Ramdisk |
| Synchronization scope | Echo |
| Timer objects | Echo |
| USB device support | OsrUsbFx2 |
| Wake signal support | OsrUsbFx2, PCIDRV, Serial |
| Windows management instrumentation (WMI) | Firefly, PCIDRV, Serial, Toaster function |
| Work items | AMCC5933, PCIDRV |

## 9.1 Differences between KMDF and WDM Samples

The KMDF samples are based on the similarly named Windows Driver Model (WDM) samples that are provided in the Windows Driver Kit (WDK). With a few exceptions, the corresponding drivers support similar features. If you are experienced with WDM, you might find useful a comparison of the KMDF and WDM samples.

The primary difference between the samples is that the KMDF samples are much shorter and less complex. The reason is that KMDF implements most of the details of WDM, so that you can avoid writing many lines of code that perform common tasks and implement common features required in all drivers. Instead, you define callbacks for the conditions and events that your driver must handle.

For example, KMDF driver, like WDM drivers, support Plug and Play and power management for their devices. WDM drivers typically include thousands of lines of code to ensure that they handle every possible state and minor I/O request packet (IRP) code; drivers often require code to handle IRPs that they don't even support. A KMDF driver, however, includes code to handle only those features and requests that its device supports. All other Plug and Play and power requests are handled by WDF in a default manner. These defaults make possible the incremental development of KMDF drivers. You can implement a skeletal set of features, test the implementation, and then incrementally add code to support additional features or perform more complicated tasks.

In a practical sense, the most significant difference between KMDF and WDM drivers is the number and complexity of the required functions. For an example of this difference, compare the simplest form of the WDM Toaster sample (src/general/toaster/fnc/Incomplete1 in the WDK installation directory) with the simplest KMDF Toaster sample (src/kmdf/toaster/fnc/simple in the WDK installation directory).

Both drivers support basic Plug and Play, power, and WMI requests. The KMDF sample also includes stub functions to handle read, write, and IOCTL requests. However, the KMDF sample contains many fewer lines of code than the WDM sample. Table 9.4 compares the functions in these two drivers.

## Table 9.4 Comparison of a KMDF Simple Toaster and WDM incomplete Toaster Samples

| WDM Function | Equivalent KMDF Function | Comments |
| :--- | :--- | :--- |
| DriverEntry | DriverEntry | Function has same prototype. KMDF driver creates WDF driver object. |
| ToasterAddDevice | ToasterEvtDeviceAdd | KMDF driver creates a default queue for I/O requests. |
| ToasterUnload | None | KMDF driver uses defaults. |
| ToasterDispatchPnP | None | KMDF driver uses defaults. |
| ToasterSendIrp-Synchronously | None | WDM driver passes IRPs down the stack to be completed synchronously. KMDF driver uses defaults. |

## Table 9.4 Comparison of a KMDF Simple Toaster and WDM incomplete Toaster Samples (continued)

| WDM Function | Equivalent KMDF Function | Comments |
|---|---|---|
| ToasterDispatchPnP-Complete | None | KMDF driver uses defaults. |
| ToasterDispatch-Power | None | KMDF driver uses defaults. |
| Toaster System Control | None | WDM function passes WMI IRPs to the next lower driver. KMDF driver uses defaults. |
| None | ToasterEvtIoRead | WDM function handles and completes read request. KMDF function is a stub. |
| None | ToasterEvtIoWrite | WDM function handles and completes write requests. KMDF function is a stub. |
| None | ToasterEvtIoDeviceControl | WDM function handles and completes device I/O control request. KMDF function is a stub. |

## 9.2 Macros Used in KMDF Samples

Many of the KMDF samples use two macros that might be unfamiliar:

- PAGED_CODE
- UNREFERENCED_PARAMETER

The PAGED_CODE macro causes the driver to assert if the function is called at IRQL DISPATCH_LEVEL or higher. The macro is defined in ntddk.h and takes no arguments. It works only in a checked build.

The UNREFERENCED_PARAMETER is defined in the standard WDK header file ntdef.h, which is included by ntdll.h. It disables compiler warnings about unreferenced parameters. It can be used in any Kernel Mode Driver.

## 9.3 KMDF Driver Structure and Concepts

KMDF drivers are object-oriented, event-driven drivers that link dynamically with the Kernel Mode Driver Framework at run time. This discussion provides a brief overview of KMDF concepts.

The KMDF object model defines object types to represent common driver constructs. Each object exports methods (functions) and properties (data) that drivers can access and is associated with object-specific events, which drivers can support by providing event callbacks. The objects themselves are opaque to the driver. KMDF and the driver instantiate the objects that are required to service the device. The driver provides callbacks for the events for which the KMDF defaults do not suit its device and calls methods on the object to get and set properties and perform any additional actions. Thus, a KMDF driver consists of a DriverEntry function, callback routines for events that affect the driver or its devices, and whatever utility functions the driver requires.

All KMDF drivers create a WDFDRIVER object to represent the driver and a WDFDEVICE object to represent each device that the driver supports. Most drivers also create one or more WDFQUEUE objects to represent the driver’s I/O queues. KMDF places I/O requests into the queues until the driver is ready to handle them.

Drivers can create additional objects as their device hardware and driver features require. KMDF objects are organized hierarchically, with the WDFDRIVER object as the root. The object hierarchy defines the object’s lifetime—each object is deleted when its parent is deleted.

All KMDF objects are created in the same way, by using KMDF-defined initialization functions and an object creation method. Any KMDF object has one or more driver-defined object context areas, in which the driver can store data that is specific to that particular instance of the object.

The following discussions provide more information on object creation and context areas and on I/O queues and requests, which are fundamental to KMDF drivers.
