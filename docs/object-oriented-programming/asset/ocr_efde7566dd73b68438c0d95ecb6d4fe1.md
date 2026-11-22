![](bbox=[0.306, 0.146, 0.752, 0.353])

# Figure 15: Displaying An Applet in the Windows Internet Explorer

In Figure 15, the text message (Hello from Java!) of the HelloApplet applet is shown in a Web page.

> > If an applet does not work in your Web browser that means the Web browser does not support the current version of Java.

Let's learn how to initialize and terminate an applet in the next subsection.

# Initializing and Terminating an Applet

Initialization and termination of an applet is controlled by a set of methods. When an applet is loaded in the memory, it is initialized with some resources, such as variables used in the init() method and when an applet terminates, all the resources occupied by this applet are destroyed. When an applet starts running, AWT calls the following methods in the same sequence:

+   1. init()
+   2. start()

When an applet is terminated, AWT calls the following methods in the same sequence:

+   1. stop()
+   2. destroy()

The preceding methods can be overridden by a user to customize them as per the requirement. The following code snippet shows a skeletal implementation of the methods listed previously:

```
```java
import java.applet.Applet;
import java.awt.*;
/* <APPLET
CODE=applet1.class
WIDTH=200
HEIGHT=200 >
</APPLET> */
public class applet1 extends Applet {
public void init() { setBackground(Color.white); }
```
```