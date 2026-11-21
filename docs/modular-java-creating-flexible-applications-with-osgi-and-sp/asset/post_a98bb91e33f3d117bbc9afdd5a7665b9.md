
annotations. That's because we haven't added Compass as a dependency in the project. Let's fix that by adding Compass as a dependency in pom.xml. Open the domain bundle project's pom.xml in your editor, and add the following `<dependency>` to the `<dependencies>` block:

```
<dependency>
<groupId>org.compass-project</groupId>
<artifactId>compass</artifactId>
<version>2.1.1</version>
</dependency>
```

You're probably wondering how I knew what the group and artifact IDs should be. Well, it certainly would be nice if there were some sort of search engine that would find these things for us. But since nobody has developed one of those yet, I figured it out by reading the Compass website.

At the same time, I also happened to learn that Compass isn't in the central Maven repository—Compass has its own repository. In typical Maven fashion, we could add the following `<repository>` entry to the pom.xml file:

```
<repository>
<id>compass-project.org</id>
<name>Compass</name>
<url>http://repo.compass-project.org/url>
</repository>
```

Or, since we're using Pax Construct, we can use the pax-add-repository script:

```
dwmj% pax-add-repository -i compass -u http://repo.compass-project.org
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:add-repository]
[INFO] (aggregator-style)
[INFO]
[INFO] [pax:add-repository]
[INFO] Adding repository http://repo.compass-project.org to
com.dudewheresmyjar.dwmj:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 06 00:08:57 CST 2009
[INFO] Final Memory: 9M/18M
[INFO]
-------------------------------------------------
dwmj%
```

With Compass added as a dependency in Maven, we're ready to try the build again. This time, things seem to go a little bit better:

```
domain% mvn install
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.domain [dwmj.domain]
[INFO]    task-segment: [install]
[INFO] ------------------------------------------------------------------------
[INFO]
...
```

And with that we have built the first bundle for our application. But before we get too celebratory, we should probably deploy it to the OSGi framework to see what happens.

## Deploying the Bundle

In Chapter 2, we created and deployed a bundle that contained an activator class. As a result, we were given instant feedback from the bundle when it was started (as well as when it was stopped). The domain bundle, on the other hand, is much simpler and doesn't include any executable code. But that won't stop us from deploying it into the container and poking at it to see what happens.

As it turns out, Pax Construct's repertoire isn't limited to creating projects and bundles. Pax Construct also comes with the pax-provision script, which will automatically start an OSGi framework and deploy all the bundles associated with the project. To give it a spin, run it from the top-level project directory:

```
dwmj% pax-provision
[INFO] Scanning for projects...
[INFO] Reactor build order:
[INFO]   com.dudewheresmyjar.dwmj (OSGi project)
[INFO]   dwmj - plugin configuration
[INFO]   dwmj - wrapper instructions
[INFO]   dwmj - bundle instructions
[INFO]   dwmj - imported bundles
[INFO]   com.dudewheresmyjar.domain [dwmj.domain]
[INFO] ------------------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:provision (aggregator-style)]
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] [pax:provision]
[INFO] Installing /Users/wallsc/Projects/projects/dwmj/runner/deploy-pom.xml to
/Users/wallsc/.m2/repository/com/dudewheresmyjar/dwmj/build/
deployment/1.0.0-SNAPSHOT/deployment-1.0.0-SNAPSHOT.pom
```

## Pax Runner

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

It seems that in addition to a few core Equinox bundles, Pax Runner has installed our domain bundle (id=3) and Compass (id=4). Now that's smart: Pax Runner not only knew to install our bundle, but it was able to figure out, from the Maven POM, that we'd also need Compass.

Our bundle is installed and everything seems in order, except for the fact that our bundle isn't active. Hmmm. Why didn't Pax Runner start it for us like it did for the other bundles? Oh well, let's start it ourselves:

```
osgi> start 3
org.osgi.framework.BundleException: The bundle could not be resolved. Reason: Missing Constraint: Import-Package: org.compass.annotations; version="0.0.0"
 at org.eclipse.osgi.framework.internal.core.BundleHost.startWorker
 at org.eclipse.osgi.framework.internal.core.AbstractBundle.start
 at org.eclipse.osgi.framework.internal.core.AbstractBundle.start
 at org.eclipse.osgi.framework.internal.core.FrameworkCommandProvider._start
 at sun.reflect.NativeMethodAccessorImpl.invoke0
 at sun.reflect.NativeMethodAccessorImpl.invoke
 at sun.reflect.DelegatingMethodAccessorImpl.invoke
 at java.lang.reflect.Method.invoke
...
 osgi>
```

Whoa! That was unexpected. Apparently our bundle can't be started because it can't find the org.compass.annotations package. That's funny ... I don't remember adding an Import-Package: header to the bundle's manifest. In any event, if our bundle is importing that package, would you not think that the Compass bundle would export it? Let's check into it by seeing what the Compass bundle has to offer:

```
osgi> bundle 4
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Id=4, Status=ACTIVE Data Root=/Users/wallsc/Projects/projects/dwmj/runner/
equinox/org.eclipse.osgi/bundles/4/data
No registered services.
No services in use.
No exported packages
No imported packages
No fragment bundles
Named class space
org.compass-project.compass; bundle-version="2.1.1"[provided]
No required bundles
osgi>
```

The No exported packages line looks to be the root of our problem. In fact, the Compass bundle looks pretty much useless as is. It seems that we'll need to modify the Compass bundle's manifest so that we can get at its content.

## 4.2 Contending with Nonbundle Dependencies

In a perfect world, pizza would be categorized as health food, we'd power our notebook computers from a wireless power source, and all JAR files would already be OSGi bundles.

Unfortunately, this is not an ideal world, and not every JAR file you'll encounter is a full-fledged OSGi bundle. In fact, a great number of libraries that you probably want to use in your applications do not have a proper OSGi-enabling MANIFEST.MF file.

We've already run into an example of a JAR file that isn't an OSGi bundle: Compass. Actually, the Compass 2.1.1 JAR file does contain a manifest with a Bundle-SymbolicName: header (which satisfies the minimum requirements for an OSGi bundle). Oddly enough, however, while the Compass JAR has a proper OSGi manifest, it seems to be incomplete. That's because the Compass manifest doesn't export any packages. Therefore, even though we can install Compass as a bundle into the OSGi framework, we can't use any of the classes, interfaces, or annotations that it contains. So, despite the presence of a Bundle-SymbolicName: header, we'll need to treat Compass as if it were a nonbundle JAR file.

Although we don't develop software in a perfect world, hope is not lost if your OSGi-based application depends on a library that doesn't provide an OSGi bundle. One way to fix the Compass bundle is to expand it, edit its manifest, and then reconstitute the contents back into a new JAR file. But that seems a bit extreme, especially if it's a manual effort.

Instead, let's consider two less extreme ways to bring nonbundle JARs into our OSGi application:

- Embed the JAR files within the bundles that need them.
- Wrap the JAR files with an OSGi manifest.

Let's take a look at how to use each of these techniques to be able to use Compass in our application.

### Embedding JARs

The first option for using nonbundle JARs in an OSGi application is to directly embed the JAR files into the bundle. But wait a minute. Isn't
