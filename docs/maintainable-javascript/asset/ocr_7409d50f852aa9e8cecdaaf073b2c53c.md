contains a Java object representing the task. Each attribute has a method for setting its value and a method for getting its value, so setSrc() is used to set the src attribute and setDestfile() is used to set the destfile attribute. Both attributes represent files, so it’s necessary to pass an instance of File instead of the filename. The output file is set to have a .js.gz extension by using the JavaScript replace() method on the filename. The last step is to call perform(), which actually executes the task.

This version of the compress target doesn’t rely on knowing the filename ahead of time and is therefore better suited for general usage.

There is a Builder <gzipall> task that allows you to compress multiple files:

```
<target name="gzipall" compress="">
<gzipall>
    <fileset dir="${build.dir}" includes="**/*.min.js" />
</gzipall>
</target>
```

Using <gzipall>, a gzipped file is created with a .gz appended to the filename.

![](bbox=[0.16, 0.39, 0.23, 0.45])

If you intend to serve the compressed file yourself, you’ll still need to configure the web server to send the Content-Encoding: gzip header so that the browser can use the file correctly.