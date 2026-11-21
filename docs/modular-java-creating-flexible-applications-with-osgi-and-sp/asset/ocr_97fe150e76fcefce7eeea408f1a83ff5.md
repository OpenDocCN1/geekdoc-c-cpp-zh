But since Spring-DM's handling that for us now, we can get rid of it:

```
dwmjs% cd index
index% rm src/main/java/dwmj/index/internal/IndexServiceActivator.java
index%
```

We'll also need to delete the Bundle-Activator entry from the osgi.bnd file.

Now that we've swapped out the bundle activator for a Spring-DM service declaration, let's rebuild the index service...

```
index% mvn install
[INFO] Scanning for projects...
...
--------------------------------------------------
[INFO]
[INFO] BUILD SUCCESSFUL
--------------------------------------------------
[INFO]
[INFO] Total time: 7 seconds
[INFO] Finished at: Fri Mar 20 15:47:34 CDT 2009
[INFO] Final Memory: 13M/31M
--------------------------------------------------
[INFO]
index%
```

... and then provision it:

```
index% cd ..
dwmjs% pax-provision
[INFO] Scanning for projects...
...
Caused by: java.lang.ClassNotFoundException:
org.compass.core.config.binding.metadata.AsmMetaDataReader
not found from bundle [com.dudewheresmyjar.index]
...
osgi>
```

Oops! It looks like our index bundle had a little trouble getting started.

Now that we're using Compass' configuration namespace for Spring, our bundle needs to import some packages that we're not currently importing. But wait—the index service is already using Compass in some capacity, and we haven't had to import any Compass packages before. Why must we import Compass packages now?

The answer is a bit nonobvious. As you'll recall, our build is using the BND tool to generate the MANIFEST.MF file from the osgi.bnd file. When we were programmatically working with Compass in the bundle activator, BND was able to figure out what packages to import by analyzing the activator and the service classes. But now the activator class has gone away, and we're declaring much of the Compass stuff in the Spring configuration file.