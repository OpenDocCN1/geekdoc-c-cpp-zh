Even before bothering with the previous incompatibilities, we should ask ourselves why model paths? After all, java.io.File handles all the underlying platform “difficulties” and can transform the paths correctly even if we are not in the “correct” platform. The following simple example, which was run under Windows in order to get the C drive as the file system root, reveals this fact:

```
scala> import java.io.File
scala> println(new File("/").getAbsolutePath)
C:\\
```

The truth is that File models two concepts with just one implementation. The first one is the file path and the second is the file itself. We would like to separate the two concepts, so that they can be combined later only when necessary. We want to elevate the path to a first-class entity.

Working with relative paths can be tedious. There must already be a lot of source code lines that just concatenate strings to create relative paths:

```
System.getProperty("user.dir")
+ "/." + m2.repository("/")
+ GroupId.replace('.', '/') + "/"
+ ArtifactId + "/"
+ VersionId
```

The example above demonstrates some string concatenation to obtain the directory where the local copy of a maven-managed library resides (Apache Maven is a software project management and comprehension tool).

So how exactly do we expect to handle paths and what requirements do we wish to impose on a Path API? Which should be our guiding principles for the design? It seems logical to assume that paths should be

+   (i) typefull,
+   (ii) composable,
+   (iii) user-friendly,
+   (iv) platform independent,
+   (v) immutable.

By typefull, we mean that it is best to avoid using plain strings. Even if the low-level representation that either makes more sense or seems more obvious than the others is the String, do not expose strings at the user level directly. This has a couple of clear advantages.

+   (i) Method overloading works much better, since we do not have to count paths as strings and so the combinations of path and string parameters can be greater.