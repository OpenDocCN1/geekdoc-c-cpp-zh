
| id | State | Bundle |
|:---|:---|:---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.2.R34x_v20080826-1230 |
| 1 | ACTIVE | org.eclipse.osgi.util_3.1.300.v20080303 |
| 2 | ACTIVE | org.eclipse.osgi.services_3.1.2.v2007060605 |
| 3 | ACTIVE | org.osgi:javax.logging.pax.logging-api_1.3.0 |
| 4 | ACTIVE | org.ops4j.pax.logging.pax-logging-service_1.3.0 |
| 5 | ACTIVE | org.springframework.osgi.extender_1.2.0 |
| 6 | ACTIVE | org.springframework.framework.osgi.core_1.2.0 |
| 7 | ACTIVE | org.springframework.osgi.io_1.2.0 |
| 8 | ACTIVE | com.dudewheresmyjar.osgi.apache.commons.logging_1.5.0 |
| 9 | ACTIVE | com.dudewheresmyjar.osgi.slf4j.api_1.5.0 |
| | | Fragments=10 |
| 10 | RESOLVED | com.springsource.slf4j.log4j_1.5.0 |
| | | Master=9 |
| 11 | ACTIVE | org.springframework.aop_2.5.6 |
| 12 | ACTIVE | org.springframework.beans_2.5.6 |
| 13 | ACTIVE | org.springframework.context_2.5.6 |
| 14 | ACTIVE | org.springframework.core_2.5.6 |
| 15 | ACTIVE | org.springframework.test_2.5.6 |
| 16 | ACTIVE | com.dudewheresmyjar.org.apache.commons.alliance_1.0.0 |
| 17 | ACTIVE | org.springframework.transaction_2.5.6 |
| 18 | ACTIVE | com.dudewheresmyjar.domain_1.0.0.SNAPSHOT |
| 19 | ACTIVE | org.compass-project.compass_2.1.1 |
| 20 | ACTIVE | com.dudewheresmyjar.index_1.0.0.SNAPSHOT |
| 21 | ACTIVE | com.dudewheresmyjar.spider_1.0.0.SNAPSHOT |

So far so good. There were no exceptions thrown, and everything seems to be working. Let's check the spider bundle to make sure that it's using the index service:

```
osgi> bundle 21
initial@reference:file:com.dudewheresmyjar.spider_1.0.0.SNAPSHOT.jar/ [21]
Id=21, Status=ACTIVE      Data Root=/Users/wallsc/Projects/projects/dwjms/runner/
        equinox/org.eclipse.osgi/bundles/21/data
No registered services.
Services in use:
{org.springframework.beans.factory.xml.NamespaceHandlerResolver}={service.id=24}
{org.xml.sax.EntityResolver}={service.id=25}
{dwmj.index.IndexService}={org.springframework.osgi.bean.name=indexService,
        Bundle-SymbolicName=com.dudewheresmyjar.index, Bundle-Version=1.0.0.SNAPSHOT,
        service.id=26}
Exported packages
dwmj.spider.impl; version="1.0.0.SNAPSHOT"[exported]
Imported packages
dwmj.domain; version="1.0.0.SNAPSHOT"<initial@reference:file:
        com.dudewheresmyjar.domain_1.0.0.SNAPSHOT.jar/ [18]>
dwmj.index; version="1.0.0.SNAPSHOT"<initial@reference:file:
        com.dudewheresmyjar.index_1.0.0.SNAPSHOT.jar/ [20]>
javax.swing.text; version="0.0.0"<System Bundle [0]>
javax.swing.text.html; version="0.0.0"<System Bundle [0]>
javax.xml.parsers; version="0.0.0"<System Bundle [0]>
javax.xml.xpath; version="0.0.0"<System Bundle [0]>
org.w3c.dom; version="0.0.0"<System Bundle [0]>
No fragment bundles
Named class space
com.dudewheresmyjar.spider; bundle-version="1.0.0.SNAPSHOT"[provided]
No required bundles
osgi>
```

## Spring-DM to Become Part of the OSGi Specification

As I write this, a draft of the OSGi 4.2 Specification is available. Within this specification is RFC 124: A Component Model for OSGi. It’s commonly being referred to as the Blueprint Service.

What’s curious about the Blueprint Service is that it looks suspiciously like Spring-DM. A few names and terms have been changed, but for the most part, Blueprint Service is Spring-DM. This should come as no surprise to anyone who looks closely as the specification—it is written by employees of SpringSource, the company behind the Spring Framework and Spring-DM.

See Appendix C, on page 216, for more information on how the Blueprint Service compares to Spring-DM.

And there it is. The third entry under the Services in use: header tells us that the spider bundle is using the index service—thanks to Spring-DM and the <reference> element.

At this point we’ve developed all the bundles of the Dude, Where’s My JAR? application twice: once using the core OSGi API and again using Spring-DM. Before we move on, let’s take a moment to reflect on what Spring-DM has done for us.

Without Spring-DM, both publication and consumption of a service required writing directly to the OSGi API. In both cases, we had to write an activator class to either register or retrieve a service in the OSGi service registry. On the other hand, with Spring-DM we were able to publish and consume services in a declarative fashion, with no need to interact directly with the OSGi API.

Now we’re ready to put a face on this application. Coming up in the next chapter, we’re going to develop the web front end of the application.

## Creating Web Bundles

Up until now, all of the modules that we've created have been the basic garden-variety OSGi bundle. They are all JAR files with some extra metadata in their MANIFEST.MF to guide the OSGi framework in deploying and starting them. And in some cases they publish and/or consume services.

Now as we begin to put a face on our application, we're going to be creating a different flavor of OSGi bundle. In this chapter, we're going to build a web bundle—a bundle that looks like a WAR file (or is it a WAR file that looks like a bundle?).

But before we build our web bundle, the first order of business is setting up an environment for it to run in. Let's start by adding web server capabilities to the OSGi framework.

### 7.1 Assembling a Web Server

If we were building an everyday, run-of-the-mill Java web application, we might deploy our application into a web container, such as those included in virtually every Java application server. But we're building an OSGi web application, so things are going to be a little different. Instead of deploying our application into a web container, we're going to install a web container into our application—or, more accurately, we're going to deploy a web container alongside our application in the OSGi framework.

When installing a web container in OSGi, we have two choices: Tomcat and Jetty. Let's look at how to assemble a small collection of bundles to make an OSGi-ready web application server.

### Installing Tomcat Bundles

Tomcat is easily one of the most popular Java web application servers. So, it’d be no surprise if that’s the server you’d want to use to host web applications. Unfortunately, the JAR files that make up the Tomcat server don’t come ready-made for OSGi. That is, they aren’t OSGi bundles, and therefore we can’t use them as in an OSGi context.

But we’re not going to let that stop us.

The silver lining behind this seemingly dark Tomcat-in-OSGi cloud is that the Spring-DM team has converted the Tomcat JAR files into OSGi bundles and has made them available in the Spring-DM bundle repository. If you haven’t already added the Spring-DM repository to the project for Java 1.4 support (see the sidebar on page 117), then you’ll need to add it now to be able to use the OSGi-ified Tomcat bundles.

Here’s how to add the Spring-DM repository:

```
dwmjs% pax-add-repository -i spring-osgi \
? -- http://s3.amazonaws.com/maven.springframework.org/osgi \
? --Dsnapshots
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:add-repository (aggregator-style)]
[INFO]
[INFO] [pax-add-repository]
[INFO] Adding repository http://s3.amazonaws.com/maven.springframework.org/osgi to com.dudewheresmyjar.dwmj:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:25:41 CDT 2009
[INFO] Final Memory: 8M/16M
[INFO] ---------------------------------------------------
dwmjs%
```

Note that we’ve declared the Spring-DM repository as being a SNAPSHOT repository. That’s because many of the bundles that the Spring-DM team have converted from nonbundle JARs are versioned as SNAPSHOT versions to differentiate them from their nonbundle counterparts.

Now we’re ready to add bundles. The first bundle we’ll need for Tomcat support is the one that contains the servlet engine—the Catalina bundle.

### The Future of the Spring-DM Repository

You should know that the Spring-DM team refers to their own repository as a temporary repository. That's because SpringSource has another Maven repository that's chock-full of OSGi bundles known as the SpringSource Enterprise Bundle Repository* or by its nickname of BRITS (short for Bundle Repository in the Sky).

Because of the temporary nature of the Spring-DM repository, the Spring-DM team recommends that you use BRITS instead of the Spring-DM repository. However, as I write this, there are still a few of the bundles missing in BRITS that we need to make our application work. Specifically, it's missing the Tomcat and Jetty starter bundles.

So, I'm going to go ahead and use the temporary repository in the examples but recommend that you keep an eye on both repositories and be prepared to switch when the missing bundles are available in BRITS.

* http://www.springsource.com/repository/app/

```
dwmjs% pax-import-bundle -g org.springframework.osgi \
?
-a catalina.osgi -v 6.0.16-SNAPSHOT
-------------------------------------------------
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
-------------------------------------------------
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
[INFO] (aggregator-style)
-------------------------------------------------
[INFO]
[INFO] [pax:import-bundle]
-------------------------------------------------
[INFO] Importing Apache Catalina Container (OSGi version) to
com.dudewheresmyjar.dwmj:build:provision:pom:1.0.0-SNAPSHOT
-------------------------------------------------
[INFO]
[INFO] BUILD SUCCESSFUL
-------------------------------------------------
[INFO]
[INFO] Total time: 6 seconds
[INFO] Finished at: Fri Mar 20 20:26:42 CDT 2009
[INFO] Final Memory: 9M/16M
-------------------------------------------------
[INFO]
dwmjs%
```

In support of the Catalina servlet engine, we'll also need to import a bundle containing the Java Servlet API.
