domain objects. In doing so, we'll learn how to share the contents of the bundle with other bundles and how to import contents from bundles that our bundle depends on. We'll also see how to deal with third-party libraries that aren't distributed as OSGi bundles.

Chapter 5, OSGi Services, on page 80 will turn things up a notch as we develop two new bundles that publish and consume services. We'll see how OSGi provides a simple framework for an intra-VM service-oriented architecture.

Chapters 1 through 5 lay a foundation that will enable you to start developing OSGi-based components and applications. From that foundation, the next few chapters will layer on Spring Dynamic Modules (also known as Spring-DM). Spring-DM is an extension to OSGi that brings a Spring-style programming model to OSGi, including dependency injection and declarative publication of services.

We will begin our exploration of Spring-DM in Chapter 6, Spring and OSGi, on page 110 by looking at how Spring-DM implements another common OSGi pattern known as the bundle extender pattern to create and start a Spring application context for each bundle. We'll also see how to publish and consume OSGi services declaratively in the Spring context configuration.

In Chapter 7, Creating Web Bundles, on page 129, we'll finally put a face on the example application by building a web front end and deploying it as an OSGi bundle. In this chapter, we'll see how to use Spring-DM's web extender to turn ordinary WAR files into lean, mean (and modular) WAR bundles that can be deployed to either Apache Tomcat or Jetty running within the OSGi framework.

In Chapter 8, Extending Bundles, on page 159, we'll look at a special kind of bundle called a fragment and see how we can use fragments to extract the look and feel of our application into its own module.

At this point in the book, our example application will be completely functional. But that's just the beginning. In Chapter 9, OSGi in Production, on page 172, we'll take steps to prepare the application for its transition from development into production.

Finally, in Chapter 10, Configuring the Application, on page 186, we'll wrap up the work to prepare the application for deployment into production by configuring various facets of the distribution.