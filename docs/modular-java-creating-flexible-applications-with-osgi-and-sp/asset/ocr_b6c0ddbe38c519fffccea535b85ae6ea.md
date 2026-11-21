This test method is a bit more interesting than the first. It starts by retrieving a reference to the index service (by calling retrieveIndexService()), which we'll see in a moment) and asserting that it isn't null. Then it creates a test JAR file and asks the index service to index it. Next, it searches the index and asserts that the JAR file that was originally indexed can be found. Finally, it cleans up after itself by removing the JAR file from the index and then asserting that it won't be found if searched for again.

As for the retrieveIndexService() method, it looks like this:

```
private IndexService retrieveIndexService() throws InterruptedException {
    ServiceTracker tracker = new ServiceTracker(bundleContext,
        IndexService.class.getName(), null);
    tracker.open();
    IndexService indexService = (IndexService) tracker.waitForService(5000);
    tracker.close();
    assertNotNull(indexService);
    return indexService;
}
```

This method uses a service tracker to look up the index service from the OSGi service repository. We'll talk a bit more about service trackers in Section 5.3, _Using Service Trackers_, on page 101.

But for now, the only thing left to do is to see this test pass. So, let's kick off the Maven test goal again:

```
bundle-tests% mvn test
[INFO] Scanning for projects...
...
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 22.442 sec

Results :

Tests run: 2, Failures: 0, Errors: 0, Skipped: 0

-------------------------------------------------------
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO] -------------------------------------------------------
[INFO] Total time: 26 seconds
[INFO] Finished at: Fri Mar 06 16:59:08 CST 2009
[INFO] Final Memory: 10M/22M
[INFO] -------------------------------------------------------
bundle-tests%
```