
## Lookup

When implementing a Broker (237), a BUSINESS DELEGATE (292), a REPLICATED COMPONENT GROUP (326), or an OBJECT MANAGER (492) ... ... we typically need to discover and retrieve references to resources, objects, and services that are held either locally or remotely.

In a distributed system, a server may offer many services to clients. A client does not necessarily know which services are initially on offer when it is started. Similarly, services can be added or removed over time. If clients do not know which services are available, however, they cannot use them.

One way for clients to discover services in a distributed system is to hard-code the addresses of the services into the client software. This approach is clearly inflexible, however. Ideally, a server should be able to publish services—and clients to find these services—efficiently and scalably. However, a broadcast approach can be costly in its use of bandwidth and processing time.

Therefore:

> Provide a lookup service that allows services in a distributed system to register their references when they become available, and deregister their references when they become unavailable.

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_530_0.png)

Clients in the system can use the lookup service to retrieve the references of registered services.

Lookup is a 'clearing house' between clients and servers, allowing clients to access server services without having clients hard-code the location or references to the servers or the services they offer. Equally, servers do not need to know the location of the clients that want to access their services.

There are essentially two styles for organizing a Lookup service:

- Centralized, in which information about services resides in a single location. The lookup service stores this information persistently to ensure proper recovery in case of system failures. This approach is relatively straightforward to implement, but scales poorly and can be a single point of failure.

- Distributed, in which a group of lookup services periodically publish the availability of their registered services. Some form of group communication protocol may be used to multicast this information between the federated lookup services. Typically, a distributed lookup service is realized as a HALF-OBJECT PLUS PROTOCOL (324). Although a distributed lookup service is harder to implement, it scales better and avoids a single point of failure.

The reference of a service can be associated with properties that describe the service and the interfaces it offers. The lookup service maintains this information internally to allow clients to select one or more services based on queries. An ACTIVATOR (513) can (re)start a lookup service when clients need to locate services, to minimize the number of services that actively consume resources in a distributed system.

To communicate with the lookup service, the clients and servers need an access point. If the access point is not known, clients and servers use a protocol to find it, which may involve contacting a preconfigured set of bootstrap servers or broadcasting a message. An available lookup service responds with a message containing information about its access point.

The lookup service is the one resource that clients need to be able to access simply, typically as part of its initial context, and by a well-known name or via a CONTEXT OBJECT (416).

## Virtual Proxy

When implementing a Proxy-based (290) interface, or a Future (382), OBJECT MANAGER (492), CONTAINER (488), or Activator (513) arrangement using potentially expensive objects ...

... we may need to reduce the cost of acquisition for optionally or infrequently accessed resources.

**Creating an object can be expensive in terms of memory or time.** This expense is particularly wasteful if the object is never used, or is not used soon after creation. When it is needed, however, the object must be present.

The cost of loading all objects that correspond to the rows in a large database is costly and unnecessary, especially if only a few of the objects are actually used. Similarly, a large collection of server objects managed by a container could consume excessive memory and space in the table of active objects. If these objects are used infrequently, resources are needlessly overcommitted. Ideally, a resource user should not have to incur overhead for resources they do not use, or do not use for long periods. Managing a resource's lifecycle should also not encumber resource users.

Therefore:

Introduce a proxy for an object that does not currently exist in memory. The proxy may be able to handle simple requests, such as a query the intended target object's identifying key, but when more complete object behavior is needed, the actual target object is created and initialized as needed.

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_532_0.png)

The proxy offers the same interface as the intended target object. Each method is executed, either in terms of state that is stored in advance of creating the actual target object, or in terms of on-demand creation followed by forwarding. In the latter case, the existence of the target is checked, the target is created if it does not already exist, and the method invoked on the proxy is called in turn on the target object.

Virtual Proxy introduces a level of indirection to resource access, using the offset in structure to support an offset in time: the time at which the target object is created and committed is delayed until the first point of use. There is always some cost associated with adding an additional object to introduce a level of indirection, and this cost must be balanced against the benefit and likelihood of optimization under the expected application load.

The common implementation of Virtual Proxy is simply in terms of Lazy Acquisition (507) or a collocated Activator (513). For objects that can be decomposed into separately acquirable parts each of which is associated with a different load cost, however, Partial Acquisition (535) offers an alternative that can spread the acquisition load more evenly in some applications.

The cost of object creation is not eliminated in Virtual Proxy, it is simply deferred. Similarly, the likelihood that the late initialization fails is also deferred. So instead of dealing with just the application errors that might arise from using the resource, a client may also have to deal with more fundamental resource errors, which affects the transparency of the optimization.

The cost of first access is deferred when the option of consuming a resource is exercised. A proxy to an infrequently accessed object will hold onto the resource once initialized, however, even if it is never or rarely used again. This retention can lead to resource hogging and even resource exhaustion. The target object can be disposed of immediately after the first access, as a follow-on action from the forwarding. In some cases, however, this will simply lead to an expensive (re)acquisition and release cycle. Alternatively an Evictor (515) or LEASING (517) can be used to release the resource at a later time so that is readily available for immediate subsequent use.

## Lifecycle Callback

When implementing an EXTENSION INTERFACE (284), OBJECT MANAGER (492), CONTAINER (488), OR COMPONENT CONFIGURATOR (490) that is responsible for managing the lifecycle of framework objects ...

... we need to ensure that framework objects are able to respond to lifecycle-related events initiated by the framework.

The lifecycle of some objects is simple: their clients create them before they are used, they stay alive as long as they are used, and they are disposed of by their clients when no longer used. However, some objects have a much more complex lifecycle, driven by the needs and events of their component environment and constrained by additional resource-managing techniques, such as pooling and passivation.

Rather than ad hoc creation and disposal by their clients, the lifecycle of the latter type of object is often controlled by frameworks according to application-specific policies and architectural needs. An object may also be passivated during its lifetime, for example to save memory and other resources, and reactivated when it is accessed again. In addition, the knowledge of how to perform these operations is specific to the object, not the application. Yet it should be possible for the application to control the lifecycle of these objects explicitly.

Therefore:

Define key lifecycle events as callbacks in an interface that is supported by framework objects. The framework uses the callbacks to control the objects' lifecycle explicitly.

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_534_0.png)
