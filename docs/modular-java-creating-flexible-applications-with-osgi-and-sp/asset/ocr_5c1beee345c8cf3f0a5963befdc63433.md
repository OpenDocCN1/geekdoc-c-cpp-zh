# Joe Asks...

# Tomcat or Jetty?

It really doesn't matter whether you choose to use Tomcat or Jetty to serve your web applications in OSGi. Either one should work well; the decision mostly boils down to a matter of personal preference.

I'll be assuming Jetty throughout the rest of the book. But if you'd prefer to use Tomcat, then go right ahead. There should be very few differences (and I'll note them along the way).

```
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
(aggregator-style)
[INFO] --------------------------------------------------------------
[INFO] [pax:import-bundle]
[INFO] Importing Classfish Jasper API to
com.dudewhereismy.jar.dmj.build:provision:pom:1.0.0-SNAPSHOT
[INFO] --------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------------------
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 20 20:36:15 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] --------------------------------------------------------------
down)%
```

Let's start it up to see whether it works. First, use pax-provision to start Equinox, all of our application's bundles, and the Jetty bundles. Point your web browser to http://localhost:8080, and you will see ... an HTTP 404 error.

Don't panic. The fact that we get an HTTP 404 error is a good sign. It proves that the web server is running and responding to browser requests. The only reason we get an error message is because there aren't any web applications deployed to the Jetty server. We'll address that problem before this chapter is done.

# 7.2 The Spring-DM Web Extender

While most of the bundles we'll deploy in the OSGi framework are just JAR files with some OSGi metadata in the META-INF/MANIFEST.MF