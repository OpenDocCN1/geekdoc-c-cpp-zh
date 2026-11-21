
## Configuring the Web Extender for Jetty

By default, the web extender assumes that you're using Tomcat to serve web applications. But if Jetty is more your cup of tea, then you'll need to tell the web extender to deploy web bundles to Jetty instead. The trick to configuring the web extender for Jetty is to install a special kind of bundle known as a fragment. We'll talk more about fragments in the next chapter, but for now just know that fragments are a mechanism for extending OSGi bundles with additional content.

In this case, the fragment needs two things:

- Its manifest must include a Fragment-Host: that is set to org.springframework.bundle.osgi.web.extender. This tells the OSGi framework that the fragment is to be hosted by the web extender bundle.

- There must be a Spring context definition file in META-INF/spring/extender that defines a warDeployer bean of type org.springframework.osgi.web.deployer.jetty.JettyWarDeployer. This overrides the default TomcatWarDeployer used by the web extender.

I could show you how to build a fragment that fits this bill. But why bother building one yourself if you can just install a ready-made fragment from the Spring-DM repository? Importing the Jetty web extender fragment should do the trick:

```
dwnjs% pax-import-bundle -g org.springframework.osgi \
? > -a jetty.web.extender.fragment.osgi -v 1.0.1
[INFO] Scanning for projects...
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dwnjs (OSGi project)
task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] [pax:import-bundle]
[INFO] [pax:import-bundle] Importing Jetty Spring-DM Web Fragment (OSGi version) to
[INFO] com.dudewheresmyjar.dwnjs.build:provision:pom:1.0.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:48:30 CDT 2009
[INFO] Final Memory: 8M/16M
[INFO] ------------------------------------------------------------------------
dwnjs%
```

There's just one more bundle you'll need to set up the web extender to deploy to Jetty. Internally, the Jetty WAR deployer uses CGLIB to create a proxy to the Jetty server. The details of that interaction aren't important, but it is important that we make CGLIB available to the Jetty WAR deployer. To do that, we'll add a CGLIB bundle to the mix:

```
dmwj% pax-import-bundle -g org.springframework.osgi -a cglib-nodep.osgi \
? > -v 2.1.3-SNAPSHOT
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dmwj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
(aggregator-style)
[INFO]
[INFO] [pax:import-bundle]
[INFO] Importing cglib no dependencies (OSGi version) to
com.dudewheresmyjar.dmwj.build:provision:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:49:53 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] ---------------------------------------------------
dmwj%
```

Now that we've set up all the infrastructure our application needs for web bundles, it's time to create the web bundle itself.

## 7.3 Developing a Web Bundle

As I've already mentioned, web bundles are a strange breed. In many ways, they resemble a traditional WAR file, but they also contain an OSGi-ready manifest to enable them to be deployed in an OSGi framework. But although adding a manifest to a WAR file may make it an OSGi bundle, that alone doesn't fully exploit the benefits of OSGi.

A typical WAR file contains not only the web portion of an application but also the complete functionality of the application. Even if the application is developed in a modular fashion, those modules end up as JAR files in the WEB-INF/lib directory of the WAR, as illustrated in Figure 7.1, on the next page.

An OSGi web bundle, on the other hand, doesn't need to carry anything more than the web portion of the application. The remaining functionality of the application is contained in separate bundles, as shown in Figure 7.2, on the following page. The web bundle consumes services from the other bundles.

![](img/1e753e1355d8d3dca5fccacb660e00a3_142_0.png)

Figure 7.1: In a conventional Java web application, all of the application's modules end up packaged within a single WAR file.

![](img/1e753e1355d8d3dca5fccacb660e00a3_142_1.png)

Figure 7.2: An OSGi web bundle resembles a WAR file but collaborates with other bundles instead of carrying its own dependencies.

We're going to develop the web front end for our application using Spring's web MVC framework. It's a fairly lightweight framework, and it naturally integrates with Spring. Even so, much of what we'll do to create a web bundle is applicable to almost any Java web framework.

Let's start by setting up a new bundle project.

### Setting Up a Web Bundle Project

The first step toward creating a web bundle is the same first step as with any other bundle. We must create the bundle project. So, from within the top-level directory of the Dude project, we'll once again use pax-create-bundle to set up a skeleton bundle project.

```
dwnjs% pax-create-bundle -p dwmj.web -n web -g com.dudewheresmyjar \
? > -v 1.0.0-SNAPSHOT -- -Dspring
[INFO] Scanning for projects...
...
[INFO] ------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:55:50 CDT 2009
[INFO] Final Memory: 10M/18M
[INFO] ------------------------------------------------------
dwmjs%
```

You'll notice that this time I did one thing a little different from before.
In addition to the standard set of group ID, artifact ID, and version
information, I also specified that the project is a Spring-DM project by
including -Dspring on the command line. The first two dashes indicate
that what follows is a Maven option. The -Dspring option tells the Pax
Construct Maven plugin to include Spring context configuration files in
the META-INF/spring directory.

Just like before, pax-create-bundle places some sample classes in the
project. We won't need those classes, so we'll erase them to get them
out of our way:

```
dwmjs% cd web
web% rm src/main/java/dwmj/web/ExampleBean.java
web% rm src/main/java/dwmj/web/internal/ExampleBeanImpl.java
web%
```

But, what we will need are the bundles that our web bundle will depend
on. We already know that the web portion of the application will use the
index service to search for JAR files. So, let's import the index bundle:

```
web% pax-import-bundle -g com.dudewheresmyjar -a index -v 1.0.0-SNAPSHOT
[INFO] Scanning for projects...
...
[INFO] ------------------------------------------------------
[INFO] Building com.dudewheresmyjar.web [dwmj.web]
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
[INFO] (aggregator-style)
[INFO] ------------------------------------------------------
[INFO] [pax:import-bundle]
[INFO] Adding com.dudewheresmyjar.index [dwmj.index] as dependency to
[INFO] com.dudewheresmyjar.web:bundle:1.0.0-SNAPSHOT
[INFO] ------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 20 20:57:29 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] ------------------------------------------------------
web%
```

And the web bundle will also be dealing with JarFile instances, so we'll need to import the domain bundle:

```
web% pax-import-bundle -g com.dudewheresmyjar -a domain -v 1.0.0-SNAPSHOT
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.web [dwmj.web]
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
(aggregator-style)
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] [pax:import-bundle]
[INFO] Adding com.dudewheresmyjar.domain [dwmj.domain] as dependency to
com.dudewheresmyjar:web:bundle:1.0.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:58:00 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] ------------------------------------------------------------------------
web%
```

Since we're going to be using the Spring MVC web framework, we also need to add it to the mix:

```
web% pax-import-bundle -g org.springframework -a spring-webmvc -v 2.5.6
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.web [dwmj.web]
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
(aggregator-style)
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] [pax:import-bundle]
[INFO] Adding Spring Framework: Web MVC as dependency to
com.dudewheresmyjar:web:bundle:1.0.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 21:23:45 CDT 2009
[INFO] Final Memory: 8M/19M
[INFO] ------------------------------------------------------------------------
web%
```

Finally, as we learned with the spider bundle, the JarFile class brings with it a transitive dependency on Compass annotations. That means that we're going to need the Compass bundle.
