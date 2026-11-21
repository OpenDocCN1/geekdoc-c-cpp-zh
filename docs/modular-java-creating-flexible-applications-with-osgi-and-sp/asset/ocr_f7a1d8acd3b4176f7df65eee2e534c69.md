# Creating the Bundle

You'll recall that an OSGi bundle is little more than a JAR file with some special entries in its META-INF/MANIFEST.MF file. So, using your favorite IDE or text editor, let's first create a MANIFEST.MF file for our Hello World bundle:

```
Bundle-ManifestVersion: 2
Bundle-SymbolicName: com.pragprog.HelloWorld
Bundle-Name: HelloWorld
Bundle-Version: 1.0.0
Bundle-Activator: com.pragprog.hello.HelloWorld
Import-Package: org.osgi.framework
```

There are several important things being said in these headers, so let's examine each of them:

# Bundle-ManifestVersion

This header gives the OSGi specification to use to read the bundle. Oddly enough, the default value of 1 indicates OSGi release 3, while 2 indicates OSGi release 4 and later. Confusing? You bet! To keep it simple, just remember that it should always be 2.

# Bundle-SymbolicName

This header is the only required header and specifies a unique identifier for the bundle. The value can be virtually anything, but it is strongly recommended that you follow a reverse domain name convention (just like Java package names) when deciding on a bundle's symbolic name—to help ensure its uniqueness.

# Bundle-Name

This header specifies a human-readable name for the bundle that is easier to read than the symbolic name. You can name your bundles anything you like, as long as it doesn't contain any spaces.

# Bundle-Version

This is the version of the bundle. We'll talk more about versioning later.

# Bundle-Activator

This is the fully qualified class name of a special bundle life-cycle class called an activator. This class implements the BundleActivator interface, and its start() and stop() methods will be invoked when the bundle is started and stopped (respectively). We'll see what com.pragprog.hello.HelloWorld looks like in a moment.