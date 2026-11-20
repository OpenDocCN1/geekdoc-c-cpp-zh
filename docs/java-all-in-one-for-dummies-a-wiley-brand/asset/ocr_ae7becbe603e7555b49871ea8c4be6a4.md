# # Chapter 1: Creating Applets

# ## In This Chapter

+   - Looking at applets
+   - Creating an applet
+   - Creating HTML to display applets
+   - Testing applets with the applet viewer

An applet is not a small piece of fruit. Rather, it’s a Java application that’s designed to run in a browser window on an Internet user’s computer. When an Internet user visits a web page that contains an applet, the Java applet class is downloaded to the user’s computer and run there. The applet takes over a portion of the page and, within that space, can do anything it wants.

Applets are Swing applications — at least, in most cases. As a result, everything that’s covered in Book VI applies to applets.

In this chapter, you create applets that include Swing components. Then you add an applet to a web page so that anyone who views the page can use it.

# ## Understanding Applets

An applet is similar to a Swing application, with several crucial differences:

+   - Instead of extending the `JFrame` class, applets extend the `JApplet` class. Both `JFrame` and `JApplet` provide a space for your Swing application to operate in:
+     - With `JFrame`, that space is a window that’s managed by the host operating system’s windowing system.
+     - With `JApplet`, the space is a rectangular area of a web page that’s managed by a web browser.
+   - Standalone Swing applications are started when the Java Virtual Machine (JVM) calls the static `main` method. Thus a Swing application typically starts by creating an instance of the class that extends `JFrame`. By contrast, the browser automatically creates an instance of the class that extends `JApplet` when the applet is started, so applets don’t have a static `main` method. Instead, a method named `init` is called to get the applet started. As a result, the `init` method is where you put the code that you’d put in the constructor for a class that extends `JFrame`.