and minor I/O request packet (IRP) code; drivers often require code to handle IRPs that they don't even support. A KMDF driver, however, includes code to handle only those features and requests that its device supports. All other Plug and Play and power requests are handled by WDF in a default manner. These defaults make possible the incremental development of KMDF drivers. You can implement a skeletal set of features, test the implementation, and then incrementally add code to support additional features or perform more complicated tasks.

In a practical sense, the most significant difference between KMDF and WDM drivers is the number and complexity of the required functions. For an example of this difference, compare the simplest form of the WDM Toaster sample (src/general/toaster/fnc/Incomplete1 in the WDK installation directory) with the simplest KMDF Toaster sample (src/kmdf/toaster/fnc/simple in the WDK installation directory).

Both drivers support basic Plug and Play, power, and WMI requests. The KMDF sample also includes stub functions to handle read, write, and IOCTL requests. However, the KMDF sample contains many fewer lines of code than the WDM sample. Table 9.4 compares the functions in these two drivers.

# Table 9.4 Comparison of a KMDF Simple Toaster and WDM incomplete Toaster Samples

| WDM Function | Equivalent KMDF Function | Comments |
| :--- | :--- | :--- |
| DriverEntry | DriverEntry | Function has same prototype. KMDF driver creates WDF driver object. |
| ToasterAddDevice | ToasterEvtDeviceAdd | KMDF driver creates a default queue for I/O requests. |
| ToasterUnload | None | KMDF driver uses defaults. |
| ToasterDispatchPnP | None | KMDF driver uses defaults. |
| ToasterSendIrp-Synchronously | None | WDM driver passes IRPs down the stack to be completed synchronously. KMDF driver uses defaults. |