```
[INFO] --- :import-bundle
[INFO] [pax:import-bundle
[INFO] Importing Glassfish Jasper API to
[INFO] com.dudewheresmyjar.dwmj.build:provision:pom:1.0.0-SNAPSHOT
[INFO] --------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:28:58 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] --------------------------------------------------------------
[dwmjs]%
```

If you look closely, you'll see that we're using the JSP API bundle provided by Jetty. Even though it may seem odd to use Jetty's JSP API with Tomcat, rest assured that there's nothing Jetty-specific about it and that it will work fine with Tomcat. The reason we're using Jetty's JSP API is that it is the only one available in version 2.1, which is the version that Jasper 6.0.16 depends on.

Next, to support JSP expression language syntax, we'll need the expression language API:

```
dwmjs% pax-import-bundle -g org.springframework.osgi -a el-api.osgi \
?
-v 2.1-SNAPSHOT
[INFO] Scanning for projects...
[INFO] --------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle
[INFO] (aggregator-style)
[INFO] --------------------------------------------------------------
[INFO] [pax:import-bundle
[INFO] Importing EL API (OSGi version) to
[INFO] com.dudewheresmyjar.dwmj.build:provision:pom:1.0.0-SNAPSHOT
[INFO] --------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:29:33 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] --------------------------------------------------------------
[dwmjs]%
```

All of the core pieces of a Tomcat server are now in place. There's only one more bundle we'll need to add to our project if we want to use Tomcat as our web server. In addition to converting Tomcat JARs into OSGi bundles, the Spring-DM team has also provided a bundle that contains an activator that starts Tomcat. Let's add it to the mix.