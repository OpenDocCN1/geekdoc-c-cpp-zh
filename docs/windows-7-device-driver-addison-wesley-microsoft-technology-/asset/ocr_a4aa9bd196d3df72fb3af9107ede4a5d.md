Skeleton driver's OnDeviceAdd callback invokes the Configure method after CreateInstance has successfully returned.

In the Skeleton driver, Configure is a stub. In a driver that handles I/O requests, this method would create and configure I/O queues and queue callback objects.

# 4.7.4.4 QueryInterface Method

The QueryInterface method returns a pointer to any of the device callback object's interfaces. It takes the interfaceId as an input parameter and returns a pointer to the interface.

The Skeleton driver does not implement any of the event callback interfaces for the device object because it does not support actual hardware. Therefore, it simply returns the pointer to the IUnknown interface of the base class CUnknown, as follows:

```
return CUnknown::QueryInterface(InterfaceId, object);
```

In a driver that supports actual hardware, this method should validate the input interfaceId and return a pointer to the requested interface.

# 4.8 Using the Skeleton Driver as a Basis for Development

The Skeleton driver is designed for use as a basis for UMDF driver development. By customizing the existing code and adding some of your own code, you can create a driver for your specific device. The following tasks are required:

+   - Customize the exports.
+   - Customize the Sources file.
+   - Customize the INF file.
+   - Customize the Comsup.cpp file.
+   - Add device-specific code to the Driver.cpp file.
+   - Add device-specific code to the Device.cpp file.

For most drivers, you can use the following files from the Skeleton unchanged:

+   - Resource.h
+   - Makefile