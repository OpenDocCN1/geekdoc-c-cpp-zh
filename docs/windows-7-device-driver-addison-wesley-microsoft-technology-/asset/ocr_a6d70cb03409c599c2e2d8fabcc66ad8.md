# Table 4.1 List of UMDF Sample Drivers

| Name | Description |
| :--- | :--- |
| Skeleton | Minimal software-only driver that shows the structure and fundamental components of a simple UMDF driver. |
| Echo | Simple driver that uses a serial I/O queue and handles one I/O request at a time. The Echo sample defers the completion of each I/O request to a worker thread and shows how to mark a request cancelable while it is pending in the driver. This sample was adapted from the KMDF Echo sample and is functionally similar to the WDM sample of the same name. |
| USB\Driver | Hardware driver for the USB-FX2 Learning Kit from OSR. This sample supports a parallel I/O queue. It is similar to the Echo sample, but can handle multiple independent requests at one time. This driver also demonstrates how a User Mode Driver controls a device. It uses the memory in the OSR-USBFX2 device as a buffer and uses the WinUSB API and WinUSB Kernel Mode Driver to control the hardware. The driver demonstrates how to escape from UMDF and send I/O by using an alternate path and how to synchronize I/O on the alternate path with cancellation and file closure. |
| USB\Filter | Filter driver for the WinUSB driver stack. This sample modifies the data in read and write requests as they flow through the device stack and uses I/O targets to communicate with a lower driver. |

# 4.5.1 Minimal UMDF Driver: The Skeleton Driver

The Skeleton driver contains the minimum amount of code that is required in a loadable UMDF driver. It was designed as a starting point from which to build drivers for actual hardware. In addition to demonstrating the minimal required features and best practices, the Skeleton driver splits into appropriate modules the common code that is required in all UMDF drivers.

The Skeleton driver supports a driver entry point, functions to create and initialize the driver and device callback objects, and functions for COM support. It does not support any I/O or Plug and Play operations. Table 4.2 lists the component source files.