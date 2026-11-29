The driver calls methods on these interfaces to perform operations on its objects. For example, UMDF implements the IWDFIoRequest interface, and the driver calls methods in this interface to retrieve the parameters for the I/O request.

For the driver, devices, queues, both the framework and the driver maintain objects. The driver-created objects are callback objects, on which the driver implements the callback interfaces that are required to service its device. A driver has one callback object, one device callback object for each device that it supports, and one queue callback object for each queue that it creates. The callback objects serve as the “context memory” for the driver.

# 3.3 Driver Callback Interfaces

The driver implements callback interfaces to provide device-specific responses to events. Each callback interface is implemented on a specific object type. For example, Plug and Play callback interface (IPnpCallback, IPnpCallbackHardware, and IPnpCallbackSelfManagedIo) are implemented for device objects, and I/O queue callback interface (IQueueCallbackCreate, IQueueCallbackRead, and so forth) are implemented on I/O queue objects.

When a Plug and Play, power management, or I/O request arrives, UMDF calls methods in the driver’s callback interfaces to handle the associated events. For example, when UMDE receives a read request, it calls methods in the driver’s IQueueCallbackRead interface.

A driver implements callback interfaces only for the events that are important to its operation. When the event occurs for an object, the framework invokes the callback for that object. For example, the unexpected removal of a device is a Plug and Play event. If a device can be removed unexpectedly, its driver should implement the IPnpCallback interface (which includes the OnSurpriseRemoval method) to perform device-specific operations upon ejection. When the Plug and Play manager sends a surprise-removal notification for the device, UMDE calls the OnSurpriseRemoval method with a pointer to the IWDFDevice interface for the device that has been removed.

For most events, a driver can either provide a callback interface or allow UMDE to perform a default action in response. For a few events, however, a driver-specific callback is required. For example, adding a