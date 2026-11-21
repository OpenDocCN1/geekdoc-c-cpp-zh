the interfaces that it implements. If set to class-hierarchy, the service will be advertised under all of the classes in the service implementation's class hierarchy. If set to all-classes, both interfaces and the classes in the service class's hierarchy will be used.

Valid values: all-classes, class-hierarchy, disabled, and interfaces.

Default value: disabled.

# context-class-loader

Specifies how the context class loader will be managed when methods are invoked on the published service. By default, the context class loader is unmanaged. If set to service-provider, then the context class loader will be given visibility into the classpath of the bundle that publishes the service.

Valid values: service-provider, unmanaged.

Default value: unmanaged.

# depends-on

Identifies a <bean> that must be created before publishing the service to the service registry.

# factory-pid

The persistent ID under which the configuration for the <bean>s are stored in the Configuration Admin Service.

# update-method

The method on the bean to invoke when the values in the Configuration Admin Service are updated. Used with the bean managed updated strategy.

# update-strategy

The strategy to use for updating the <bean>'s properties when the backing configuration changes. By default no updates are applied after the bean is initially wired. The bean managed strategy means that the method identified by update-method will be invoked. Container managed means that the container will autowire the <bean> properties.

Valid values: bean-managed, container-managed, none.

Default value: none.