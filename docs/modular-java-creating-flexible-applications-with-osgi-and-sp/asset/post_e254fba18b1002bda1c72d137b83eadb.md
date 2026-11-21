
As usual, pax-create-bundle adds an example service, service interface, and activator to the generated project. Go ahead and remove them, and we'll be ready to develop the spider bundle.

## Using Service Trackers

The first thing we'll need to do is to create the spider implementation class. Spidering a Maven repository is quite involved. For the purposes of our application, this involves several steps such as parsing POM files, reading a JAR file's contents, and extracting information from a JAR's META-INF/MANIFEST.MF file. For the most part, however, the functionality of the spider has nothing to do with OSGi. Therefore, in the interest of saving space and to keep our focus on consuming services, I'm going to show only the parts of the spider that are pertinent to the topic of consuming OSGi services.

```
Download dwm/spider/src/main/java/dwm/spider/internal/MavenSpider.java

package dwm.spider.internal;

import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.net.URL;

import javax.swing.text.MutableAttributeSet;
import javax.swing.text.html.HTML;
import javax.swing.text.html.HTMLEditorKit;
import javax.swing.text.html.HTML.Tag;
import javax.swing.text.html.HTMLEditorKit.ParserCallback;

import org.osgi.util.tracker.ServiceTracker;

import dwm.domain.JarFile;
import dwm.index.IndexService;

public class MavenSpider implements Runnable {
  private JarFilePopulator[] jarFilePopulators = new JarFilePopulator[] {};
  private final ServiceTracker indexServiceTracker;
  private String repositoryUrl;
  private boolean active;

  public MavenSpider(ServiceTracker indexServiceTracker) {
    this.indexServiceTracker = indexServiceTracker;
  }
}
```

- Remember, you can download the complete source code from http://www.pragprog.com/titles/cwosgi/source_code.

The MavenSpider class is constructed by passing in a service tracker. You're probably wondering what this odd little class is for. Ultimately, doesn't MavenSpider need the index service? Why not just give it the index service straightforward? Why all of the indirection?

OSGi services are a tricky bunch. They can come and go at any time. There's no way to be sure that if we give an index service to the MavenSpider at creation that the index service will still be around when we're ready to use it. For that matter, there's no guarantee that the index service is even available when we create the MavenSpider.

Rather than putting MavenSpider in the awkward position of having to manage the comings and goings of the index service, we will use a service tracker. Service trackers contain all of the magic to keep track of whether a service is available, and they hide away the complexity of dealing with the OSGi service registry through lower-level APIs. MavenSpider is given a service tracker that keeps track of the index service and, upon request through the getService() method, provides the index service so that we can add a JarFile to the index.

Even though the service tracker abstracts away any unpleasantness of dealing with the service registry's low-level APIs, getService() could still return null if the service is unavailable. So, we will need to check for a null service before calling addJarFile(). But if you'd rather wait for the service to become available, we could call waitForService() instead of getService().

```
Download dwm/spider/src/main/java/dwm/spider/internal/MavenSpider.java

public void setRepositoryUrl(String repositoryUrl) {
    this.repositoryUrl = repositoryUrl;
}

// ...
private void handleJarFile(String jarUrl) {
    // ...
    IndexService indexService =
        (IndexService) indexServiceTracker.getService();

    if(indexService != null) {
        indexService.addJarFile(jarFile);
    }
}

// ...
```

> **Caution: Don't Dally in an Activator**
> 
> The waitForService() method will block until a service is available or the specified timeout has passed. For that reason, avoid specifying a long timeout when using waitForService() in an activator's start() (or stop()) method. If the service isn't available, the bundle will get stuck in STARTING or STOPPING state while transitioning to or from an ACTIVE state.

```
Download dwm/spider/src/main/java/dwm/spider/internal/MavenSpider.java

try {
  IndexService indexService =
      (IndexService) indexServiceTracker.waitForService(10000);
  // ...
} catch (InterruptedException e) {
  // handle exception
}
```

Unlike getService(), which returns immediately, waitForService() will wait for a service to become available, up to a specified timeout (in milliseconds). In this case, waitForService() will wait up to ten seconds for the service to become available before giving up. A timeout of zero tells waitForService() to wait indefinitely.

Now that we've spent some time looking at how to use a service tracker to look up a service from the OSGi registry, you're probably wondering where that service tracker comes from. For the answer to that, look no further than SpiderActivator, the spider bundle's activator:

```
Download dwm/spider/src/main/java/dwm/spider/internal/SpiderActivator.java

package dwm.spider.internal;

import org.osgi.framework.BundleActivator;
import org.osgi.framework.BundleContext;
import org.osgi.util.tracker.ServiceTracker;

import dwm.index.IndexService;

public final class SpiderActivator implements BundleActivator {
  private ServiceTracker indexServiceTracker;

  private static String[] REPOSITORIES = new String[] {
      "http://www.dudewheresmyjar.com/repo/" };

  private static JarFilePopulator[] POPULATORS = new JarFilePopulator[] {
      new PomBasedJarFilePopulator(), new JarContentBasedJarFilePopulator() {
  };

  private final MavenSpider[] spiders = new MavenSpider[REPOSITORIES.length];

  public void start(BundleContext context) throws Exception {
      indexServiceTracker = new ServiceTracker(context, IndexService.class
          .getName(), null);
      indexServiceTracker.open();

  for (int i = 0; i < REPOSITORIES.length; i++) {
      MavenSpider spider = new MavenSpider(indexServiceTracker);
      spider.setRepositoryUrl(REPOSITORIES[i]);
      spider.setJarFilePopulators(POPULATORS);

  Thread thread = new Thread(spider);
      thread.start();
  }

  public void stop(BundleContext context) throws Exception {
      for (int i = 0; i < spiders.length; i++) {
          spiders[i].stop();
      }

      indexServiceTracker.close();
  }
}
```

SpiderActivator's main job is to create an instance of MavenSpider for each Maven repository that will be crawled (in this case, an artificial repository). But first, it creates a service tracker to track the index service. The constructor for ServiceTracker takes three parameters:

- The bundle context
- The name of the service to be tracked
- An optional service tracker customizer (org.osgi.util.tracker.ServiceTrackerCustomizer)

Since we need to track the index service, we pass in the bundle context and the fully qualified name of the IndexService interface.

As for the third parameter, ServiceTrackerCustomizer is an odd little interface that lets us hook into the service tracker to monitor when services are added, removed, or modified. We won't need a service tracker customizer, though—so we'll give it a null service tracker customizer.

The last thing that the activator does is create a MavenSpider instance for each of the repositories and sends them off to crawl. So that the start() method can finish without waiting for the crawlers (Maven repositories are large—it might take awhile). SpiderActivator fires off a thread for each spider to crawl in.

## Please Don't Crawl |Biblio

As a consequence of crawling a repository, the spider generates a lot of traffic. Maven repositories are geared toward serving occasional requests for Java libraries but may not be prepared to handle a barrage of requests from our spider.

Please be a good citizen, and do not configure the spider to crawl the central repository at |Biblio or other repository that you do not have express permission to crawl. Or better yet, set up a local repository, and set the spider bundle to crawl it.

The spider bundle is almost complete. The only thing left to do is to register SpiderActivator as the bundle's activator by adding a line in the BND instruction file:

```
Download file: dwm/spider/osgi.bnd
Bundle-Activator: dwm.spider.internal.SpiderActivator
```

All of the bundle's pieces are in place. We're almost ready to build and deploy the spider bundle and watch it crawl a repository.

## Deploying the Spider Bundle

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
