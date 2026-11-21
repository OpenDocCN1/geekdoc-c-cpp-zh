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