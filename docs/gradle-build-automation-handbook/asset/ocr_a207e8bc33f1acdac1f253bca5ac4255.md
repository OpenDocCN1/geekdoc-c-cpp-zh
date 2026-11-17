# Chapter 8

# Gradle War Plugin (& Tomcat) Example

In this example, we will learn how to package a WAR File and how to deploy it on Tomcat server, using Gradle War Plugin and Gradle Tomcat Plugin.

# 8.1 Introduction to Gradle War Plugin

This is a basic Gradle plugin that allows packaging web applications in WAR files. This plugin adds a war task for us that we can invoke instead of creating a war task ourselves. Basically, it's a copy file task, that maintains the project's structure on WAR file, but it follows some configurations.

+   - src/main/java default directory where java source files are. We can customize this with sourcesets.
+   - src/main/webapp default web sources directory for the content of the WAR file. We can change the value with the webAppDirName property.
+   - Adds 2 dependency configurations, providedCompile and providedRuntime, any dependencies added to these configurations are not packaged in WAR file, so are not copied to the WEB-INF/lib directory. Typically libraries declared in these dependency configurations reside on the container.

# 8.2 What we need to start?

+   - As IDE: Eclipse Luna 4.4
+   - Java JDK 1.7
+   - Gradle 2.3 or higher, already installed and configured.

But the main idea is to edit a build.gradle script and you can do this with only a plain text editor, also you should have a java web project ready to work on it.

# 8.3 Environment Configuration

Please set your Gradle environment variables and install the Gradle plugin on your IDE. To avoid to be repetitive, visit this previous posts that show how to configure your Gradle Environment. Gradle Hello World Tutorial