
![](img/1e753e1355d8d3dca5fccacb660e00a3_32_0.png)

Figure 2.1: The HelloWorld activator says "Hello World!" when the bundle starts and "Goodbye World!" when the bundle is stopped.

We're almost ready to see the bundle in action. But first, we must create the bundle JAR file. To do that, compile HelloWorld.java, and then create a JAR file having the structure illustrated in Figure 2.2, on the next page. Since I'm using Maven, you can create the JAR file with Maven's package goal:

```
hello1% mvn package
[INFO] Scanning for projects...
[INFO]
[INFO] Building Hello World - OSGi Activator
[INFO]    task-segment: [package]
[INFO] -------------------------------------------
[INFO]
...
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO] -------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Tue Mar 03 00:19:56 CST 2009
[INFO] Final Memory: 7M/13M
[INFO] -------------------------------------------
hello1%
```

The example code that accompanies this book can be built into a bundle JAR file using Maven 2.

4. http://progprog.com/files/cwosg/source_code

## Joe Asks... Do I Have to Use Maven?

There's nothing about OSGi that requires Maven. However, I think that there's a lot of synergy between Maven's compile-time dependency management and OSGi's runtime dependency management. Thus, it seems quite natural to use Maven to build OSGi bundle projects.

If you're not a Maven expert, rest easy. There's not much about Maven you'll need to know to work through the examples in this book. We'll be using only the following handful of Maven goals:

- test: Compiles all Java code and runs unit tests.
- package: Compiles and tests Java code and then packages project classes and resources in a JAR or WAR file.
- install: Same as package, but also installs the JAR/WAR in the local Maven repository.

If you want to learn more about Maven, then I suggest Sonatype's Maven: The Definitive Guide (Com08).*

* http://www.sonatype.com/products/maven/documentation/book-defguide

```
/
|-- com
|   |-- pragprog
|   |   |-- hello
|   |   |   |-- HelloWorld.class
|   |-- META-INF
|   |   |-- MANIFEST.MF
```

Figure 2.2: The structure of the Hello World activator bundle

## Installing the Bundle

With the JAR bundle created, we're now ready to start an OSGi container and try using it. Throughout this book, I'll be using Equinox. I chose Equinox primarily as a matter of personal preference. But also, we'll be working with OSGi fragments later, and Felix doesn't yet support fragments.5 Even so, you're welcome to use Felix or any other OSGi container you want.

5. See FELIX-29 in the Felix issue-tracking system for the status on fragments in Felix.

First, let's fire up Equinox. As you'll recall from earlier, you can start Equinox in console mode like this:

```
equinox% java -jar org.eclipse.osgi_3.4.0.v20080605-1900.jar -console
```

```
osgi>
```

Next, from the Equinox prompt, we'll install the Hello World bundle:

```
osgi> install file:target/hello-activator-1.0.0.jar
Bundle id is 1
```

```
osgi> ss
```

Framework is launched.

| id | State | Bundle |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | INSTALLED | com.pragprog.HelloWorld_1.0.0 |

```
osgi>
```

After issuing the ss command, we see that our bundle is sitting there in INSTALLED state, waiting to be started. So, let's not keep it waiting. To start it, issue the start command:

```
osgi> start 1
Hello World!
```

```
osgi>
```

The start command takes a bundle ID as its argument. Notice that once we started the bundle, the familiar "Hello World!" greeting was printed. What's more is that our humble little bundle is now in ACTIVE state, as proven by issuing the ss command again:

```
osgi> ss
```

Framework is launched.

| id | State | Bundle |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | ACTIVE | com.pragprog.HelloWorld_1.0.0 |

That was pretty cool. But it shows only half of what our bundle can do. Now let's stop the bundle and see what happens:

```
osgi> stop 1
Goodbye World!
```

As expected, stopping the bundle yielded a “Goodbye World!” message on the screen. And if we issue an ss command again, we’ll see that its status is no longer in ACTIVE state:

```
osgi> ss
```

Framework is launched.

| id | State | Bundle |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | RESOLVED | com.pragprog.HelloWorld_1.0.0 |

Were you a little surprised to see the bundle in RESOLVED state? Maybe you were expecting it to go back to INSTALLED state. For now, don’t worry too much about bundle states—it’s enough to just know that the bundle is no longer active. We’ll examine the bundle life cycle in more detail later in Section 4.3, Following the Bundle Life Cycle, on page 78.

I couldn’t be more excited! We’ve just built our first OSGi bundle, deployed it to an OSGi container, and seen it do its stuff. If you’d like, you can kick it around some more. Feel free to start it and stop it again as many times as you like. But don’t get too carried away... there’s more fun in store for the Hello World example.

## 2.3 A Hello World Service Bundle

A bundle can do a lot of things. It can simply act as a library, providing classes and interfaces for other bundles to use. Or, as we’ve already seen with the previous example, a bundle can contain an activator that performs some action when the bundle is started and stopped. Another thing that a bundle can do is publish services to be consumed by other bundles. To illustrate, let's rip our Hello World example into two parts: a bundle that publishes a service that provides greetings and another bundle that contains a consumer of the service and prints those greetings.

## Publishing a Hello Service

The first step in creating a service is deciding what its interface will look like. In OSGi, a service's interface defines not only how other components can interact with the service but also how the other components find the service. For our Hello World service, we'll need two methods: one to return some hello message and one to return a goodbye message. The following interface should do the trick:

```
package com.pragprog.hello.service;

public interface HelloService {
    String getHelloMessage();
    String getGoodbyeMessage();
}
```

Now we write the service implementation class. To keep things interesting, the following service implementation has an international flair:

```
package com.pragprog.hello.service.impl;

import com.pragprog.hello.service.HelloService;

public class HelloImpl implements HelloService {
    public String getHelloMessage() {
        return "Bonjour!";
    }

    public String getGoodbyeMessage() {
        return "Arrivederci!";
    }
}
```

Take notice of the service implementation's package and how it differs from the interface's package. Although both could reside in the same package, it's a good practice to keep them separate. As we'll soon see, keeping them separate will make it possible to publish the service under an exported interface for other bundles to use, while keeping the implementation of the service hidden from its consumers.

In OSGi, services are published to a service registry within the container and are identified by the interface(s) that they implement. So, we'll need some way to register HelloImpl with the service registry. For that, let's create HelloPublisher:

```
Download hello-service/src/main/java/com/pragprog/hello/service/impl/HelloPublisher.java

package com.pragprog.hello.service.impl;

import org.osgi.framework.BundleActivator;
import org.osgi.framework.BundleContext;
import org.osgi.framework.ServiceRegistration;

import com.pragprog.hello.service.HelloService;

public class HelloPublisher implements BundleActivator {
	private ServiceRegistration registration;

	public void start(BundleContext context) throws Exception {
		registration = context.registerService(HelloService.class.getName(),
						new HelloImpl(), null);
	}

	public void stop(BundleContext context) throws Exception {
		registration.unregister();
	}
}
```

HelloPublisher is a bundle activator, much like the HelloWorld activator we created earlier. This activator, however, uses the BundleContext that it is given to register an instance of HelloImpl as a service. It does this by calling the BundleContext's registerService() method, passing the service interface (as the String returned from a call to the interface's class.getName() method), an instance of HelloImpl, and a set of service properties to associate with the service (which, for our purposes, can be null).

The last thing we need to create is the bundle's META-INF/MANIFEST.MF file:

```
Download hello-service/src/main/resources/META-INF/MANIFEST.MF

Bundle-ManifestVersion: 2
Bundle-SymbolicName: com.pragprog.HelloWorldService
Bundle-Name: HelloWorldService
Bundle-Version: 1.0.0
Bundle-Activator: com.pragprog.hello.service.impl.HelloPublisher
Import-Package: org.osgi.framework
Export-Package: com.pragprog.hello.service
```
