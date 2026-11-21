of the classes it contains). It will send the meta-information to the index service (more on that in a moment) to be added to the index and then continue looking for more JAR files.

# A JAR-File Domain

JAR files can get rather large, so it's not desirable (nor necessary) for _Dude, Where's My JAR?_ to keep the JAR files once it has indexed them. Instead, we only need to collect a set of basic information about each JAR to be searched upon later.

Some of the information that may be interesting about a JAR is the following:

+   - The URL of the Maven repository where the JAR was found.
+   - The Maven group ID, artifact ID, and version of the JAR.
+   - A list of the JAR's contents (e.g., a list of the .class files contained within the JAR).
+   - It might be nice to know whether the JAR is a proper OSGi bundle (that is, does its META-INF/MANIFEST.MF have a Bundle-SymbolicName header?).

This information can be collected into a simple domain object.

# The Index Service

Once the spider has collected meta-information about a JAR file, it'll need to hand it off to some service to be indexed. Later, when a user searches for a JAR file, we'll also need a way to search that index and produce a result set.

For both indexing and searching, we'll create an index service. It'll offer two functions:

+   - Given JAR file meta-information, it will add the information to an index.
+   - Given a search string, it will produce a collection of JAR file meta-information that matches the search criteria.

Under the covers, the index service uses Compass (an object-mapping abstraction over Lucene) to populate and search the index.