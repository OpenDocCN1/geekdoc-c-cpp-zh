Included in: <osgi:comparator>.

Attributes:

# basis

Selects whether the natural ordering should be applied on the service itself or on the service reference.

Valid values: service, service-reference.

# <osgi:reference>

Defines a reference to a service in the OSGi service registry.

Included in: <beans>.

May contain: <osgi:interfaces>, <osgi:listener>.

Attributes:

# bean-name

Shortcut for specifying a filter that matches on the bean name that is advertised for the service if the service was published using Spring-DM's <service> element.

# cardinality

Stipulates the cardinality of the service reference. The cardinality can either be 0..1, which indicates an optional reference (that is, the service doesn't have to be available), or 1..1, which indicates a required reference (the service must be available).

Valid values: 0..1, 1..1.

# context-class-loader

Defines how the context class loader is managed when invoking methods on the referenced service. If client, the context class loader has visibility of all the classes in this bundle's classpath. If service-provider, the context class loader has visibility into the bundle classpath of the bundle that exports the service. If unmanaged, then there is no context class loader management.

Valid values: client, service-provider, unmanaged.

Default value: client.

# depends-on

Specifies a bean that this list of services depends on.