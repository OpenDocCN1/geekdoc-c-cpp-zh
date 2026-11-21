# Accessing the Equinox Console via Telnet

Another option for accessing the Equinox console is to have it listen on a Telnet port. To do that, we need to pass a port number to Equinox's -console option. But since Pax Runner hides the details of the underlying OSGi framework, it's not obvious how to set that option.

The trick is to set FRAMEWORK_OPTS to include the -console option. For example, if we want the Equinox console to be available on port 8888, our runner.args file might look like this:

```
-DFRAMEWORK_OPTS="-console 8888" --platform=equinox --repositories=file:../equinox scan-dir:.../lib
```

Note that although this offers an alternate way to access the Equinox console, it doesn't address any form of security. Anyone with a Telnet client and knowledge of the port number can access the Equinox console.

Wait a minute. We're using Equinox, not Felix. How can we use the Felix Web Console if we're not using Felix?

As it turns out, the Felix Web Console is not specific to the Felix OSGi implementation, and can be used with any OSGi framework implementation. This fact is a testament to the portability of OSGi bundles across all OSGi implementations.

All that you need to do to add the Felix Web Console is to add a handful of bundles to the OSGi runtime. For the purposes of our application distribution, this means adding those bundles as <dependency>s to the distribution project's pom.xml file. First, we'll need to add the web console bundle itself:

```
<dependency>
<groupId>org.apache.felix</groupId>
<artifactId>org.apache.felix.webconsole</artifactId>
<version>1.2.2</version>
</dependency>
```

The web console bundle depends on the Felix Service Component Runtime (SCR), the Felix Preferences Services, and the Felix Shell.