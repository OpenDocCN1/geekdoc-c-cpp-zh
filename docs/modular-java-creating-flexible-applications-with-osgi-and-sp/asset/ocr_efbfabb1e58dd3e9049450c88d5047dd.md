# Configuring the Application

The OSGi specification comes paired with a compendium of standard services that could be available in an OSGi framework. We've already mentioned a few of the services described in the compendium: the Logging Service and the HTTP Service. In this chapter, we're going to focus on the Configuration Admin Service to see how it can be used to configure various aspects of our application.

The Configuration Admin Service is a service that is responsible for providing configuration information to bundles and other services that need externalized configuration. I won't bore you with the low-level details of how the Configuration Admin Service works, because we won't be coding to the low-level OSGi APIs to access the service. If, however, you are interested in the inner workings of the Configuration Admin Service, then I refer you to section 104 of the OSGi Service Compendium.1

Adding the Configuration Admin Service to our application is a simple matter of adding a <dependency> to the distribution project's pom.xml:

```
Download wmps/data/pom.xml
<dependency>
    <groupId>org.eclipse.osgi</groupId>
    <artifactId>org.eclipse.equinox.cm</artifactId>
    <version>1.0.0.v20080509-1800</version>
</dependency>
```

1. http://www.osgi.org/Download/Release4V41