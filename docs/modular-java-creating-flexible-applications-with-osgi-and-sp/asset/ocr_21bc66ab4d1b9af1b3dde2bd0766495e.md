# How it Works

When a WAR file is installed into the OSGi framework, the framework only knows to treat it like any other bundle. That is, the framework will manage its life cycle and, if directed to do so by the manifest, import and export packages. But the OSGi framework doesn't know much about how to serve web applications. And, even though we may have Tomcat or Jetty installed, the OSGi framework doesn't know how to hand the WAR file off to the servlet container.

That's where Spring-DM's web extender comes in. The web extender is a bundle that has an activator whose job is to watch for bundles to be installed into the OSGi framework and, if it sees a web bundle, to deploy that bundle to either Tomcat or Jetty.

# Installing the Web Extender

Spring-DM's support for web applications comes in the form of two bundles that we'll need to add to our application. The first is the Spring-DM web extender itself:

```
dwmjs% pax-import-bundle -g org.springframework.osgi \
?
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dmwj (OSGi project)
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
[INFO]    (aggregator-style)
[INFO]
[INFO] [pax:import-bundle]
[INFO] Importing Spring OSGi Web Extender to
[INFO] com.dudewheresmyjar.dmwj.build:provision:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 20 20:39:42 CDT 2009
[INFO] Final Memory: 9M/16M
[INFO]
-----------------------------------------------
dwmjs%
```

The web extender bundle only watches for WAR bundles to be installed in the OSGi framework. For the real work—deploying the WAR to a web container and creating a Spring application context—the extender delegates to classes contained in a separate Spring-DM web support bundle.