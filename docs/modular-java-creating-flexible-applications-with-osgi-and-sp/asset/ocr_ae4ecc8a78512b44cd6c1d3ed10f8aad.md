Unfortunately, BND doesn't analyze the Spring configuration file when putting together its list of packages to import. So, we'll have to add those imports to osgi.bnd ourselves:

```
Import-Package: * , \
org.compass.core.engine.naming, \
org.compass.core.executor.concurrent, \
org.compass.core.cache.first, \
org.compass.core.lucene.engine.analyzer, \
org.compass.core.lucene.engine.optimizer, \
org.compass.core.transaction, \
org.apache.lucene.index, \
org.apache.lucene, \
org.apache.lucene.document, \
org.apache.lucene.queryParser, \
org.apache.lucene.search, \
org.apache.lucene.store, \
org.compass.core.util, \
org.compass.core.config.binding.metadata, \
org.compass.core.json.impl.converter
```

The first item in the import list is * , which tells BND to import all packages that it finds while analyzing Java classes—the default import behavior. What follows are the packages that are needed by Compass.¹

```
dwmjs% pax-provision
[INFO] Scanning for projects...
...
Caused by: java.lang.NoClassDefFoundError:
org/springframework/transaction/PlatformTransactionManager
...
osgi>
```

We have one more hurdle to overcome. It seems that Spring can't create the compass bean because it can't find org.springframework.transaction.PlatformTransactionManager. What? Spring cannot find one of its own classes?

As it turns out, PlatformTransactionManager resides in a separate bundle from the Spring bundles that we've already installed. To get past this problem, we're going to need to add Spring's transaction support bundle to our project.

1. I figured out what packages are needed by a tedious trial and error effort. I'm sparing you the effort of walking you through that exercise. But if you'd like to try it yourself, you can start by importing org.compass.core.engine.naming—the package containing the class that was the subject of the ClassNotFoundException we encountered—and following the breadcrumbs from there.