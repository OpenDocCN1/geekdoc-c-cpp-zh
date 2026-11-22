# Lifecycle Callback **

When implementing an EXTENSION INTERFACE (284), OBJECT MANAGER (492), CONTAINER (488), OR COMPONENT CONFIGURATOR (490) that is responsible for managing the lifecycle of framework objects ...

... we need to ensure that framework objects are able to respond to lifecycle-related events initiated by the framework.

The lifecycle of some objects is simple: their clients create them before they are used, they stay alive as long as they are used, and they are disposed of by their clients when no longer used. However, some objects have a much more complex lifecycle, driven by the needs and events of their component environment and constrained by additional resource-managing techniques, such as pooling and passivation.

Rather than ad hoc creation and disposal by their clients, the lifecycle of the latter type of object is often controlled by frameworks according to application-specific policies and architectural needs. An object may also be passivated during its lifetime, for example to save memory and other resources, and reactivated when it is accessed again. In addition, the knowledge of how to perform these operations is specific to the object, not the application. Yet it should be possible for the application to control the lifecycle of these objects explicitly.

Therefore:

Define key lifecycle events as callbacks in an interface that is supported by framework objects. The framework uses the callbacks to control the objects' lifecycle explicitly.

![](bbox=[0.273, 0.702, 0.914, 0.862])