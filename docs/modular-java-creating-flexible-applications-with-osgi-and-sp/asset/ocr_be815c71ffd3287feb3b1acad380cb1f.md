This is a fairly simple script that simply passes the JAR file as an argument to Java's -jar parameter. From there, the JVM kicks in, loads Pax Runner, and starts running the OSGi framework.

But there's more to it than that. By default Pax Runner reads in its arguments from a file named runner.args in the same directory. So, let's fire up the editor and create the following runner.args file in dist/src/main/etc/bin:

```
--platform=equinox
--repositories=file:../equinox
scan-dir:../lib
```

The first argument, --platform=equinox, tells Pax Runner that we want to use Equinox (instead of its default, Felix). And we tell it, using -repositories=file:../equinox, to retrieve Equinox bundles from the mini-repository that we had the assembly plugin create for us. Finally, scan-dir:../lib tells Pax Runner to scan the lib directory and to install and start all of the bundles it finds there.

# ## Assembling the Distribution

Now that we've defined what the distribution should look like, we're ready to let Maven create it. To do that, we'll need to ask Maven to run the assembly:assembly goal:

```
dist% mvn assembly:assembly
[INFO] Scanning for projects...
...
[INFO]
[INFO] BUILD SUCCESSFUL
...
[INFO] Total time: 36 seconds
[INFO] Finished at: Fri Mar 20 23:00:12 CDT 2009
[INFO] Final Memory: 11M/30M
...
dist%
```

When Maven has finished, there will be a ZIP file in the target directory. You could take that ZIP file and unzip it anywhere you want to install the application. For now, though, let's just unzip it into the target directory to try it:

```
dist% cd target/
target% unzip dude-1.0.0.zip
Archive:  dude-1.0.0.zip
...
dude-1.0.0%
```