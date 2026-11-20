form security model, visit download.oracle.com/javase/6/docs/technotes/guides/security/.

# ## 23.7 Java Web Start and the Java Network Launch Protocol (JNLP)

Java Web Start is a framework for running downloaded applets and applications outside the browser. Typically, such programs are stored on a web server for access via the Internet, but they can also be stored on an organization's network for internal distribution, or even on CDs, DVDs, or other media. As you'll learn in Chapter 24, Java Web Start enables you to ask the user if a downloaded program can have access to the resources of the user's computer.

# ### Java Web Start Features

Some key Java Web Start features include:

+   - **Desktop integration:** Users can launch robust applets and applications by clicking a hyperlink in a web page, and can quickly and easily install the programs on their computers. Java Web Start can be configured to ask the user if a desktop icon should be created so the user can launch the program directly from the desktop. Downloaded programs can also have an "offline mode" for execution when the computer is not connected to the Internet.
+   - **Automatic updating:** When you execute a program via Java Web Start, the program is downloaded and cached (stored) on the user's computer. The next time the user executes that program, Java Web Start launches it from the cache. If the program has been updated since it was last launched, Java Web Start can automatically download the updates, so a user always has the most up-to-date version. This makes installing and updating software simple and seamless to the user.
+   - **Draggable applets:** With a small change to the applet element that invokes an applet from an HTML document, you can allow users to execute an applet in its own window by holding the Alt key and dragging the applet out of the web browser. The applet continues to execute even after the web browser closes.

# ### Java Network Launch Protocol (JNLP)

A Java Network Launch Protocol (JNLP) document provides the information that Java Web Start needs in order to download and run a program. Also, you must package your program in one or more Java archive (JAR) files that contain the program's code and resources (e.g., images, media files, text files).

By default, programs launched via Java Web Start execute using the sandbox security model. If the user gives permission, such programs can access the local file system, the clipboard and other services via the JNLP APIs of package javax.jnlp. We discuss some of these features in Chapter 24. Digitally signed programs can gain greater access to the local system if the user trusts the source.

# ## 23.7.1 Packaging the DrawTest Applet for Use with Java Web Start

Let's package the JDK's DrawTest demonstration applet (discussed in Section 23.2) so that you can execute it via Java Web Start. To do so, you must first wrap the applet's .class files and the resources it uses (if any) into a Java archive (JAR) file. In a command