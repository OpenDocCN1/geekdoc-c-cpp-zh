Here is an example:

```
java -jar rhino-1.6R7.jar jslint.js a.js b.js c.js
```

If there are any syntax issues or potential errors in the given files, a report is output with the errors and warnings. If there are no issues, then the code completes without displaying any messages.

You can run JSLint as part of your build process using Ant with a target such as this:

```
<target name="js-verify">
    <apply executable="java" parallel="false*>
    <fileset dir="${build.dir}" includes="output.js"/>
    <arg line="-jar" />
    <arg path="${rhino.jar}" />
    <arg path="${jslint.js}" />
    <srcfile/>
</apply>
</target>
```

SampleAntDir/build.xml

This target assumes that the location of the Rhino jar file is specified in a property called rhino.jar, and the location of the JSLint Rhino file is specified as a property called jslint.js. The output .js file is passed into JSLint to be verified and will output any issues that it finds.

Adding code validation to your development cycle helps to avoid errors down the road. It's recommended that developers add some type of code validation to the build process as a way of identifying potential issues before they become errors.

> A list of JavaScript code validators can be found in Appendix D.

# Compression

When talking about JavaScript file compression, you're really talking about two things: code size and wire weight. Code size refers to the number of bytes that need to be parsed by the browser, and wire weight refers to the number of bytes that are actually transmitted from the server to the browser. In the early days of web development, these two numbers were almost always identical, because source files were transmitted, unchanged, from server to client. In today's Web, however, the two are rarely equal and realistically should never be.

# File Compression

Because JavaScript isn't compiled into byte code and is actually transmitted as source code, the code files often contain additional information and formatting that isn't necessary for browser execution. Comments, extra white space, and long variable or function names improve readability for developers