# 1.8 Working with Gradle Tasks

In this post we have only worked with the most basic concept tasks, but can we do more than just print some text on the screen?

If we execute the command Gradle tasks, we get the following output:

```
E:\JavaCodeGeeks JCG\Gradle Tutorial>gradle tasks -q
********************************************************
All tasks runnable from root project
********************************************************

Build Setup tasks
***************
init - Initializes a new Gradle build. [incubating]
wrapper - Generates Gradle wrapper files. [incubating]

Help tasks
******
components - Displays the components produced by root project 'Gradle Tutorial'. [ <- incubating]
dependencies - Displays all dependencies declared in root project 'Gradle Tutorial'.
dependencyInsight - Displays the insight into a specific dependency in root project 'Gradle <- Tutorial'.
help - Displays a help message.
projects - Displays the sub-projects of root project 'Gradle Tutorial'.
properties - Displays the properties of root project 'Gradle Tutorial'.
tasks - Displays the tasks runnable from root project 'Gradle Tutorial'.

Other tasks
**********
helloWorld

To see all tasks and more detail, run gradle tasks --all

To see more detail about a task, run gradle help --task
```

Displays the list of tasks that we do, including default tasks and in other tasks that we define. So, Gradle is like an agent that perform tasks to carry out the projects that we model.

# 1.8.1 Default Tasks

Another important concept is the Default Tasks, which are the tasks that run if no task name indicated. Modify the build.gradle script like this:

```
defaultTasks 'beforHelloWorld'

task helloWorld << {
    println 'Welcome to JCG Gradle Tutorial'
}

task beforHelloWorld << {
    println 'Setting the previous configuration...'
}
```

If we run gradle in the console, it will execute the beforHelloWorld task.

```
E:\JavaCodeGeeks JCG\Gradle Tutorial>gradle
:beforHelloWorld
Setting the previous configuration...
```