
XML namespace altogether to take on a more neutral (that is, Spring-agnostic) feel. For example, the spider bundle's component context might look like this using the Blueprint Service schema:

```
<?xml version="1.0" encoding="UTF-8"?>
<components xmlns="http://www.osgi.org/xmlns/blueprint/v1.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.osgi.org/xmlns/blueprint/v1.0.0
    http://www.osgi.org/xmlns/blueprint/v1.0.0/blueprint.xsd">

<component class="com.dudewheresmyjar.spider.internal.MavenSpider"
    init-method="run" destroy-method="stop">
    <constructor-arg ref="indexService" />
    <property name="repositoryUrl" value="http://repo2.maven.org/maven2/" />
    <property name="jarFilePopulators">
        <list>
            <component class=
                "com.dudewheresmyjar.spider.internal.PomBasedJarFilePopulator" />
            <component class=
                "com.dudewheresmyjar.spider.internal.JarContentBasedJarFilePopulator" />
        </list>
    </property>
</component>
</components>
```

And the context definition that references the index service might look like this:

```
<?xml version="1.0" encoding="UTF-8"?>
<components xmlns="http://www.osgi.org/xmlns/blueprint/v1.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.osgi.org/xmlns/blueprint/v1.0.0
    http://www.osgi.org/xmlns/blueprint/v1.0.0/blueprint.xsd">

    <reference id="indexService"
        interface="com.dudewheresmyjar.index.IndexService" />

</components>
```

To help keep track of the differences between Spring-DM and the Blueprint Service and to also guide you in a smooth transition to using the Blueprint Service, the remainder of this appendix catalogs the elements in the Blueprint Service schemas.

## C.2 OSGi Blueprint Services (RFC-124) Elements

The Blueprint Service's core configuration namespace offers elements for declaratively publishing and consuming services (much like Spring-DM's core namespace). In addition, it includes some elements that recreate the core elements of the Spring Framework's beans namespace. The key difference is in the naming of these elements. For example, the `<beans>` element becomes `<components>`, and the `<bean>` becomes `<component>` (among others).

To use the Blueprint Service's core namespace, declare it in the root element of the configuration XML as follows:

```
<components xmlns="http://www.osgi.org/xmlns/blueprint/v1.0.0"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="http://www.osgi.org/xmlns/blueprint/v1.0.0 http://www.osgi.org/xmlns/blueprint/v1.0.0/blueprint.xsd">
...
</components>
```

Note that since the Blueprint Service replaces much of Spring and Spring-DM, you won't be using any of the Spring-specific namespaces. Instead, the `<components>` element becomes the root element.

### <component>

Defines a component in the component context. Analogous to Spring's `<bean>` element.

Included in: `<components>`.

May contain: `<constructor-arg>`, `<description>`, `<property>`.

Attributes:

**class**

The fully qualified class name of the component.

**depends-on**

The ID of another component that must be created before this component is created.

**destroy-method**

The method to invoke when this component is removed from the context.

**factory-method**

A factory method to create the bean in lieu of a constructor. The factory method is either a method on the component referenced by the factory-component attribute or, if factory-component is not specified, a static method on this component's class.

**factory-component**

Used with factory-method to identify another component that provides the factory-method.

**id**

The ID of the component.

**init-method**

An initialization method to be invoked by the container after component creation.

**lazy-init**

Specifies whether the component will be created eagerly with creation of the context or lazily when it is first needed.

Valid values: true, false.

Default value: the value of <components> default-lazy-init.

**scope**

Defines the scope of the component. Singleton-scoped components have only one instance created. In contrast, a prototype-scoped component will have multiple instances created, once for each time the component is requested. For components that will be published as services, bundle scoping will ensure that one instance of the component will be created for each client that consumes the service.

Valid values: bundle, prototype, singleton.

Default value: singleton.

### <components>

The root element of a component context definition. Analogous to Spring's <beans> element.

May contain: <description>, <type-converters>, <component>, <ref-list>, <ref-set>, <reference>, <service>.

Attributes:

**default-availability**

Defines the default availability of <reference>s.

**default-destroy-method**

Specifies the default destroy method of <component>s.

**default-init-method**

Specifies the default initialization method of <component>s.

**default-lazy-init**

The default lazy initialization setting for <component>s.

Valid values: true, false.

Default value: false.

**default-timeout**

Defines the default timeout for obtaining a reference to a service.

### <constructor-arg>

Provides constructor (or factory method) argument values for a <component>. Analogous to Spring's <constructor-arg> element.

Included in: <component>.

May contain: <description>, <component>, , <idref>, <value>, <null>, <list>, <set>, <map>, <props>, <ref-list>, <ref-set>, <reference>, <service>.

Attributes:

**index**

The index of the constructor argument. (Helpful in resolving constructor argument ambiguity.)

**ref**

The ID of a <component> to wire into the constructor argument.

**type**

The type of the constructor argument. (Helpful in resolving constructor argument ambiguity.)

**value**

A simple value to wire into the constructor argument.

### <description>

Describes the component context, a component, a constructor argument, or a property. Analogous to Spring's <description> element.

Included in: <component>, <components>, <constructor-arg>, <property>.

### <entry>

Defines an entry of a `<map>`. Analogous to Spring's `<entry>` element.

Included in: `<map>`.

May contain: `<key>`, `<component>`, ``, `<idref>`, `<value>`, `<null>`, `<list>`, `<set>`, `<map>`, `<props>`, `<ref-list>`, `<ref-set>`, `<reference>`, `<service>`.

Attributes:

**key**

Specifies a key for the entry.

**key-ref**

Refers to a `<component>` (by its ID) as the key for the entry.

**value**

Specifies a value for the entry.

**value-ref**

Refers to a `<component>` (by its ID) as the value for the entry.

### <idref>

An error-proof way to inject a reference to another `<component>` into a property or constructor argument. Analogous to Spring's `<idref>` element.

Attributes:

**component**

References the ID of the `<component>` to wire into a property or constructor argument's value.

### <key>

Defines a key for a `<map>` or `<prop>`. Analogous to Spring's `<key>` element.

May contain: `<component>`, ``, `<idref>`, `<value>`, `<list>`, `<set>`, `<map>`, `<props>`, `<ref-list>`, `<ref-set>`, `<reference>`, `<service>`.

### <list>

Defines a list component. Analogous to Spring's `<list>` element.

May contain: <component>, , <idref>, <value>, <null>, <list>, <set>, <map>, <props>, <ref-list>, <ref-set>, <reference>, <service>.

### <map>

Defines a map component. Analogous to Spring's <map> element.

May contain: entry.

Attributes:

**key-type**

Specifies the type of the entry keys.

### <null>

Defines a null value. Useful for wiring null into a <component>'s property or constructor argument. Analogous to Spring's <null> element.

### <prop>

Defines an entry of a <props> element. Analogous to Spring's <prop> element.

Attributes:

**key**

The key of the property.

**value**

The value of the property.

### <property>

Injects a value or component reference into a component property. Analogous to Spring's <property> element.

May contain: <description>, <component>, , <idref>, <value>, <null>, <list>, <set>, <map>, <props>, <ref-list>, <ref-set>, <reference>, <service>.

Attributes:

**name**

The name of the property.

**ref**

A reference to the ID of a <component> to inject into the property.
