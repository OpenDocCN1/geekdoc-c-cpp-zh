```
<beans:beans xmlns:beans="http://www.springframework.org/schema/beans"
    xmlns="http://www.springframework.org/schema/osgi"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/osgi
    http://www.springframework.org/schema/osgi/spring-osgi.xsd
    http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-2.5.xsd">
...
</beans:beans>
```

# <osgi:bundle>

Defines a bean that represents a bundle. This is useful for times when you need to interact with a bundle programmatically, because you can wire the bundle bean into the bean that will interact with the bundle.

# Attributes:

**action**
Life-cycle action to perform on the bundle. Valid values: start, stop, install, uninstall, update.

**depends-on**
Specifies a bean that this bundle depends on. The bundle bean should not be created until the named bean has been created.

**destroy-action**
Life-cycle action to perform on the bundle when the bean is removed from the Spring container. Valid values: start, stop, install, uninstall, update.

**location**
The location to install, update, and/or identify the bundle.

**start-level**
Specifies the bundle's start level. Defaults to 0.

**symbolic-name**
The bundle's symbolic name. Normally used to identify an already-installed bundle to interact with.

# <osgi:comparator>

Defines a comparator that will be used to sort a list or set of services. The comparator either can be a nested Spring `<bean>` of type java.util.Comparator or can be a `<natural>` element to indicate natural ordering.