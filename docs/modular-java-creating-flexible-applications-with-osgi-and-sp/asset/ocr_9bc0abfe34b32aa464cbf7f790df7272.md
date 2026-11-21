# Please Don't Crawl |Biblio

As a consequence of crawling a repository, the spider generates a lot of traffic. Maven repositories are geared toward serving occasional requests for Java libraries but may not be prepared to handle a barrage of requests from our spider.

Please be a good citizen, and do not configure the spider to crawl the central repository at |Biblio or other repository that you do not have express permission to crawl. Or better yet, set up a local repository, and set the spider bundle to crawl it.

start() method can finish without waiting for the crawlers (Maven repositories are large—it might take awhile). SpiderActivator fires off a thread for each spider to crawl in.

The spider bundle is almost complete. The only thing left to do is to register SpiderActivator as the bundle's activator by adding a line in the BND instruction file:

```
Download file: dwm/spider/osgi.bnd
Bundle-Activator: dwm.spider.internal.SpiderActivator
```

All of the bundle's pieces are in place. We're almost ready to build and deploy the spider bundle and watch it crawl a repository.

# Deploying the Spider Bundle

There's only one more thing to do before we can build the spider bundle. Since the spider directly depends on classes and interfaces from the domain and index bundles, we'll need to make sure that they're in the compile-time classpath. For that, we'll use Pax Construct's pax-add-dependency script. First, we'll add the domain bundle as a dependency to the spider bundle:

```
spider% pax-import-bundle -g com.dudewheresmyjar -a domain -v 1.0.0-SNAPSHOT
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.spider [dwm.spider]
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
[INFO] (aggregator-style)
[INFO]
[INFO] [pax:import-bundle]
[INFO] Adding com.dudewheresmyjar.domain [dwm.domain] as dependency to
[INFO] com.dudewheresmyjar:spider:bundle:1.0.0-SNAPSHOT
```