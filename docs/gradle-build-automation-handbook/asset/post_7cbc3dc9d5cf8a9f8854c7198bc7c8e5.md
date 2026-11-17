
```
// Compile, Test and Run dependencies
dependencies {
    apiCompile 'commons-codec:commons-codec:1.5';
    implCompile sourceSets.api.output
    implCompile 'commons-lang:commons-lang:2.6';
    testCompile 'junit:junit:4.9';
    testCompile sourceSets.api.output
    testCompile sourceSets.impl.output
    runtime configurations.apiRuntime
    runtime configurations.implRuntime
}
// JAR Task Configuration, define output the directories that make up the file.
jar {
    from sourceSets.api.output
    from sourceSets.impl.output
}
javadoc {
    // but the main sourceset contains both api & impl sourceset, javadoc will generate all documentation
    source sourceSets.api.allJava
}
test {
    // Print in console the result of test
    afterTest { test, result ->
    println 'Executing test ${test.name} [${test.className}] with result: ${result.resultType}';
    }
}
```

## 4.11 Key Points

## Tips

- The Gradle SourceSet's Properties are made to access to the directories and files that make up the SourceSet.
- Java plugin give us a lot of basic functionalities to improves the development process.
- Gradle have a lot of default values, you need to set the custom values that adjust to your project
- Every task have so many properties, that can be useful to your needs but to maintain the article more readable we don't mention it here
- Gradle SourceSet concept, is an excellent tool to build a clean structure into your project and make software's components, atomic pieces that you can manage and assemble.

## 4.12 Download the Eclipse Project

## Download

You can download the full source code of this example here Gradle SourceSet Project

## Chapter 5

### Gradle OSGi Plugin Example: BNDTools Bundle Integration

In this example we will talk about how to integrate OSGi frameworks with Gradle build tool. This work consists in build JAR files and customizing Manifest file through Gradle build Script and Deploying them in a OSGi Container like Apache Felix.

### 5.1 Introduction to Gradle and OSGi Integration

Gradle is an automatic build tool of more use today, so it's almost necessary to integrate the different types of projects with Gradle, to automate the process of build and liberation. In this example we will see how using Gradle can compile, build, install and run a bundle in an OSGi environment. The main goal is to understand Gradle integration with OSGi BND tools.

### 5.1.1 Basic Concepts

There are some basic concepts that we must check before starting the example.

- Gradle: Our tool to build and automate the process.
- OSGi: It's the framework to make Java Modular applications and the environment where to deploy.
- BND Tools: It's a framework or library pack, that makes OSGi development process more friendly and give to us a lot of capabilities to customize out OSGi bundles. OSGi and BND Tools are required each other.
- Gradle-Osgi Plugin: It's a Gradle Plugin developed by Renato Athaydes to make the OSGi integration easier.
- Apache Felix, Eclipse Equinox: Are the main OSGi implementations, are containers to deploy OSGi bundles. Think in OSGi bundles like a war file and Apache Felix like Tomcat container.

I want to make this example so simple, so we start.

### 5.2 What do We Need?

- IDE: Eclipse Luna 4.4, you can download here
- Gradle 2.x or superior, you can download Gradle 2.5 here
- Java JDK 1.7_75 or superior, download here
- BND Tools 2.4, this is a Eclipse Plugin that we can download in Eclipse Marketplace
- Gradle-Osgi Plugin, you can get more detail here

### 5.3 Environment Configuration

To make simpler the example, we assume that you have already installed your Eclipse, JDK, Gradle and environment variables for both tools (JAVA_HOME and GRADLE_HOME).

### How to Install OSGi?

It's the most simple installation ever, you only need to download Eclipse! Eclipse is one the projects that use OSGi for your development and release process, so OSGi, Equinox and Felix frameworks are already installed as Eclipse's plugins.

Next Step, Install BND Tools Eclipse Plugin.

Please download and install from Eclipse Marketplace using the menu: Help > Eclipse Marketplace > type “bndtools”.

![](img/84aa7bc24ae5892800693acb8ed5f008_50_0.png)

Figure 5.1: BND Tools Eclipse Plugin installation

### 5.4 Creating OSGi Project

Create a new OSGi bundle project using File > New > Other > Bndtools > Bndtools OSGi project

![](img/84aa7bc24ae5892800693acb8ed5f008_51_0.png)

Figure 5.2: BND Tools OSGi Project

Then, type a project's name and keep all the other settings as they are, then click next to choose project template, in this case, we use OSGi component development by default.

![](img/84aa7bc24ae5892800693acb8ed5f008_52_0.png)

Figure 5.3: OSGi Project Template

So, when we create the first OSGi project, bnd tools ask to create a cnf project, that will store all OSGi configuration and libraries downloaded from external repositories. Only click next and leave all configurations by default, at the end we have 2 projects cnf (bnd tools configuration) and our Gradle OSGi project.

![](img/84aa7bc24ae5892800693acb8ed5f008_53_0.png)

Figure 5.4: BND Tools CNF Project

Then, define a package for the Bundle Activator and create a new class, we call HelloActivator.java

![](img/84aa7bc24ae5892800693acb8ed5f008_54_0.png)

Figure 5.5: Gradle OSGi BundleProject

### HelloActivator.java

```
package com.javacodegeeks.gradle.osgi;

import org.osgi.framework.BundleActivator;
import org.osgi.framework.BundleContext;

public class HelloActivator implements BundleActivator {
    private BundleContext context;

    public void start(BundleContext context) throws Exception {
        System.out.println("Hello JCG, Welcome to OSGi World!!!");
        this.context = context;
    }

    /*
     * (non-Javadoc)
     * @see
     * org.osgi.framework.BundleActivator#stop(org.osgi.framework.BundleContext)
     */
    public void stop(BundleContext context) throws Exception {
        System.out.println("Goodbye JCG");
        this.context = null;
    }
}
```

### 5.5 Deploying OSGi Project

The last step before injects Gradle is to deploy the Bundle in an OSGi container, in this example we use Apache Felix. To make possible this, we need to configure bnd.bnd file.

Define a version number, choose the Activator that we created before. In the Export Packages please choose the green plus sign, and add the main package that contains the Activator.

![](img/84aa7bc24ae5892800693acb8ed5f008_55_0.png)

Figure 5.6: OSGi Bundle Content

In the Run Tab, we must configure 3 options.

- Core Runtime, establish the OSGi Framework and JDK to execution, for this case choose Apache Felix 4.0.3 and Java 1.7.
- Run Requirements, add all 4 bundles that appears in the caption, project itself (GradleOSGiProject in this case), osgi.cmpn, felix.command and felix.shell.
- In the bottom of the Run tab, add the same bundles at Run Bundles configuration

![](img/84aa7bc24ae5892800693acb8ed5f008_56_0.png)

Figure 5.7: OSGi Run BND Tools

Finally, we can run the project using Run OSGi button in Run tab of bnd.bnd file, so this is the output. We can see the installed bundles typing lb on Apache Felix Gogo Shell, so when we start or stop OSGiGradle Bundle, start and stop Activator's methods are executed.

```
Hello JCG, Welcome to OSGi World!!!
*************************************************
Welcome to Apache Felix Gogo

g! lb
START LEVEL 1
ID|State      |Level|Name
0|Active     |    0|System Bundle (4.4.1)
1|Active     |    1|GradleOSGiProjectIntegration (1.0.0.2015071030549)
2|Active     |    1|Apache Felix Gogo Command (0.14.0)
3|Active     |    1|Apache Felix Gogo Runtime (0.12.1)
4|Active     |    1|Apache Felix Gogo Shell (0.10.0)
g!
```

### 5.6 Gradle Integration

To “Gradlify” the OSGi Project we need to create a Gradle Build script and configure it correctly. So, create a new File in root project, New > File > type name “build.gradle”.

This is the file, so we’ll look in detail each instruction.

```
build.gradle
```
