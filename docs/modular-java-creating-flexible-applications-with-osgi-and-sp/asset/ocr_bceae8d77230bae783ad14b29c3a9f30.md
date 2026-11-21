# Pax Runner

Pax Runner (0.14.1) from OPS4j - http://www.ops4j.org

```
-> Using config [classpath:META-INF/runner.properties]
-> Provision from [/Users/wallsc/Projects/projects/dwm/runner/deploy-pom.xml]
-> Provision from [scan-pom:file:/Users/wallsc/Projects/projects/dwm/runner/deploy-pom.xml]
-> Using property [org.osgi.service.http.port=8080]
-> Using property [org.osgi.service.http.port.secure=8443]
-> Installing bundle [[filename=mvn:com.dudewheresmyjar.domain/1.0.0-SNAPSHOT,
startlevel=null,shouldStart=true,shouldUpdate=false]]
-> Installing bundle [[filename=mvn:org.compass.project/compass/2.1.1,
startlevel=null,shouldStart=true,shouldUpdate=false]]
-> Using default executor
-> Downloading bundles...
-> mvn:com.dudewheresmyjar.domain/1.0.0-SNAPSHOT : 4186 bytes @ [ 2093Kbps ]
-> mvn:org.compass-project/compass/2.1.1 : 2195374 bytes @ [ 6290Kbps ]
-> Execution environment [J2SE-1.5]
-> Starting platform [Equinox 3.4.1]. Runner has successfully finished his job!
```

osgi>

Under the covers, pax-provision uses another Pax project, Pax Runner, to do its dirty work. Pax Runner is responsible for downloading an OSGi framework (Equinox 3.4.0 in this case), starting it, and then installing and starting a set of bundles. When used with Pax Construct, that set of bundles is determined from the set of bundle projects and dependencies in the Pax Construct-managed OSGi project.

Notice that once Pax Runner has finished its job, we're presented with our old friend, the osgi> prompt. Let's use it to see what was deployed:

```
osgi> ss
```

Framework is launched.

| id | State | Bundle |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.2.R34x_v20080826-1230 |
| 1 | ACTIVE | org.eclipse.osgi.util_3.1.300.v20080303 |
| 2 | ACTIVE | org.eclipse.osgi.services_3.1.200.v20070605 |
| 3 | INSTALLED | com.dudewheresmyjar.domain_1.0.0.SNAPSHOT |
| 4 | ACTIVE | org.compass-project.compass_2.1.1 |

```
osgi>
```