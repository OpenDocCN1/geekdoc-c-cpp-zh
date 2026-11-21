For brevity's sake, I've cut out most of the output produced when running the test. But the punch line is the same: the test passes. Therefore, we know that our index service is working correctly (or at least within the expectations of the shouldIndexAndFindJarFileObject() method). As we continue to develop the application, we'll know if the changes we make break the index service, because this test will be the first to complain.

Our application is really starting to take shape. In this chapter, we added another bundle to the mix—this time with a service published in the OSGi service registry. And even though we haven't yet developed any bundles that consume that service, we've been able to test drive it with an integration test driven by Pax Exam.

But a service isn't any good unless someone uses it. Let's build something that uses the index service.

# ## 5.3 Consuming OSGi Services

As you'll recall from Chapter 3, Dude, Where's My JAR?, on page 45, the index service will ultimately have two consumers: the web front end and the repository spider. The web front end will use the index service to look search for JAR files to meet a user's criteria. The spider will use the index service to stock the search engine's index with the JAR files that it finds in Maven repositories. We'll get to the web front end later in Chapter 7, Creating Web Bundles, on page 129. But we'll go ahead and build the spider now.

First things first... the repository spider represents another module of our application and thus will be contained within its own bundle. Therefore, we'll need to create a new bundle project. Once again, we call on the pax-create-bundle script:

```
```
dwmj% pax-create-bundle -g com.dudewheresmyjar -p dwmj.spider -n spider \
    -v 1.0.0-SNAPSHOT
[INFO] Scanning for projects...
...
[INFO] Archetype created in dir: /Users/wallsc/Projects/projects/dwmj/spider
-------------------------------------------------------
[INFO] BUILD SUCCESSFUL
-------------------------------------------------------
[INFO] Total time: 8 seconds
[INFO] Finished at: Sat Mar 07 16:43:22 CST 2009
[INFO] Final Memory: 10M/19M
-------------------------------------------------------
dwmj%
```
```