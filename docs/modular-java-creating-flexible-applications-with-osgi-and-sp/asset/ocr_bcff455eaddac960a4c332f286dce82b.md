By adding <osgi:managed-service> under the bean declaration, we’re asking Spring-DM to automatically inject values from the Configuration Admin Service (where the PID is dmwj.spider) into the MavenSpider’s properties. More specifically, we want Spring-DM to inject the repositoryUrl property. Therefore, we’ll need to be sure to include a value for repositoryUrl in the dmwj.spider.properties file:

```
Download dmwj/dmwj/src/main/etc/conf/services/dmwj.spider.properties
repositoryUrl=http://www.dudewheresmyjar.com/repo/
```

The relationship between the Spring context file and the properties file is illustrated in Figure 10.3, on the previous page.

Again, the Configuration Admin Service will be available only in the distribution build. Therefore, in the event that the values can’t be auto-wired from the Configuration Admin Service (such as when running the application using pax-provision), we can provide a default value for the property by simply using the <property> element. Any values found by <osgi:managed-service> will always override those specified by <property>.

# 10.5 Configuring the Web Server

We’ve configured logging, the Felix Web Console, and our application’s Spring beans. Before we put the topic of configuration to rest, we have one more thing that we can configure: the web server itself.

We’ve already configured the HTTP Service that serves the Felix Web Console. But remember that our application is served by a separate Jetty instance and not by the HTTP Service. The web server that serves our application is a full-blown Jetty (or Tomcat) server and is configured separately from the HTTP Service.

The trick to configuring the application’s web server is to wrap up a configuration file in a fragment that is hosted by the web server’s starter bundle. In the case of Jetty, that means creating a jetty.xml file and packaging it in a fragment that is hosted by the Jetty starter bundle.

The first thing we need to do is create a new bundle project for our fragment. Once again we turn to our old friend, the pax-create-bundle script. Since we’re not going to need the sample Java files produced by pax-create-bundle, we’ll be sure to set the interface and internals settings to false.