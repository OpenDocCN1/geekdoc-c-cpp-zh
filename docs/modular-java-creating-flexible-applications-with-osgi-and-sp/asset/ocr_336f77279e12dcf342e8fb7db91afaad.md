# It Works with util:property-override Tool!

Spring's <util:property-placeholder> isn't the only way to externalize configuration in Spring. There's also a <util:property-override> element that overrides a bean's property values where the key of a property is made up of a bean ID and a property name.

For instance, when using <util:property-override>, if a property has a key of spider.repositoryUrl, then the value of the property will be injected into the repositoryUrl property of the bean whose ID is spider.

If <util:property-override> looks useful to you, then you may be interested to know that it also has a properties-ref attribute. That means you can use <util:property-override> with the OSGi Configuration Admin Service by writing the java.util.Properties produced by <osgix:cm-properties> into the properties-ref attribute.

And there's the value that Spring's <util:property-placeholder> will plug into the ${index.location} variable when configuring Compass.

Remember that we've added Pax ConfMan only to the distribution build and not to the provisioning pom.xml. That means if we run the application using pax-provision in the development environment, there won't be a Configuration Admin Service. And that means the index location won't be populated.

In other words, it won't be populated unless we provide a default value. That's why I've nested a <beans:prop> element within the <osgix:cm-properties> element. The <beans:prop-element> defines a default value for the index.location property in the event that the Configuration Admin Service isn't available or doesn't have a value defined for that property.

# Autowiring Bean Properties from the Configuration Admin Service

An even more direct way to configure Spring beans in OSGi is to use Spring-DM's <osgix:managed-service> element. When nested within a Spring <bean> declaration, this handy element will autowire the bean's properties with values taken from the Configuration Admin Service.