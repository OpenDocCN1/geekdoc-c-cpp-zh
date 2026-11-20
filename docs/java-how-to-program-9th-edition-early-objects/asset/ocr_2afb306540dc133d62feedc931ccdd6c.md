# 23.2 Sample Applets Provided with the JDK

Before we discuss our own applets, let's consider several demonstration applets provided with the JDK. Each sample applet comes with its source code.

The demonstration programs provided with the JDK are located in a directory called demo. For Windows, the default location of the JDK 6.0's demo directory is

```
C:\Program Files\Java\jdk1.6.0_##\demo
```

where ## represents the JDK update number. On UNIX/Linux, the default location is the directory in which you install the JDK followed by jdk1.6.0_##/demo—for example,

```
/usr/local/jdk1.6.0_##/demo
```

Other platforms use a similar directory (or folder) structure. You may need to update the locations specified here to reflect your chosen installation directory and disk drive, or a different version of the JDK. The demonstration programs are also available on JDK 7.

If you're using a Java development tool that does not come with the Java demos, you can download the current JDK from www.oracle.com/technetwork/java/javase/downloads/index.html. Mac OS X users should visit developer.apple.com/java for information about Java SE 6 on the Mac, or use virtualization software to run the Windows or Linux versions of Java in a virtual machine. Apple recently joined the OpenJDK project (openjdk.java.net). Eventually, a Mac OS X version of the JDK for Java SE 7 will be available from this project's website.

# Overview of the Demonstration Applets

Open a command window and use the cd command to change directories to the JDK's demo directory. The demo directory contains several subdirectories. You can list them by issuing the dir command on Windows or the ls command on UNIX/Linux/Mac OS X. We discuss sample programs in the applets and jfc subdirectories. The applets directory contains demonstration applets. The jfc (Java Foundation Classes) directory contains applets and applications that demonstrate Java's powerful graphics and GUI capabilities.

Change to the applets directory and list its contents to see the directory names for the demonstration applets. Figure 23.1 provides a brief description of each. If your browser supports Java, you can test an applet by opening the HTML document for it in the applet's directory. We'll demonstrate three of these applets by using the appletviewer command in a command window.

| Example | Description |
| :--- | :--- |
| Animator | Performs one of four separate animations. |
| ArcTest | Demonstrates drawing arcs. You can interact with the applet to change attributes of the arc that's displayed. |
| BarChart | Draws a simple bar chart. |
| Blink | Displays blinking text in different colors. |
| CardTest | Demonstrates several GUI components and layouts. |

Fig. 23.1 | The examples from the applets directory. (Part 1 of 2.)