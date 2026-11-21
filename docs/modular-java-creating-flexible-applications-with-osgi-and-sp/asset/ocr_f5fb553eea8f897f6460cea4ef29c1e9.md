# The OSGi Blueprint Service

We've spent a lot of time getting to know Spring Dynamic Modules in this book. Spring-DM's declarative model has been a real benefit to us in eliminating the need to write code to the OSGi API when we need to publish and consume services.

Spring-DM is such a good idea that, in fact, it is being formalized into part of the OSGi specification as the OSGi Blueprint Service. In OSGi 4.2, the OSGi Blueprint Service will include the declarative service model of Spring-DM along with the core pieces of Spring. As for what this means to Spring-DM, Spring-DM will become the reference implementation of the Blueprint Service.

# C.1 Comparing the Blueprint Service with Spring-DM

The design of the Blueprint Service borrows many of the ideas from Spring-DM. Therefore, if you know Spring-DM already, you should be able to adapt to the Blueprint Service model fairly easy. There are, however, a few subtle differences that separate it from Spring.

First, where Spring-DM's extender looks in META-INF/spring for Spring context definition files, the Blueprint Service will look in META-INF/ module-context for module context definition files. Similarly, where Spring-DM allows you to override the default context loading behavior using the Spring-Context: header in the manifest, the Blueprint Service offers an analogous Module-Context: header.

The content of those context definition files will also be different. Whereas Spring-DM context definition files leveraged the Spring configuration model, Blueprint Service context definition files use a different