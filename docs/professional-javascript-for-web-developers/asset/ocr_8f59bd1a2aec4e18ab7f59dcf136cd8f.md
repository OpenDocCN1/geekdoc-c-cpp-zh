Keep in mind that separating your code into multiple files is for maintainability and not for deployment. For deployment, you'll want to combine the source files into one or more rollup files. It's recommended that web applications use the smallest number of JavaScript files possible, because HTTP requests are some of the main performance bottlenecks on the Web. Keep in mind that including a JavaScript file via the `<script>` tag is a blocking operation that stops all other downloads while the code is downloaded and executed. Therefore, try to logically group JavaScript code into deployment files.

Once you've organized your file and directory structure, and determined what should be in your deployment files, you'll want to create a build system. The Ant build tool (http://ant.apache.org) was created to automate Java build processes but has gained popularity with web application developers because of its ease of use and coverage by software engineers, such as Julien Lecomte, who have written tutorials explaining how to use Ant for JavaScript and CSS build automation (Lecomte's article can be found at www.julienlecomte.net/blog/2007/09/16/).

Ant is ideal for a JavaScript build system because of its simple file-manipulation capabilities. For example, you can easily get a list of all files in a directory and then combine them into a single file, as shown here:

![](bbox=[0.05, 0.43, 0.1, 0.48])

```
```xml
<project name="JavaScript Project" default="js.concatenate">
<!-- the directory to output to -->
<property name="build.dir" value="*" />
<!-- the directory containing the source files -->
<property name="src.dir" value="*/dev/src" />
<!-- target to concatenate all JS files -->
<!-- Credit: Julien Lecomte, http://www.julienlecomte.net/blog/2007/09/16/ -->
<target name="js.concatenate">
    <concat destfile="${build.dir}/output.js">
        <filelist dir="${src.dir}" files="a.js, b.js" />
        <fileset dir="${src.dir}/js" includes="*.js" excludes="a.js, b.js" />
    </concat>
</target>
</project>
```
```

SampleAntDir/build.xml

This build.xml file defines two properties: a build directory into which the final file should be output and a source directory where the JavaScript source files exist. The target js.concatenate uses the <concat> element to specify a list of files that should be concatenated and the location where the resulting file should be output. The <filelist> element is used to indicate that the files a.js and b.js should be first in the concatenated file, and the <fileset> element indicates that all of the other files in the directory, with the exception of a.js and b.js, should be added afterwards. The resulting file will be output to /js/output.js.