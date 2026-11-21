```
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

+   - The bundle context
+   - The name of the service to be tracked
+   - An optional service tracker customizer (org.osgi.util.tracker.ServiceTrackerCustomizer)

Since we need to track the index service, we pass in the bundle context and the fully qualified name of the IndexService interface.

As for the third parameter, ServiceTrackerCustomizer is an odd little interface that lets us hook into the service tracker to monitor when services are added, removed, or modified. We won't need a service tracker customizer, though—so we'll give it a null service tracker customizer.

The last thing that the activator does is create a MavenSpider instance for each of the repositories and sends them off to crawl. So that the