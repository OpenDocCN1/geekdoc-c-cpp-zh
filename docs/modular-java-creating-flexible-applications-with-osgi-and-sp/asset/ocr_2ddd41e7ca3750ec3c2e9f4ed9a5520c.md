interfaces and the classes in the service class's hierarchy will be used.

Valid values: all-classes, class-hierarchy, disabled, and interfaces.

Default value: disabled.

# context-class-loader

Specifies how the context class loader will be managed when methods are invoked on the published service. By default, the context class loader is unmanaged. If set to service-provider, then the context class loader will be given visibility into the classpath of the bundle that publishes the service.

Valid values: service-provider, unmanaged.

Default value: unmanaged.

# depends-on

Identifies a <bean> that must be created before publishing the service to the service registry.

# interface

The interface that the service should be advertised under when published to the service registry.

# ranking

Specifies the service ranking to use when advertising the service.

Default value: 0.

# ref

A reference to a Spring <bean> that implements the service.

# <osgi:service-properties>

Defines properties for a published service.

Included in: <osgi:service>.

May contain: <entry> (from the Spring beans namespace).

# <osgi:set>

Defines a set of services that match given criteria. The set membership is managed dynamically, because services may come and go.

Included in: <beans>.