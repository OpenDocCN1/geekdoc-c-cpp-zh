![](bbox=[0.18, 0.08, 0.72, 0.4])

Figure 6.1: Spring-DM's <osgix:cm-properties> pulls configuration details from the OSGi Configuration Admin Service and makes it available to Spring's property placeholder facility.

# Moving the Spring Context Files

If you don't want to place your Spring context definition files under META-INF/spring, that's OK. But you'll have to tell Spring-DM where they are by supplying the Spring-Context: header in the manifest (by way of osgi.bnd since we're using Pax Construct).

For example, if you'd rather place them in a directory called spring-config at the root of the bundle JAR, then add the following to the bundle's META-INF/MANIFEST.MF file:

```
Spring-Context: spring-config/*.xml
```

Or, if you prefer, you may explicitly list which XML files to use in defining the Spring context:

```
Spring-Context: spring-config/some-beans.xml \
spring-config/some-more-beans.xml
```