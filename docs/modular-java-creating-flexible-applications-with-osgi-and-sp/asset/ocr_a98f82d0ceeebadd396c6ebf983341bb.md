And then the domain bundle:

```
index% pax-import-bundle -g com.dudewheresmyjar -a domain -v 1.0.0-SNAPSHOT
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.index [dwmj.index]
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
	(aggregator-style)]
[INFO]
[INFO] [pax:import-bundle]
[INFO] Adding com.dudewheresmyjar.domain [dwmj.domain] as dependency to
	com.dudewheresmyjar.index:bundle:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 06 16:20:32 CST 2009
[INFO] Final Memory: 8M/19M
[INFO]-------------------------------------------------------------
index%
```

Now we have a service interface and implementation class. But if you take another look at those classes, you'll see that there's nothing special about them that makes them an OSGi service. They're just a plain-old Java class and a plain-old Java interface (POJO/POJI). That's a good thing because it demonstrates the lightweight nature—the OSGi API hasn't crept into our service implementation. But it also means that just writing a service class doesn't do anything to make it an OSGi service. We need something more to publish the service.

# Publishing the Service with a Bundle Activator

The key to publishing a service is a bundle activator. We've already seen one bundle activator earlier in this book (see Section 2.3, Publishing a Hello Service, on page 37). The activator that we'll create to publish the index service is remarkably similar to that activator:

![](bbox=[0.13, 0.72, 0.62, 0.74])

```
package dwmj.index.internal;

import org.compass.core.Compass;
import org.compass.core.config.CompassConfiguration;
import org.compass.core.config.CompassEnvironment;
import org.osgi.framework.BundleActivator;
import org.osgi.framework.BundleContext;

import dwmj.domain.JarFile;
import dwmj.Index.IndexService;
```