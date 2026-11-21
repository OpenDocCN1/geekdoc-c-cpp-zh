
```
{com.pragprog.hello.service.HelloService}={service.id=21}
No exported packages
Imported packages
org.osgi.framework; version="1.4.0"<System Bundle [0]>
org.osgi.util.tracker; version="1.3.3"<System Bundle [0]>
com.pragprog.hello.service; version="0.0.0"
<file:../hello-service/target/hello-service-1.0.0.jar [2]>
No fragment bundles
Named class space
com.pragprog.HelloWorld; bundle-version="1.0.1"[provided]
No required bundles
osgi>
```

If you look under the *Services in use:* heading, you'll find that this bundle is using the service published by the service bundle. And, it imports the com.pragprog.hello.service package that is exported by the service bundle.

We've seen the hello message. Now let's complete the story by stopping the bundle and seeing the goodbye message:

```
osgi> stop 1
Arrivederci!
osgi> ss
```

Framework is launched.

| id | State | Bundle |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | RESOLVED | com.pragprog.HelloWorld_1.0.1 |
| 2 | ACTIVE | com.pragprog.HelloWorldService_1.0.0 |

With that, we conclude our first adventure in OSGi. Although we've kept things simple, we've covered a lot of ground. We've become acquainted with two different OSGi containers (Equinox and Felix). We've also deployed a simple *Hello World* bundle in an OSGi container and seen it in action. And, we've expanded the *Hello World* example to be split across two bundles, one consuming a service published by the other. All of this serves as the basis for more OSGi adventure to come.

## Dude, Where's My JAR?

As much fun as it has been to build Hello World bundles, those simplistic examples do not serve well in demonstrating the full extent of OSGi's power. If we are to get a real sense of what it is like to build real-world applications that are based on OSGi, then we'll need to work on a more realistic example.

We could build the umpteenth pet store application or perhaps another MySpace knockoff and, in the end, have nothing to show for our efforts other than the remnants of another academic exercise. Wouldn't it be great if in the course of learning OSGi we could develop something that we might actually use?

To that end, the primary example throughout the rest of this book will be a search engine with Java developers as the target user base. We'll call it Dude, Where's My JAR? In this short chapter, we'll map out the basic design for the application and start thinking about how we can use OSGi to realize that plan.

### 3.1 Searching for JAR Files

How many times have you spent several moments crafting the next great piece of software only to be confronted with the enigmatic ClassNotFoundException upon submitting your work to the compiler.

You're a skilled Java programmer. You know what to do, right? The solution required here is simply a matter of adding some JAR file to your classpath. But which one? There are so many Java classes scattered across so many Java libraries, how can you know for sure which JAR file you should add? And even if you think you know which JAR file is needed, where do you go to get it?

That's where Dude, Where's My JAR? comes to the rescue. It is a search engine for Java libraries. Given a class, interface, enum, or annotation name, it will search Maven repositories for all matching JAR files. It will then help you include the JAR in a Maven 2 build by providing you with the proper `<dependency>` and repository information to add to your project's pom.xml file.

What's more, if you're an OSGi developer, Dude, Where's My JAR? will index information contained within a JAR's META-INF/MANIFEST.MF file so that you can find just the right OSGi bundle to fit your needs.

### 3.2 Designing the Application Components

To get started, let's think about the features that the application needs. At a very basic level, we're going to need the following:

- Something that crawls around one or more Maven repositories, finding JAR files to add to the index
- A means of indexing meta-information about a JAR file so that it can be found later
- Some domain object(s) that represent the JAR file by holding the meta-information
- A way to query for JAR files that match certain criteria
- A web front end so that the Java-developing masses can use the application to find their libraries

Let's flesh each of these items out more, starting with the repository crawler.

#### The Maven Repository Spider

If your favorite bookstore had nothing but empty shelves every time you visited it, it probably wouldn't be your favorite bookstore for very long. Likewise, a search engine that doesn't have any information to present in its results isn't a very good search engine. Therefore, we need a way to stock the application's index. For that, we'll need to develop a spider that crawls around one or more Maven repositories looking for JAR files.

As the spider finds a JAR file, it will collect meta-information about the JAR file (such as its Maven group, artifact, and version, and the names of the classes it contains). It will send the meta-information to the index service (more on that in a moment) to be added to the index and then continue looking for more JAR files.

#### A JAR-File Domain

JAR files can get rather large, so it's not desirable (nor necessary) for _Dude, Where's My JAR?_ to keep the JAR files once it has indexed them. Instead, we only need to collect a set of basic information about each JAR to be searched upon later.

Some of the information that may be interesting about a JAR is the following:

- The URL of the Maven repository where the JAR was found.
- The Maven group ID, artifact ID, and version of the JAR.
- A list of the JAR's contents (e.g., a list of the .class files contained within the JAR).
- It might be nice to know whether the JAR is a proper OSGi bundle (that is, does its META-INF/MANIFEST.MF have a Bundle-SymbolicName header?).

This information can be collected into a simple domain object.

#### The Index Service

Once the spider has collected meta-information about a JAR file, it'll need to hand it off to some service to be indexed. Later, when a user searches for a JAR file, we'll also need a way to search that index and produce a result set.

For both indexing and searching, we'll create an index service. It'll offer two functions:

- Given JAR file meta-information, it will add the information to an index.
- Given a search string, it will produce a collection of JAR file meta-information that matches the search criteria.

Under the covers, the index service uses Compass (an object-mapping abstraction over Lucene) to populate and search the index.

#### The Web Application

Finally, we need a way for users to tell Dude, Where's My JAR? what we're looking for and for the application to respond with a set of matching JAR files.

To build the application front end, we'll use Spring MVC, a simple and capable web framework that is based on the Spring Framework. The controllers in the web application will interact with the index service to search for JARs that match a user's criteria.

### 3.3 Bundling the Application Components for OSGi

If this were a typical application, we'd probably give each of the components its own package within the overall application structure and call that modularity. If we're in a particularly enlightened frame of mind, we might even package each component into its own JAR file that is ultimately encased in the web application's WAR file.

But this isn't a typical application. In order to benefit from ease of deployment, versioning, parallel development, testability, and the other virtues of modularity, we're going to build this application as a collection of OSGi bundles.¹

More specifically, we're going to define the following bundles, as illustrated in Figure 3.1, on the following page:

- A domain bundle: This rather simple bundle will contain the domain class that defines a JAR file. This bundle will simply export the single domain package for all the other bundles to use. It will not consume or publish any services. We'll start working on this bundle in Chapter 4, Working with Bundles, on page 59.
- A spider bundle: This bundle will contain the repository-crawling spider component. It will not export any packages, and it will not publish any services. The spider works almost autonomously, importing only the domain package from the domain bundle and making calls to the index service to add JAR file data to the index. We'll take a first pass at bundling up the spider component in Chapter 5, OSGi Services, on page 80 and then revisit it again in Chapter 6, Spring and OSGi, on page 110 when we look at Spring-DM and how to use dependency injection with OSGi services.

1. Besides... this is an OSGi book, right? Why would we do it any other way?
