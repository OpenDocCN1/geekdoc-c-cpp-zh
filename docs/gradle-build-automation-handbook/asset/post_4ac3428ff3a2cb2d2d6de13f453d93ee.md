
![](img/84aa7bc24ae5892800693acb8ed5f008_26_0.png)

Figure 3.1: Gradle Environment Variable Setting

### 3.3.2 Eclipse Gradle & GWT Plugins

In the Eclipse Marketplace just type: Eclipse Integration and install the plugin that matches with your Eclipse version (for this example 4.4).

## Eclipse Marketplace

Select solutions to install. Press Finish to proceed with installation. Press the information button to see a detailed overview and a link to more information.

## Gradle Integration for Eclipse (4.4) 3.6.4.RELEASE

The Eclipse-Integration-Gradle project brings you developer tooling for Gradle into Eclipse. It comes with the Spring Dashboard as an optional component, which... more info

by Pivotal, EPL gradle [star] 5 Installs: 31.3K (5,524 last month)

## Gradle Integration for Eclipse (3.7 - 4.3) 3.6.3.RELEASE

The Eclipse-Integration-Gradle project brings you developer tooling for Gradle into Eclipse. It comes with Spring UAA (User Agent Analysis), an optional component... more info

by Pivotal, EPL gradle [star] 17 Installs: 63.3K (845 last month)

## Marketplaces

Figure 3.2: Gradle Eclipse Plugin

To install the GWT Plugin you have to go Help > Install New Software, then add this site https://dl.google.com/eclipse/plugin/4.4

![](img/84aa7bc24ae5892800693acb8ed5f008_28_0.png)

Figure 3.3: GWT Plugin Installation

Please unmark the selected checkbox to avoid problems.

### 3.3.3 Install and Configure GWT SDK

Finally, download GWT 2.7 distribution and unzip in some directory, then set as the default GWT SDK in Eclipse. Go to the Menu, Window > Preferences > Google > Web Toolkit, then add your GWT specifying the unzip location

![](img/84aa7bc24ae5892800693acb8ed5f008_29_0.png)

Figure 3.4: GWT SDK Eclipse Setting

With these steps, we are done with the integration between Gradle and GWT.

## 3.4 Creating GWT Project

To start, we need to have already installed the GWT plugin in Eclipse. Then, using the Eclipse Wizard we will create a Google Web Application Project

![](img/84aa7bc24ae5892800693acb8ed5f008_30_0.png)

Figure 3.5: GWT Gradle Project Wizard

In this step is necessary to uncheck the Google App Engine checkbox because we don't need to publish this example in the Google repositories and to verify that the sample code generation is checked. After that, we have a valid GWT project to build and run with Gradle.

But first, we need to test that the project runs on Super Dev Mode.

### What is GWT Super Dev Mode?

To run a GWT Application on a Web Explorer, we need to install a gwt plugin for older versions like Firefox 24 or Chrome 21, but if we use this upgraded mode, we can run a GWT application without the annoying plugin. Be aware that the Super Dev Mode is only available for GWT 2.5+

![](img/84aa7bc24ae5892800693acb8ed5f008_31_0.png)

Figure 3.6: GWT Running Super Dev Mode

Then, make a right click on your GWT project > Run As > GWT Super Dev Mode.

Even if you want to run as a classic mode, you can do that only if you have the GWT Plugin installed in your web browser. The main goal here is to test that the GWT Project runs correctly.

## 3.5 Setting Gradle in GWT Project

To continue, we have to create the main file, Gradle Build Script, so make a new File called build.gradle in the root of the project.

![](img/84aa7bc24ae5892800693acb8ed5f008_31_1.png)

Figure 3.7: Gradle Build File

Until this step, we have only set the workspace, GWT Project and created a build.gradle file. Next, we see how to develop step by step our Gradle Build Script to make it work.

## 3.6 GWT Gradle Build Script (Step by step)

build.gradle

```
apply plugin: 'war'
apply plugin: 'java'
apply plugin: 'gwt'
apply plugin: 'eclipse'
apply plugin: 'jetty'

//Java version compatibility to use when compiling Java source.
sourceCompatibility = 1.7
//Java version to generate classes for.
targetCompatibility = 1.7

//Script Version
version = '1.0'

buildscript {
    repositories {
        jcenter() //repository where to fetch gwt gradle plugin
    }
    dependencies {
        classpath 'de.richsource.gradle.plugins:gwt-gradle-plugin:0.6'
    }
}

// central repository to load the GWT library
repositories {
    mavenCentral()
}

compileJava {
    //enable incremental compilation
    options.incremental = true
}

gwt {
    gwtVersion='2.7.0'
    modules 'com.javacodegeeks.gradle.gwt.integration.build.GradleGWTIntegrationExampleJGWT'

    sourceSets {
        main {
            java {
                srcDir 'src'
            }
        }
    }

    logLevel = 'ERROR'

    minHeapSize = "512M";
    maxHeapSize = "1024M";

    superDev {
        noPrecompile=true
    }

    // The following is only needed if you don't use the Google Plugin for Eclipse.
    eclipse{
        addGwtContainer=false // Default set to true
    }
}

//Specify the deployment Port
jettyRunWar.httpPort = 8089
}
task jettyDraftWar(type: JettyRunWar) {
    dependsOn draftWar
    dependsOn.remove('war')
    webApp=draftWar.archivePath
}
```

### 3.6.1 Plugins and Dependencies

The first step is apply the plugins and set GWT Project dependencies to provide all the necessary libs and tasks to make the Build and Deployment.

- apply plugin:'war', basic plugin that adds assembling war tasks; it provides the main task War, that assembles the file itself.
- apply plugin:'java', is the basis from other plugins and provides the capabilities to build and test the projects.
- apply plugin:'gwt', this plugin is provided by the declared dependency in line 19. This plugin facilitates the assembly process of gwt-war, if we don't use them, we would have to do the process of making directories, copy files, compile java files, etc.
- apply plugin:'eclipse', this plugin provides configuration tasks to the eclipse project, is useful if you want to do a full synchronization between the Gradle generated files and the Eclipse Project.
- apply plugin:'jetty', with this plugin we can deploy the war directly with no need run configuration in Eclipse.

The BuildScript block, this concept is used to define the external dependencies that are available to the classloader during the execution of Gradle build script. In the declaration of dependencies only be used the method classpath, and you can't use the configurations compile, runtime,testCompile, etc. because this block is just to declare external libraries references available to the classpath, if you need to provide any configuration like compile or runtime you need to do outside of BuildScript block.

The repositories block (line 23), indicates where Gradle looks for any required dependency, in this case in the Maven central repository. For this example get gwt libraries and automatically fetch gwt dependencies; while the script is executing some lines like these appear in the console.

```
Download https://jcenter.bintray.com/de/richsource/gradle/plugins/gwt-gradle-plugin/0.6/gwt-gradle-plugin-0.6.pom
Download https://jcenter.bintray.com/de/richsource/gradle/plugins/gwt-gradle-plugin/0.6/gwt-gradle-plugin-0.6.jar
Download https://repo.maven.org/maven2/com/google/gwt/gwt-codeserver/2.7.0/gwt-codeserver-2.7.0.pom
Download https://repo.maven.org/maven2/com/google/gwt/gwt-codeserver/2.7.0/gwt-codeserver-2.7.0.jar
```

### 3.6.2 Gradle GWT Integration (Building and assembling)

The Main goal of this post is to understand how to integrate Gradle with GWT, and in this part is the key.

In the line 27 set the incremental compilation of java files, why do use this? If your GWT project is so large, indicates to Gradle exactly which input files were out of date compared to a previous execution and only compile those files, improving the compile performance.

The GWT task defined in line 32, is the main method of the build script, in here we need to define the GWT version that we are using, for this example is 2.7.0 distribution. In line 35, we need to set the name of the GWT Module, how we find them? It is simple
