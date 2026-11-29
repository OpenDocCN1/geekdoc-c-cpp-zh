or unloaded and when the Plug and Play manager enumerates one of the driver's devices. Every UMDF driver must implement the IDriverEntry interface on the driver class.

# 3.4.1 Impersonation

UMDF drivers run in the LocalService security context. The LocalService context has minimum security privileges on the local computer and presents anonymous credentials on the network.

When necessary, a UMDF driver can impersonate the client process to handle I/O requests, but not Plug and Play, power, or other system requests. At driver installation, the INF file specifies the maximum impersonation level that the driver can use.

When an application calls the CreateFile function, it can specify the impersonation level for the driver. The impersonation level determines the operations that the driver can perform in the context of the application process. If the level that the application specifies is different from the minimum that the INF provides, the reflector uses the lower of the two levels.

A driver requests impersonation by calling the IWDFIoRequest::Impersonate method with the required impersonation level and a pointer to the driver's IImpersonationCallback interface. The IImpersonationCallback interface includes one method, OnImpersonation, which should implement the code that must be run during impersonation. To prevent security leaks, OnImpersonation should perform only the tasks that require impersonation and should not call any other framework methods. Properly handling impersonation is key to writing a secure driver.

# 3.4.2 Device Property Store

The device property store is an area in the registry where a UMDF driver can maintain information about the properties of its device. A UMDF driver can create a device property store (or retrieve an existing property store) during initialization by calling the IWDFDeviceInitialize::RetrieveDevicePropertyStore method. This method returns a pointer to the IWDFNamedPropertyStore interface, through which the driver can set and get the values of device properties.