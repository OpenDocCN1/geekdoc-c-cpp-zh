```
</>
<arg path="core/core.js" />
</apply>
</target>
```

Although this approach works, you should really run JSHint on a collection of JavaScript files rather than on a single one. The `apply` task makes this step easy by allowing you to specify a `<fileset>` and then include it in a particular spot on the command line by using the `<srcfile>` element. For example, the following target validates all JavaScript files in the source directory:

```
<target name="validate">
    <apply executable="java">
        <fileset dir="${src.dir}" includes="**/*.js" />
        <arg line="-jar" />
        <arg path="js.jar" />
        <arg path="${jslint.js}" />
        <arg />
        <arg line="curly=true,forin=true,latedef=true,noempty=true,undef=true,rhino=false" />
        <srcfile/>
    </apply>
</target>
```

This Ant target now executes JSHint on every file specified by the `<fileset>` element. You can run the target via:

+   ant validate

# Improving the Target

Although the validate target works well, there are some improvements that can be made. First, the current version runs JSHint once on each file. So if there are three JavaScript files, it's the equivalent of running this:

+   java -jar js.jar jshint.js curly=true,noempty=true first.js
+   java -jar js.jar jshint.js curly=true,noempty=true second.js
+   java -jar js.jar jshint.js curly=true,noempty=true third.js

There is some overhead when running Java, specifically the creation and destruction of the Java Virtual Machine (JVM). This task adds a significant amount of time to the target.

The JSHint command-line script actually accepts multiple files, so it's perfectly capable of using one JVM to check every file. Fortunately, the `<apply>` task makes it easy to pass in all of the filenames. You just need to set the `parallel` attribute to `true`.

```
<target name="validate">
    <apply executable="java" parallel="true">
        <fileset dir="${src.dir}" includes="**/*.js" />
        <arg line="-jar" />
        <arg path="js.jar" />
        <arg path="${jslint.js}" />
```