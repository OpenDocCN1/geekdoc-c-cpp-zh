
Linux: The installation directory will normally be something like /home/username/jwsdp-1.3, where username is your log-in name.

- If your connection requires proxy information (as provided by your instructor or systems administrator), specify it in this window. If not, leave this screen blank. Click the Next button to continue.

- Select the “Typical”—with bundled Tomcat” radio button and click the Next button to continue.

- You must create a Tomcat user. It is not advisable to use your user account password, as it is human readable in a file in the installation directory. It is acceptable to use the same username. Type in a username in the upper box. Enter a password in the middle, and confirm the password in the bottom. Click the Next button to continue.

- Click the Next button to continue past the confirmation screen, and wait while JWSDP installs.

- Click the Next button to continue past the successful installation screen.

- If you have write access to the directory where Java is installed, follow the instructions on this screen beginning with “Alternatively” to create a directory named endorsed in the specified location (within your Java installation directory), and then to copy files from the directory named at the bottom of the screen to this new directory. (If you do not have write access to the Java directory, see the instructions in the next subsection.) Click the “Next” button to continue.

- Click the Finish button to exit the installer.

## A.4.2 Postinstallation Tasks

You should carefully follow the instructions in this section before attempting to run any of the textbook examples that use the JWSDP-installed software. I’ll first give a quick summary of the tasks and then provide details on how and why to perform each task.

First, a word on notation. Many of the instructions include the string $JWSDP_HOME.

This should be replaced with the path to the directory in which you installed JWSDP 1.3, which is typically something like C:\jwsdp-1.3 on Windows or /home/username/jwsdp-1.3 on Linux. Or, in Linux, if you define an environment variable named JWSDP_HOME with the appropriate directory as its value, then you should be able to follow these instructions exactly as they appear.

In a nutshell, the tasks are:

- Ensure that the following are included in your CLASSPATH environment variable (as noted earlier, change forward slashes to backslashes for Windows):

```
. (the current-directory symbol)
$JWSDP_HOME/common/lib/servlet-api.jar
$JWSDP_HOME/jaxrpc-1.1/bin/jaxrpc-impl.jar
```

- Ensure that $JWSDP_HOME/jaxrpc/bin (or its Windows equivalent) is included in your PATH environment variable.

- Add a line to the file $JWSDP_HOME/jwsdp-shared/bin/launcher.xml (only needed if using secure communication with the Tomcat web server).

- Add a line to the file $JWSDP_HOME/jwsdp-shared/bin/setenv.sh (only needed on certain Linux systems).

- Include an option on the java command line (only needed if you do not have write access to the Java installation directory and are running certain programs).

Now for the detailed instructions. Before compiling or running any Java programs, if your CLASSPATH environment variable does not already contain . (the current-directory symbol), add this symbol to the CLASSPATH variable, separating it from other entries in CLASSPATH with the separating character appropriate for your system, as described in Section A.1.2. This is important because many of the textbook's example Java classes rely on other classes located in the same directory as the examples.

Chapter 1 explains how to access the Tomcat web server distributed with JWSDP 1.3 using encrypted (secure) communication. There is a small bug in the so-called “launcher” for JWSDP 1.3, which is the software that sets up the CLASSPATH environment variable and system properties before actually starting Tomcat 5.0. If this bug is not patched, then Mozilla 1.4 (and possibly other browsers) will not be able to access Tomcat 5.0 securely. This bug can be patched as follows. You must add one line to the file launcher.xml, which is located in the jwsdp-shared/bin subdirectory under $JWSDP_HOME (which again is shorthand for the name of the directory in which you installed JWSDP). Specifically, following the line

```
<pathelement location="${JAVA_HOME}/jre/lib/ext/jaccess.jar" />
```

add the lines

```
<pathelement location="${JAVA_HOME}/jre/lib/ext/sunjce_provider.jar" />
```

In addition, I noticed intermittent problems when securely accessing Tomcat running on a Linux system: sometimes pages load, sometimes they do not (and exceptions are then thrown). This problem, which only seems to affect certain Linux versions (such as Red Hat 9.0), can be avoided by setting the LD_KERNEL_ASSUME environment variable to a value of 2.2.5 before starting Tomcat. You can either do this at the command line each time before you run Tomcat, or you can add the line

```
LD_KERNEL_ASSUME="2.2.5"
```

to the end of the file $JWSDP_HOME/jwsdp-shared/bin/setenv.sh. This will cause the environment variable to be set automatically before Tomcat is started. It may also clear up similar problems with other software running on your Linux system.

In order to compile Java servlets from the command line (as we do in Chapter 6), you will need to add the JWSDP’s servlet-api.jar file to the CLASSPATH environment variable. This JAR file is found in the common/lib subdirectory under your JWSDP installation directory. For example, if you installed JWSDP in the typical default location on a Windows system, then you should add c:\jwsdp-1.3\common\lib\servlet-api.jar to your CLASSPATH variable.

If you do not have write access to the Java directory, then when you run Java programs from the command line that use the Java API for XML Processing (JAXP)—such as several of the examples in Chapter 7—you need to include the following argument to the java command:

```
-Djava.endorsed.dirs=%JWSDP_HOME%\jaxp/lib/endorsed
```

where again %JWSDP_HOME% must be replaced with the name of the directory in which you installed JWSDP (and you would normally replace the forward slashes with backslashes on a Windows system).

In order to compile Java programs using JAX-RPC (Chapter 9), you also need to add the jaxrpc-impl.jar file from the jaxrpc/lib subdirectory of your JWSDP installation to CLASSPATH. You should also add the jaxrpc/bin subdirectory of the JWSDP installation directory to your PATH environment variable. This facilitates running some of the command-line utilities used in Chapter 9.

## A.4.3 Running the Tomcat Server

The JWSDP installs both Java APIs that can be invoked by Java software you write and a web server called Tomcat. You must start the Tomcat web server before you can access it from a web browser, and it is good practice to stop the server when you are not using it. This section explains how to start and stop Tomcat and how to access it from a browser.

### Windows XP

Starting Tomcat: Click on Start/All Programs/Java(TM) Web Services Developer Pack 1.3/Start Tomcat.

Stopping Tomcat: As with starting, but select Stop Tomcat from the final menu. Wait several seconds before restarting the server.

### Linux

Assuming you have installed JWSDP 1.3 in the default location, at a command prompt enter

```
/jwsdp-1.3/bin/catalina.sh start
```

If you add $JWSDP_HOME/bin to your PATH environment variable, then this command can be shortened to

```
catalina.sh start
```

The server can be stopped with the command

```
/jwsdp-1.3/bin/catalina.sh stop
```

or the equivalent shortened version if the JWSDP bin directory is added to your PATH variable.

### Testing Your Tomcat Server

The Tomcat server can take well over a minute to start, depending on the speed of your computer and the number of sample web applications (see below). The file launcher_server.log in the logs subdirectory of your JWSDP installation directory will include a line such as

INFO: Server startup in 41594 ms

when the server initialization is complete.

You can then browse to your server to verify that it is operating. By default, the Tomcat server accepts connections from browsers at port 8080 rather than the standard port 80. This means that you need to include a port number when you browse to your server. For example, if you are running a browser on the same machine running the Tomcat server, you can browse to

http://localhost:8080

and you should see a JWSDP welcome page. If you are browsing from a machine other than the one running the server, enter the machine name or IP address in place of localhost.

By default, JWSDP includes many sample web applications which are loaded when you start Tomcat. The server will start faster if you undeploy these applications following the instructions in Section 8.3.2. You should not undeploy the applications with paths /, /admin, and /manager; all other applications can be undeployed.
