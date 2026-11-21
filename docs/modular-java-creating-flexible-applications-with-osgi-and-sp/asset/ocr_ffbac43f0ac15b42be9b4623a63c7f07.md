classpath. If service-provider, the context class loader has visibility into the bundle classpath of the bundle that exports the service. If unmanaged, then there is no context class loader management.

Valid values: client, service-provider, unmanaged.

Default value: client.

# depends-on

Specifies a bean that this list of services depends on. The named bean must be created before the service list is created.

# filter

Defines an OSGi filter expression that is used to select a list of matching services in the service registry.

# greedy-proxying

Indicates whether proxies will be created for all the classes exported by the service (true) and visible to the bundle or only just the classes specified (false). Default value: false.

# interface

The service interface that the services obtained are required to support.

# <osgi:listener>

Defines a listener that will be notified when a service is bound or unbound.

Included in: <osgi:list>, <osgi:reference>, <osgi:set>.

# Attributes:

# bind-method

The name of the method to call on the referenced <bean> when a service is bound.

# ref

A reference to a <bean> that is the service listener.

# unbind-method

The name of the method to call on the referenced <bean> when a service is unbound.

# <osgi:natural>

Specifies natural ordering for a list or set of services.