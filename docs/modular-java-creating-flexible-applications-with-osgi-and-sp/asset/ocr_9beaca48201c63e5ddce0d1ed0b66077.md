But with the ServiceTracker gone, it's much simpler:

```
if(jarFile.isIndexable()) {
  IndexService.addJarFile(jarFile);
}
```

Awesome! We've managed to turn MavenSpider into a POJO, eliminating all hints of the OSGi API. To wrap up the conversion of the spider bundle to use Spring-DM, we need to wire MavenSpider as a Spring bean, injecting it with a reference to the index service. First, we'll configure a reference to the index service:

```
<?xml version="1.0" encoding="UTF-8"?>
<beans:beans xmlns="http://www.springframework.org/schema/osgi"
  xmlns:beans="http://www.springframework.org/schema/beans"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://www.springframework.org/schema/osgi
  http://www.springframework.org/schema/osgi/spring-osgi.xsd
  http://www.springframework.org/schema/beans
  http://www.springframework.org/schema/beans/spring-beans-2.5.xsd">

  <reference id="indexService"
    interface="dmj.Index.IndexService" />

</beans:beans>
```

The <reference> element isn't much different from the <service> element, only in reverse. The interface= attribute tells Spring to look up a service from the OSGi service registry with the dmj.Index.IndexService interface. The id= attribute is effectively the flipside of the <service> element's ref= element—but, instead of referencing another Spring bean, the id= attribute gives the index service proxy a name with which we can inject it into the MavenSpider.

Speaking of injecting the index service into the MavenSpider, let's wire up the spider bean:

```
<beans xmlns="http://www.springframework.org/schema/beans"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://www.springframework.org/schema/beans
  http://www.springframework.org/schema/beans/spring-beans-2.5.xsd">

  <bean class="dmj.spider.internal.MavenSpider"
    init-method="run" destroy-method="stop">
    <constructor-arg ref="indexService" />
  </bean>
```