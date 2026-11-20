# # Planning the Build

To put the build system pieces together in the correct order, it helps to think about your development process and the different build types you'll need. It's very rare for a project to have a single build type and much more common for there to be at least three:

# *Development*

A development build is run by developers as they are working. This build should be as fast as possible so as not to interrupt developer productivity. Generally speaking, you want to prevent accidental errors and get the code into good testing shape so that developers can load it into the browser for hands-on testing. This build should take no more than 15 seconds, so you need to choose what you're doing carefully. If you're working on a web application, you may want to have a separate JavaScript development build that can be run independently of the overall web application build. This is also typically the default build.

# *Integration*

An automated build that is run on a regular schedule. These are sometimes run for each commit, but on large projects, they tend to be run on intervals for a few minutes. The integration build is responsible for finding problems in the entire system. Because it's automated, this build can take longer to complete but must be as thorough as possible. In some cases, the integration build is the last line of defense before pushing changes to production.

# *Release*

An on-demand build that is run only prior to a production push. This build's job is mostly to get the code into its final form so that it can be deployed. In theory, if the integration build did its job, then the release build shouldn't have errors. In practice, that's not always the case. The release build may be responsible for a few more tasks that could also cause errors before deployment.

Of course, your project have many more build types depending on your development process.

Your build.xml should always start out looking like this:

```
<project name="yourapp" default="build.dev">
  <!-- import properties -->
  <loadproperties srcfile="yourapp.properties" />

  <!--- define or import utility targets here -->

  <!--- initialization and cleanup -->
  <target name="init">
    <mkdir dir="${build.dir}"/>
  </target>
</project>
```