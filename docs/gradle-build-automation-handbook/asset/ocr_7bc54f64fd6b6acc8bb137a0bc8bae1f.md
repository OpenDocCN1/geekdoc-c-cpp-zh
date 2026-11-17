# build.gradle

```
task helloWorld << {
    println 'Welcome to JCG Gradle Tutorial'
}
```

To execute the build script, go to the directory where you saved the file and execute the task, running this command:

gradle helloWorld, this will be the output.

```
E:\JavaCodeGeeks JCG\Gradle Tutorial>gradle helloWorld
:helloWorld
Welcome to JCG Gradle Tutorial
BUILD SUCCESSFUL
Total time: 1.838 secs
```

# 1.6 Gradle JVM Options

As any Java based tool, Gradle can set JVM Options to manage the memory space and another stuff. We can use the environment variables GRADLE_OPTS or JAVA_OPTS, this configuration prevents an OutOfMemoryError setting stable values. For example, we can set the maximum memory allocation pool adding the value ~Xmx512m in the GRADLE_OPTS variable.

# 1.7 Gradle Basic Concepts

In Gradle we have 2 top concepts, that are Projects and Tasks. Any Gradle script is made up of one or more projects, and every project is made up of one or more tasks.

+   - A Gradle project is any goal what we want to do with Gradle, assemble a JAR, compile a Java project, run Unit tests, deploy an application.

+   - A Gradle task is the minimum unit of work, represents an atomic piece of work. The main goal is define some tasks to accomplish a Project.

In our first basic task helloWorld we can see what happens:

+   - When you execute the Gradle helloWorld, Gradle will look up a task with that name in the default build script build.gradle. If Gradle finds the task, it executes the code with the Groovy engine .

+   - Every line of code (LOC) between the braces composes the task

+   - The double << , is the shorthand to define a Gradle task, the longhand is thus:

```
task helloWorld {
    doLast {
        println 'Welcome to JCG Gradle Tutorial'
    }
}
```

Yes, the double << is the short form to define the doLast task's block. We suggest you to use the shorthand way.

Gradle has basic commands that help us to write a more readable and clean code or scripts. Every command have to the shorthand and longhand way to run them.

+   - --help or -h : Prints out the helper messages.

+   - --info or -i : Set the logger level to INFO, this level prints a high level of information.