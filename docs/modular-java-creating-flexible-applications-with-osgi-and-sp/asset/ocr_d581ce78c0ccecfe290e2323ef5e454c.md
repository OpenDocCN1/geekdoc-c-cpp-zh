```
[INFO]-------------------------------------------------------------
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 20 20:33:15 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO]-------------------------------------------------------------
dwmjs%
```

The Jetty server bundle depends on a few utility classes contained in a separate Jetty utilities bundle, so we'll also need to add that:

```
dwmjs% pax-import-bundle -g org.mortbay.jetty -a jetty-util -v 6.1.14
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
[INFO] --------------------------------------------------------------
[INFO] [aggregator-style]
[INFO] --------------------------------------------------------------
[INFO] [pax:import-bundle]
[INFO] Importing Jetty Utilities to
[INFO] com.dudewheresmyjar.dwmj.build:provision:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] --------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:33:49 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] --------------------------------------------------------------
dwmjs%
```

The two bundles that we've added thus far constitute the bulk of the Jetty server. But the server won't start by itself. Fortunately, the Spring-DM folks have provided an activator bundle to kick off Jetty:

```
dwmjs% pax-import-bundle -g org.springframework.osgi -a jetty.start.osgi \
?    -v 1.0.0
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
[INFO] --------------------------------------------------------------
[INFO] [aggregator-style]
[INFO] --------------------------------------------------------------
[INFO] [pax:import-bundle]
[INFO] Importing Jetty OSGi Activator to
[INFO] com.dudewheresmyjar.dwmj.build:provision:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] --------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:34:19 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] --------------------------------------------------------------
dwmjs%
```