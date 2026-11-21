
more cost-effective to swap out those components when they need to be replaced or upgraded than to swap out the entire car.

If components can be replaced and upgraded in something as rigid as an automobile, then why not something so soft as software?

I know what you're thinking. You're thinking that you already design your applications to be modular. You place your classes and interfaces into packages organized by function. You design your application into functional layers. You keep coupling low by abstracting that functionality behind interfaces. Perhaps you use a dependency injection framework such as Spring to make it possible to swap out one implementation class for another. And you may have even broken your application into two or more individually built projects.

Those are all great things. But if your application is so modular, then why do you still deploy it as one big monolithic WAR file?

I submit that your applications aren't as modular as you probably think they are.

## What Does It Mean to Be Modular?

Put simply, a module is a self-contained component of a much larger system. Beyond that trite definition, however, the two key attributes of a well-designed module are high cohesion and low coupling.

To do one thing and do it well is the essence of cohesion. A module that is highly cohesive is focused on a distinct task and does not contain anything that does not contribute to that focus. As a consequence, cohesive modules tend to be fine-grained, robust, reusable, and more easily understood.

Where cohesion is an internal metric of a module's focus, coupling is an external metric of how a module interacts with other modules. Loosely coupled modules depend on other modules only through stable abstractions, unaware of the implementations that lie beneath. As a result, changes to one module's implementation rarely have any impact on the modules that interact with it.

Applications can benefit from modularity in several ways:

- Changeability: If each module in an application is known only through its published interface (and not by its internal implementation), then it's easy to swap out one module with another, as long as they publish the same interface(s). As my friend Mike Nash says, modularity "enables us to change our minds faster."
- Comprehensibility: Cohesive modules with well-defined boundaries are much easier to study and understand individually, and ultimately this leads to a greater understanding of the whole application.
- Parallel development: Modules can be developed virtually independently of each other, making it possible for development teams to split up tasks along module boundaries.
- Improved testability: Although both unit testing and integration testing are good practices, another level of testing can be achieved by testing each module as a cohesive unit.
- Reuse and flexibility: Depending on the scope of a module and how well its functionality is abstracted, it's very possible to take a module designed for one application and reuse it in a completely different application. On a larger scale, it's even conceivable that a selection of modules used in one application could be reassembled in another context to produce a different application.

It probably won't come as much of a surprise that modularity is not a new idea. It's a common tactic in the manufacture of all kinds of systems, software or otherwise. In fact, in their 1970 book (see Designing Systems Programs [GP70]), Richard Gauthier and Steve Ponto summarize the benefits of modularity:

A well-defined segmentation of the project effort ensures system modularity. Each task forms a separate, distinct program module. At implementation time each module and its inputs and outputs are well-defined; there is no confusion in the intended interface with other system modules. At checkout time the integrity of the module is tested independently; there are few scheduling problems in synchronizing the completion of several tasks before checkout can begin. Finally, the system is maintained in modular fashion; system errors and deficiencies can be traced to specific system modules, thus limiting the scope of detailed error searching.

Most programming languages offer some degree of support for modularity. There are even some legacy programming languages such as Modula-2 and MIL that were created with modularity as a core concern.

![](img/1e753e1355d8d3dca5fccacb660e00a3_13_0.png)

Figure 1.1: The boundaries provided by JAR files are artificial and fade away at runtime.

But what about Java? Does Java offer any help in developing modular applications?

## Modularity in Java

Java archive (JAR) files are often thought of as the unit of modularity in Java. Unfortunately, however, JAR files give only a thin illusion of modularity.

A typical JAR file is really only a deployment-time convenience, providing a vessel for a given set of classes, interfaces, and other resources. As illustrated in Figure 1.1, once a JAR is placed into the classpath, the JAR boundaries dissolve—along with any notion of modularity. All of the JAR's contents sit in the application's class space alongside the contents of every other JAR file in the classpath. Consequently, every public class in the JAR file is accessible by every other class in the class space.

What's more, aside from embedding a version number in the filename, JAR files offer no practical notion of versioning. It can be difficult to know for certain which version of a given JAR file you're dealing with.

### Keep an Eye Out for OSGi 4.2

As I write this, version 4.1 is the latest release of the OSGi specification. But version 4.2 is in the works and should be final very soon. There's some good stuff in there, such as distributed OSGi, a common command shell, and a new declarative service model based on Spring Dynamic Modules.

So, although JAR files may give the appearance of supporting modularity, their weak boundaries fail to restrict access to their internal implementation. This leaves them vulnerable to misuse and tight coupling between JAR files.

What's needed is a way to fortify the boundaries of a JAR file such that outsiders can see and use only the published API of the library. It just so happens that is where OSGi steps in.

## 1.3 Introducing OSGi

OSGi is a component framework specification that brings modularity to the Java platform. OSGi enables the creation of highly cohesive, loosely coupled modules that can be composed into larger applications. What's more, each module can be individually developed, tested, deployed, updated, and managed with minimal or no impact to the other modules.

Let's take a look at the ingredients that make up the OSGi 4.1 specification and see how they support modular application development in Java.

### The Key Elements of OSGi

From Figure 1.2, on the next page, you can see that OSGi builds upon the Java platform with a module definition, module life cycle, service registry, services, and security layers.

At its lowest level, the OSGi specification defines a deployment model for Java-based modules. The unit of deployment in OSGi is known as a bundle. Rather than create a completely new deployment mechanism, OSGi leverages the existing JAR file format for bundles. OSGi bundles are much like common JAR files, except that their META-INF/MANIFEST.MF

![](img/1e753e1355d8d3dca5fccacb660e00a3_15_0.png)

Figure 1.2: The OSGi framework provides a life cycle for modules, a service registry, and a compendium of services for building modular applications.

file contains OSGi-specific metadata, including a definitive name, version, dependencies, and other deployment details.

Once a bundle is installed into an OSGi framework, the OSGi life cycle governs the status of the bundle. A bundle can be installed, started, stopped, and uninstalled from the framework, following the life cycle prescribed by the OSGi specification.

OSGi also provides a service registry, with which bundles may publish and/or consume services. As illustrated by the triad in Figure 1.3, on the following page, OSGi's service registry enables a form of service-oriented architecture (SOA). However, unlike many interpretations of SOA, which rely on web services for communication, OSGi services are published and consumed within the same Java virtual machine. Thus, OSGi is sometimes described as “SOA in a JVM.”

Taking advantage of the service registry, the OSGi specification also defines several core services that may be provided in the framework. These include a logging service, an HTTP service, and a configuration service, among others.

Finally, the OSGi specification defines an optional security layer that spans the other layers. This layer ensures that bundles are deployed
