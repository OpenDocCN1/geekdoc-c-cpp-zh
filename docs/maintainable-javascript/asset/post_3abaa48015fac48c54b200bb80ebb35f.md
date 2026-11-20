
```
<project name="yourapp" default="build.dev">
<!-- omitted for clarity -->
<!-- main builds -->
<target name="build.release" depends="build.int,bake">
</target>
</project>
```

The **build.release** target simply runs an integration build and then bakes the files. You might also want the release build to handle deploying of files to a server. In the case of JavaScript, this is typically done as part of a larger deployment build process for the web application or project rather than as part of the release build. However, you can certainly include a task to upload files to a server or perform other distribution tasks.

![](img/b5952fb0eafff982c42c2013b569fa4e_198_0.png)

Another option for the release build is to simply take the output from the integration build and bake it before deployment. Doing so can save time and, assuming there were no errors in the integration build, ensure that you're deploying the exact same code that was tested. Once again, this choice is very project-specific, so be sure to discuss it with your team.

## Using a CI System

Just using a build system is a good first step in creating a maintainable project. The next step is to integrate your build system into a CI system. CI systems run builds automatically based on certain actions or regular intervals. For instance, you might run a build once an hour to get all of the latest checked-in files deployed to an integration environment. If that fails, it may send emails to the developers asking them to fix any issues. Having a CI system is an important part of any good software project. Fortunately, there are some excellent free resources for CI.

## Jenkins

Jenkins is one of the most widely used CI systems. It is a Java-based web application that is designed for managing multiple builds. It integrates with several source control repositories by default and can support almost any others through an extensive plugin library. Jenkins works natively with Ant as well as shell scripts, meaning that you can reuse any existing build scripts with Jenkins.

Setting up Jenkins is quite easy; just download the latest WAR file and start it:

```
java -jar jenkins.war
```

Jenkins starts up a web server accessible at http://localhost:8080/. Navigate to that location in your web browser, and you're ready to start creating build jobs.

A job is a collection of build steps to execute. Click the “New Job” link to create your first job. The next page asks you to select which type of job you’d like to create. If you’re just using Ant for your build system, then select “Build a free-style software project.” After creating the new job, you’ll be taken to a configuration page.

There are some basic options on the configuration page, but the really interesting parts start lower on the page, with the section called “Build Triggers.” This is where you decide how frequently the build should run. It can be triggered after another build finishes, on a timed schedule, or based on check-ins to source control. For your primary integration build, you’ll probably want to kick off the build based on check-ins, so the last option works well. “Poll SCM” means that Jenkins will poll your source control system (as specified in the previous section). The poll format is the same as setting up a cron job on a Linux system, so @hourly works for checking source control each hour (see Figure 20-1).

![](img/b5952fb0eafff982c42c2013b569fa4e_199_0.png)

Figure 20-1. Jenkins build triggers

Next, you set up the job to execute one or more Ant targets. To do so, click the “Add Build Step” button to display a drop-down menu of options. Select “Invoke Ant.” A new build step appears in the page asking you to specify the Ant targets to execute (see Figure 20-2).

If you’re using Jenkins with source control, it will automatically find the build.xml file in your root directory, so you need specify only the Ant target name. If you’re setting up the integration build, for example, then enter build.int into the textbox as in Figure 20-3.

If you’re not using a build.xml file in the project root, or not using Jenkins with source control, then click on the “Advanced” button and you can specify the path to your build.xml file manually.

![](img/b5952fb0eafff982c42c2013b569fa4e_200_0.png)

![](img/b5952fb0eafff982c42c2013b569fa4e_200_1.png)

After that, you can specify to send an email when the build fails. Jenkins allows you to specify the email address that should always be used for this notification, as well as for sending emails to the committers who broke the build (using source control to retrieve the email address). It's a good idea to always send an email when the build didn't succeed (see Figure 20-4).

Once you're done setting up email notifications, click "Save" at the bottom of the page to save the build job. Your build job will now execute once an hour; however, you can manually run the build at any time by going to Jenkins and clicking the "Build Now" link.

This is just a brief introduction to Jenkins and the power of continuous integration. There are many, many more things you can do with Jenkins, such as tracking the results of unit tests, publishing build logs, setting up dependent builds, and more. The Jenkins website is a great resource for learning more about the various options available.

![](img/b5952fb0eafff982c42c2013b569fa4e_201_0.png)

Figure 20-4. Configuring email notifications

## Other CI Systems

CI is a popular area for research, so new solutions are coming out all the time. Here are some other free CI systems you may want to consider:

- **Continuum** An Apache project for CI designed to work with Ant and Maven. It is available at http://continuum.apache.org.
- **BuildBot** A Python-based build system targeted at engineers. It is available at http://trac.buildbot.net.
- **Cruise Control** Another Java-based build system that works as a web application. Ruby and .NET ports also exist. It is available at http://cruisecontrol.sourceforge.net.
- **Gradle** Uses a Groovy-based language on top of Ant and Maven for CI. A little bit difficult for nonprogrammers to work with. It is available at http://www.gradle.org.

## JavaScript Style Guide

Programming language style guides are important for the long-term maintainability of software. This guide is based on the Code Conventions for the Java Programming Language and Douglas Crockford's Code Conventions for the JavaScript Programming Language. Modifications have been made due to my personal experience and preferences.

### Indentation

Each indentation level is made up of four spaces. Do not use tabs.

```
// Good
if (true) {
    doSomething();
}
```

### Line Length

Each line should be no longer than 80 characters. If a line goes longer than 80 characters, it should be wrapped after an operator (comma, plus, etc.). The following line should be indented two levels (eight characters).

```
// Good
doSomething(argument1, argument2, argument3, argument4,
    argument5);

// Bad: Following line only indented four spaces
doSomething(argument1, argument2, argument3, argument4,
argument5);

// Bad: Breaking before operator
doSomething(argument1, argument2, argument3, argument4
    , argument5);
```

## Primitive Literals

Strings should always use double quotes (never single quotes) and should always appear on a single line. Never use a slash to create a new line in a string.

```
// Good
var name = "Nicholas";

// Bad: Single quotes
var name = 'Nicholas';

// Bad: Wrapping to second line
var longString = "Here's the story, of a man \
named Brady.";
```

Numbers should be written as decimal integers, e-notation integers, hexadecimal integers, or floating-point decimals with at least one digit before and one digit after the decimal point. Never use octal literals.

```
// Good
var count = 10;

// Good
var price = 10.0;
var price = 10.00;

// Good
var num = 0xA2;

// Good
var num = 1e23;

// Bad: Hanging decimal point
var price = 10.;

// Bad: Leading decimal point
var price = .1;

// Bad: Octal (base 8) is deprecated
var num = 010;
```

The special value null should be used only in the following situations:

- To initialize a variable that may later be assigned an object value
- To compare against an initialized variable that may or may not have an object value
- To pass into a function where an object is expected
- To return from a function where an object is expected

Examples:

```
// Good
var person = null;

// Good
```
