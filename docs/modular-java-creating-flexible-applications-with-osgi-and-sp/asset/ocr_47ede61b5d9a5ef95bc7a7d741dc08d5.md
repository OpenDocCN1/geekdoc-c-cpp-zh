As you can see, the domain bundle is still not starting. To figure out what's going on, let's use Eclipse's digg command:

```
osgi> diag 3
initial@reference:file:com.dudewheresmyjar.domain_1.0.0.SNAPSHOT.jar/ [3]
Direct constraints which are unresolved:
Missing imported package com.gigaspaces.datasource_0.0.0.
Missing imported package com.gigaspaces.events_0.0.0.
Missing imported package com.gigaspaces.events.batchng_0.0.0.
Missing imported package com.ibatis.sqlmap.client_0.0.0.
Missing imported package com.ibatis.sqlmap.client.event_0.0.0.
Missing imported package com.ibatis.sqlmap.engine.impl_0.0.0.
Missing imported package com.ibatis.sqlmap.engine.mapping.result_0.0.0.
Missing imported package com.ibatis.sqlmap.engine.mapping.statement_0.0.0.
Missing imported package com.j_spaces.core_0.0.0.
...
```

Wow! it seems that our domain bundle now depends on a lot of other packages, including packages in libraries such as Gigaspaces and iBATIS. But I don't remember making any changes that would cause the domain bundle to depend on these packages. What's going on?

It just so happens that even though our domain bundle doesn't need any of those packages, Compass does. And when we embedded Compass within the domain bundle, that meant that the domain bundle would have to declare those imports on behalf of the embedded Compass library. But does this mean that we must install those other libraries as bundles in the OSGi framework? Not necessarily....

By default, Pax Construct instructs BND to generate a manifest that imports every package needed by a bundle (and, in this case, by any libraries embedded within a bundle). That's why Equinox couldn't start the domain bundle—the embedded Compass library was demanding packages that aren't being provided by other bundles.

The good news, however, is that most of Compass' dependencies are optional. Compass comes with support for Gigaspaces, TopLink, iBATIS, and a lot of other third-party libraries. Unless we're using those parts of Compass, we shouldn't need to install them in OSGi.

What we need is a way to tell the OSGi framework to not require those packages. To do that, we can add the following directive to the domain bundle BND instruction file (osgi.bnd):

```
Download dwm/domain/osgi-embedded.bnd

Import-Package: *;resolution:=optional
```