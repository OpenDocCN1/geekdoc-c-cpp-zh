# OSGi Services

In the previous chapter, we created and installed a simple OSGi bundle that defined a domain class for Dude. Where's My JAR?. Now we're going to put that domain class to work. Because the focus of this chapter is OSGi's service layer, we're going to continue fleshing out the application by building a bundle that publishes the index service. The index service, as you may recall, is responsible for both adding JarFile entries to an index and searching the index for any JarFiles that meet given search criteria. Then we'll create the spider bundle that will use the index service to index JAR files that it finds while scouring Maven repositories.

# 5.1 Creating an OSGi Service

To get started with the index service, we'll use Pax Construct's pax-create-bundle script to generate the index bundle subproject. From within the top-level dwm directory, run pax-create-bundle, specifying the bundle project's name, base package, Maven group ID, and version:

```
dwmj% pax-create-bundle -n index -p dwmj.index -g com.dudewheresmyjar \
?
[INFO] Scanning for projects...
[INFO] ------------------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:create-bundle]
[INFO] (aggregator-style)
--------------------------------------------------------------------------------
[INFO]
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 7 seconds
[INFO] Finished at: Fri Mar 06 15:58:08 CST 2009
[INFO] Final Memory: 10M/19M
--------------------------------------------------------------------------------
[INFO]
dwmj%
```