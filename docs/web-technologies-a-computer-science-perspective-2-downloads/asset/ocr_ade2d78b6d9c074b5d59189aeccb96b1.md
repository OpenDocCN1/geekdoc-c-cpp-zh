+   - Add a line to the file $JWSDP_HOME/jwsdp-shared/bin/launcher.xml (only needed if using secure communication with the Tomcat web server).
+   - Add a line to the file $JWSDP_HOME/jwsdp-shared/bin/setenv.sh (only needed on certain Linux systems).
+   - Include an option on the java command line (only needed if you do not have write access to the Java installation directory and are running certain programs).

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

In order to compile Java servlets from the command line (as we do in Chapter 6), you will need to add the JWSDP’s servlet-api.jar file to the CLASSPATH environment variable. This JAR file is found in the common/lib subdirectory under your JWSDP