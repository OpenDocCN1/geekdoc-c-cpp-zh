
## Component Configurator

When realizing Domain Objects (208), a BROKER (237) middleware, or a REFLECTION (197) or MICROKERNEL (194) architecture ... we need to support flexible component configuration at runtime.

Prematurely committing an application to a particular set of component implementations can be inflexible and near-sighted. Some decisions cannot be made until late in the lifecycle, even after deployment, and it is undesirable to force applications either to carry the overhead of components they do not use, or be unable to take advantage of better or newer components.

Components have their own lifecycle: they evolve and mature. For example, new versions provide better algorithms or fix bugs. Applications using these components should therefore benefit from such improvements. Similarly, components whose implementations depend on specific software or hardware environments must be replaced when these environments change. Applications with high availability requirements, however, cannot tolerate downtime, so updates must have minimal effect on a running system.

### Therefore:

Decouple component interfaces from their implementations and provide a mechanism to (re)configure components in an application dynamically without having to shut down and restart it.

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_525_0.png)

Organize components into suitable units of deployment so that they are loadable dynamically, and provide a framework that supports component (re)configuration under the explicit control of running applications. Manage configured components centrally via a component repository, and offer an API or use some form of scripting to (re)configure designated sets of components at runtime.

A Component Configurator enhances flexibility by allowing replacement and redeployment of component implementations throughout an application's lifecycle, even when it is executing. Similarly, applications only pay for the time and space overhead of components they actually use, in contrast to unnecessary components linked into an application statically.

To support effective component (re)configuration, all components should define a common administrative LIFECYCLE CALLBACK (499) interface that includes operations to initialize a component and start its execution, shut down a component and clean up its resources, suspend and resume a component's execution, and access information about a component's current execution status. The component configuration framework uses this interface to (re)configure each component. This administrative interface may also provide a protocol, such as OBSERVER (405), to notify clients when a component terminates, as well as to transfer state to a new version. State and relationships to other components can be passed to a new version via a MEMENTO (414) that is cached by the component repository during the replacement. Organize components into dynamically linked libraries (DLLs) that can be (un)loaded dynamically, and provide each DLL with FACTORY METHODS (529) to create component objects and DISPOSAL METHODS (531) to destroy these objects when they are no longer needed.

Internally, a component configurator consists of a component repository, which is an OBJECT MANAGER (492) that manages the configured components. The interface of the component configurator is often a FACADE (294) that shields clients from its internal structure and delegates requests to its appropriate participants. It may also contain an INTERPRETER (442) to process configuration directives if these are in a simple scripting language.

## Object Manager

When implementing a Client Request Handler (246), Server Request Handler (249), Reactor (259), Acceptor-Connector (265), Asynchronous Completion Token (268), Microkernel (194), Reflection (197), Thread-Specific Storage (392), Immutable Values (396), Container (488), Component Configurator (490), or Row Data Gateway (542) arrangement ... we must often manage the access to and lifetime of specific types of objects, and their resources and relationships.

Some objects within an application, such as resource or server-side component objects, require careful access control and life-cycle management to maintain and use them efficiently and correctly. Implementing this functionality within the objects themselves, however, burdens them with complex responsibilities and makes them hard to use and evolve.

Similarly, clients are not responsible for the actual management of such objects, since that would couple them to the concrete type of the objects, their access constraints, and the lifecycle policy. This situation would also make discovery of objects harder, such as finding an object via a key. Ultimately, these dependencies increase coupling and complexity within an application. Ideally, therefore, a client should depend only on an object's usage interfaces, not its housekeeping obligations.

### Therefore:

**Separate object usage from object lifecycle and access control. Introduce a separate object manager whose responsibility is to manage and maintain a set of objects.**

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_527_0.png)

Clients can use the object manager to access objects with specific capabilities. If a requested object does not yet exist, the object manager can create it on demand. Clients may also request creation of objects explicitly via the object manager. In some situations the client may already have created the objects, and may hand custody of them to a manager. The manager can also control the disposal of its objects, either transparently or in response to client requests.

An Object Manager frees managed objects and their clients from detailed lifecycle-management and retrieval activities. It concentrates and localizes object management for a particular kind of object into a well-defined, easy to find, and encapsulated object type.

Some applications provide only one object manager for each type of managed object. For example, one object manager could handle threads, another could handle connections. Alternatively, an application can provide multiple object managers for different purposes and different contexts. An example might be one object manager per group of objects that are managed according to a specific set of policies. If an object manager is shared between multiple threads, it should offer a Thread-Safe Interface (384). On the other hand, if objects are only ever used within the thread that initiated their creation, an object manager per thread would offer a simpler and more efficient design.

Clients use the object manager retrieval services to request access to objects. LOOKUP (495) services allow a client to search for a specific object, for example based on object names, object properties, or other types of key. An ITERATOR (298), ENUMERATION METHOD (300), or BATCH METHOD (302) supports traversal of multiple objects without revealing the internal structure of an object manager.

An object manager has several options for maintaining managed objects. For widespread and diverse deployments, it may be appropriate to parametrize these options and policies with STRATEGY (455) objects or types. In the typical case, however, a simple method interface for setting options is sufficient.

A RESOURCE POOL (503) can be used to keep a fixed number of objects of equal type and identity constantly available, which is useful for managing critical computing resources that are used continuously, such as processes, threads, and connections. A Resource Cache (505), in contrast, keeps specific objects available only for a certain amount of time. To avoid degrading an application's quality of service, the cache can dispose of unused objects and release their resources for other objects to use. An Evictor (515) supports controlled removal of infrequently used objects from a cache. Evicted objects may still be referenced and accessed by clients, however, in which case they can be reactivated by an Activator (513). Alternatively, clients access the objects via a Virtual Proxy (497), and the proxy is responsible for reactivation.

To prevent premature release of actively referenced objects, an object manager can use various object removal policies. Leasing (517) enables an object manager to specify the time for which references to objects are valid, and offers clients the opportunity to renew their leases. After a lease has expired, the object manager can destroy the objects safely. Counting Handles (522), in contrast, initiate the removal of an object as soon as it is known to be no longer referenced.

Objects maintained by an object manager must be created internally or provided by clients. Registration functionality allows clients to transfer custody of externally created objects to an object manager, whereas Factory Methods (529) support encapsulated and explicit object creation. Objects can also be created for clients transparently, without their explicit intervention. Although client creation of objects offers a certain flexibility, it also weakens design cohesion, reduces the opportunities for resource-management optimization by the manager, and increases the likelihood of custody-related errors.

Objects maintained by an object manager must be destroyed at some point. Deregistration functionality allows clients to assume responsibility for objects from the object manager. Disposal Methods (531) request the deletion of objects explicitly. When shutting down an application, the object manager often disposes of all remaining managed objects before terminating, thereby ensuring proper release of the resources used by the objects.

A set of Lifecycle Callbacks (499) common to all objects allows an object manager uniform control over their lifecycle, including their initial creation, eviction, reactivation, and final disposal.
