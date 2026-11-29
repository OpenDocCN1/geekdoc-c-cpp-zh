The following is a brief overview on COM:

+   COM is based on a client-server model.

+   COM maintains reference counts for all of its objects.

+   COM objects expose interfaces, which support callable methods.

+   COM interfaces are C++ abstract base classes. An interface contains one or more methods that form the contract for any caller that wants to use the class.

+   The query-interface (QI) feature of COM enables a client to query a server to determine whether the server supports a particular interface. UMDF drivers can request notification of particular system events by exposing callback interfaces. UMDF uses the QI feature to discover these callback interfaces.

+   IUnknown is the fundamental COM interface, and every COM object supports it. IUnknown supports the QueryInterface, AddRef, and Release methods. The QueryInterface method enables other components to determine which interfaces the object supports. The AddRef and Release methods manage object lifetime.

+   The IClassFactory interface creates instances of class objects. UMDF calls DllGetClassObject to get a pointer to an IClassFactory interface in the driver and then uses the CreateInstance method of the IClassFactory interface to create an instance of the driver object.

+   When COM returns an interface pointer to a driver, it takes out a reference on the corresponding object. The driver should release this reference by calling the object's Release method when it has finished using the object. Failing to release references causes object leaks, which consume memory unnecessarily.

# 4.3 UMDF Architecture

A UMDF driver is a dynamic-link library (DLL) that runs as an in-process COM server. Figure 4.2 shows the components that are involved when a UMDF driver controls a device.

As Figure 4.2 shows, the User Mode Driver runs under the Host Process, which combines with Kernel Mode Drivers (including the reflector) to form the device stack for the device.