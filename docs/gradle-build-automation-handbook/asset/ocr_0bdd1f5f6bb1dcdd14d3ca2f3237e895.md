![](bbox=[0.095, 0.095, 0.955, 0.465])

Figure 2.3: Gradle Build Daemon ON

Setting system properties, we can manage common properties to all projects, and how to improve the performance with JVM memory management and gradle's daemon.

In addition, we can set these properties in console with the -D Java command option. See how to do that.

```
E:\JavaCodeGeeks JCG\Gradle Properties Tutorial>gradle helloWorld -Dorg.gradle.daemon=false
:helloWorld
Welcome to JCG Gradle Tutorial
BUILD SUCCESSFUL
Total time: 1.873 secs
```

There are some other System Properties:

+   - org.gradle.java.home, Specifies the Java Home for the Gradle build process.
+   - org.gradle.jvmargs, Manage the memory settings for the JVM
+   - org.gradle.configureondemand, Enables a new incubating and building mode, that's an advanced feature when we work with multi-projects, which results in a faster builds.
+   - org.gradle.parallel, Enables the parallel mode for incubating mode.