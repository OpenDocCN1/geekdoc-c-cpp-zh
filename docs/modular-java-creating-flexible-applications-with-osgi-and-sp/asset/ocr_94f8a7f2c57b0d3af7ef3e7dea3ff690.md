we'll need to modify the Compass bundle's manifest so that we can get at its content.

# ## 4.2 Contending with Nonbundle Dependencies

In a perfect world, pizza would be categorized as health food, we'd power our notebook computers from a wireless power source, and all JAR files would already be OSGi bundles.

Unfortunately, this is not an ideal world, and not every JAR file you'll encounter is a full-fledged OSGi bundle. In fact, a great number of libraries that you probably want to use in your applications do not have a proper OSGi-enabling MANIFEST.MF file.

We've already run into an example of a JAR file that isn't an OSGi bundle: Compass. Actually, the Compass 2.1.1 JAR file does contain a manifest with a Bundle-SymbolicName: header (which satisfies the minimum requirements for an OSGi bundle). Oddly enough, however, while the Compass JAR has a proper OSGi manifest, it seems to be incomplete. That's because the Compass manifest doesn't export any packages. Therefore, even though we can install Compass as a bundle into the OSGi framework, we can't use any of the classes, interfaces, or annotations that it contains. So, despite the presence of a Bundle-SymbolicName: header, we'll need to treat Compass as if it were a nonbundle JAR file.

Although we don't develop software in a perfect world, hope is not lost if your OSGi-based application depends on a library that doesn't provide an OSGi bundle. One way to fix the Compass bundle is to expand it, edit its manifest, and then reconstitute the contents back into a new JAR file. But that seems a bit extreme, especially if it's a manual effort.

Instead, let's consider two less extreme ways to bring nonbundle JARs into our OSGi application:

+   * Embed the JAR files within the bundles that need them.
+   * Wrap the JAR files with an OSGi manifest.

Let's take a look at how to use each of these techniques to be able to use Compass in our application.

# ### Embedding JARs

The first option for using nonbundle JARs in an OSGi application is to directly embed the JAR files into the bundle. But wait a minute. Isn't