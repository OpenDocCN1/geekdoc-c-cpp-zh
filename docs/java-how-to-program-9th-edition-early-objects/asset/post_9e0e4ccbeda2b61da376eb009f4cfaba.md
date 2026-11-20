
## Applets and Java Web Start

![](img/7bdfb16b216e105fe58410de9f72b932_978_0.png)

> Observe due measure, for right timing is in all things the most important factor. —Pheid

> Painting is only a bridge linking the painter's mind with that of the viewer. —Eugene Delacroix

> The direction in which education starts a man will determine his future in life. —Plato

## Objectives

- What applets are and how they're used in web pages.
- To observe some of Java's observing capabilities through the JDK's demonstration applets.
- To write simple applets.
- To write a simple HyperText Markup Language (HTML) document to load an applet into an applet container and execute the applet.
- Applet life-cycle methods.
- About the sandbox security model for running downloaded code safely.
- What Java Web Start is and how to use it to download, install and run applets outside of the web browser.

- 23.1 Introduction
- 23.2 Sample Applets Provided with the JDK
- 23.3 Simple Java Applet: Drawing a String
  - 23.3.1 Executing WelcomeApplet in the appletviewer
  - 23.3.2 Executing an Applet in a Web Browser
- 23.4 Applet Life-Cycle Methods
- 23.5 Initialization with Method init
- 23.6 Sandbox Security Model
- 23.7 Java Web Start and the Java Network Launch Protocol (JNLP)
  - 23.7.1 Packaging the DrawTest Applet for Use with Java Web Start
  - 23.7.2 JNLP Document for the DrawTest Applet
- 23.8 Wrap-Up
- Summary | Self-Review Exercise | Answers to Self-Review Exercise | Exercises

### 23.1 Introduction

[Note: This chapter is intentionally small and simple for readers who wish to study applets after reading only the book's first few chapters. We present more complex applets in Chapter 24, Multimedia: Applets and Applications, and Chapter 27, Networking. Also, the examples in this chapter require some knowledge of HTML to create a web page that loads an applet. With each example we supply sample HTML documents that you can modify for your own purposes.

This chapter introduces **applets**—Java programs that are typically embedded in HTML (HyperText Markup Language) documents—also called web pages. When a Java-enabled web browser loads a web page containing an applet, the applet downloads into the browser and executes.

### Applet Containers

The application in which an applet executes is known as the **applet container**. It's the applet container's responsibility to load the applet's class(es), create an instance of the applet and manage its life cycle (which we discuss in more detail in Section 23.4). The Java Development Kit (JDK) includes one called the **appletviewer** for testing applets as you develop them and before you embed them in web pages. We demonstrate applets using both the appletviewer and web browsers, which execute Java applets via the Java Plug-In. Some browsers don't come with the plug-in by default. You can visit java.com to determine whether your browser is ready to execute Java applets. If not, you can click the **Free Java Download** button to install Java for your browser. Several popular browsers are supported. We tested our applets in Mozilla's Firefox 3.6, Microsoft's Internet Explorer 8, Google's Chrome, Opera 11 and Apple's Safari 5.

### Java Web Start and the Java Network Launch Protocol (JNLP)

This chapter concludes with an introduction to Java Web Start and the Java Network Launch Protocol (JNLP). Together, these enable you to package your applets and applications so that they can be installed onto the user's desktop. As you'll learn in Chapter 24, Java Web Start also enables you to give the user control over whether an applet or application downloaded from the web can have limited access to resources on the local file system. For example, if you create a downloadable text-editor program in Java, users would probably want to store their documents on their own computers.

## 23.2 Sample Applets Provided with the JDK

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

## Overview of the Demonstration Applets

Open a command window and use the cd command to change directories to the JDK's demo directory. The demo directory contains several subdirectories. You can list them by issuing the dir command on Windows or the ls command on UNIX/Linux/Mac OS X. We discuss sample programs in the applets and jfc subdirectories. The applets directory contains demonstration applets. The jfc (Java Foundation Classes) directory contains applets and applications that demonstrate Java's powerful graphics and GUI capabilities.

Change to the applets directory and list its contents to see the directory names for the demonstration applets. Figure 23.1 provides a brief description of each. If your browser supports Java, you can test an applet by opening the HTML document for it in the applet's directory. We'll demonstrate three of these applets by using the appletviewer command in a command window.

| Example | Description |
| :--- | :--- |
| Animator | Performs one of four separate animations. |
| ArcTest | Demonstrates drawing arcs. You can interact with the applet to change attributes of the arc that's displayed. |
| BarChart | Draws a simple bar chart. |
| Blink | Displays blinking text in different colors. |
| CardTest | Demonstrates several GUI components and layouts. |
| Clock | Draws a clock with rotating hands, the current date and the current time. The clock updates once per second. |
| DitherTest | Demonstrates drawing with a graphics technique known as *dithering* that allows gradual transformation from one color to another. |
| DrawTest | Allows the user to draw lines and points in different colors by dragging the mouse. |
| Fractal | Draws a fractal. Fractals typically require complex calculations to determine how they're displayed. We discuss fractals in Section 18.8. |
| GraphicsTest | Draws shapes to illustrate graphics capabilities. |
| GraphLayout | Draws a graph consisting of many nodes (represented as rectangles) connected by lines. Drag a node to see the other nodes in the graph adjust on the screen and demonstrate complex graphical interactions. |
| JumpingBox | Moves a rectangle randomly around the screen. Try to catch it by clicking with the mouse! |
| MoleculeViewer | Presents a three-dimensional view of several chemical molecules. Drag the mouse to view the molecule from different angles. |
| NervousText | Draws text that jumps around the applet. |
| SimpleGraph | Draws a complex curve. |
| SortDemo | Compares three sorting techniques. Sorting (described in Chapter 19) arranges information in order—like alphabetizing words. When you execute this example with the appletviewer, three windows appear. When you execute it in a browser, the three demos appear side by side. Click in each demo to start the sort. The sorts all operate at different speeds. |
| SpreadSheet | Demonstrates a simple spreadsheet of rows and columns. |
| TicTacToe | Allows the user to play Tic-Tac-Toe against the computer. |
| WireFrame | Draws a three-dimensional shape as a wire frame. Drag the mouse to view the shape from different angles. |

Fig. 23.1 | The examples from the applets directory.

## TicTacToe Applet

This TicTacToe demonstration applet allows you to play Tic-Tac-Toe against the computer. Change directories to subdirectory TicTacToe, where you'll find the file example1.html that loads the applet. In the command window, type the command

```
appletviewer example1.html
```

and press Enter. This executes the appletviewer applet container, which loads the HTML document example1.html specified as its command-line argument. The appletviewer determines from the document which applet to load and executes it. Figure 23.2 shows several screen captures of playing Tic-Tac-Toe with this applet. You can open the HTML document in your browser to execute the applet in the browser.

You are player X. To interact with the applet, point the mouse at the square where you want to place an X and click the mouse button. The applet plays a sound and places an X
