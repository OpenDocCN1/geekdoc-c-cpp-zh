
- JNLP is a so-called XML vocabulary that describes the information Java Web Start needs to launch a program.
- The jnlp element's (p. 958) codebase attribute specifies the path where the JNLP document and the JAR file are stored. The href attribute specifies the JNLP file that launches the program.
- Typically, the codebase references a directory on a web server with an http:// URL.
- The information element (p. 959) provides details about the program.
- The title element (p. 959) specifies a title for the program.
- The vendor element (p. 959) specifies who created the program.
- The desktop element nested in the shortcut element (p. 959) tells Java Web Start to ask users whether they wish to install a desktop shortcut.
- The offline-allowed element (p. 959) indicates that a program can be launched via Java Web Start even when the computer is not connected to the Internet.
- The resources element (p. 959) contains a java element (p. 959) that lists the minimum version of Java required to execute the program and a jar element (p. 959) that specifies the location of the JAR file.
- The applet-desc (p. 959) element's name attribute specifies the applet's name. The main-class attribute specifies the main applet class. The width and height (p. 950) attributes specify the width and height in pixels, respectively, of the window in which the applet will execute.
- To launch the applet via Java Web Start you can use the javaws command (p. 959). You can also use your operating system's file manager to locate the JNLP on your computer and double click its file name. Normally, a JNLP file is referenced from a web page via a hyperlink.
- When you run an applet via Java Web Start the first time and the JNLP document specifies that a desktop icon should be installed, you'll be presented with a dialog that enables you to decide whether to install the desktop icon. If you click OK, a new icon labeled with the title specified in the JNLP document appears on the desktop.
- You can view the installed Java Web Start programs in the Java Cache Viewer by typing the command javaws -viewer in a command window.
- The Java Cache Viewer enables you to manage the installed Java Web Start programs. You can run a selected program, create a desktop shortcut, delete installed programs, and more.

## Self-Review Exercise

### 23.1 Fill in the blanks in each of the following:

- a) Java applets begin execution with a series of three method calls: ___, ___, and ___
- b) The ___ method is invoked for an applet each time a browser's user leaves an HTML page on which the applet resides.
- c) Every applet should extend class ___.
- d) The ___ or a browser can be used to execute a Java applet.
- e) The ___ method is called each time the user of a browser revisits the HTML page on which an applet resides.
- f) To load an applet in a browser, you must first define an(a) ___ file.
- g) Method ___ is called once when an applet begins execution.
- h) Method ___ is invoked to draw on an applet.
- i) Method ___ is invoked for an applet when the browser removes it from memory.
- j) The ___ and ___ HTML tags specify that an applet should be loaded into an applet container and executed.
- k) ______ is a framework for running downloaded programs outside the browser.
- l) A(n) ______ document provides the information that Java Web Start needs to download and run a program.
- m) The ______ enables you to manage the Java Web Start programs on your system.

## Answers to Self-Review Exercise

23.1 a) init, start, paint. b) stop. c) JApplet (or Applet). d) appletviewer. e) start. f) HTML. g) init. h) paint. i) destroy. j) <applet>, </applet>. k) Java Web Start. l) Java Network Launch Protocol (JNLP). m) Java Cache Viewer.

## Exercises

23.2 (Arithmetic) Write an applet that asks the user to enter two floating-point numbers, obtains the two numbers from the user and draws their sum, product (multiplication), difference and quotient (division). Use the techniques shown in Fig. 23.9.

23.3 (Comparing Numbers) Write an applet that asks the user to enter two floating-point numbers, obtains the numbers from the user and displays the two numbers, then displays the larger number followed by the words "is larger." as string on the applet. If the numbers are equal, the applet should print the message "These numbers are equal.". Use the techniques shown in Fig. 23.9.

23.4 (Arithmetic and Numeric Comparisons) Write an applet that inputs three floating-point numbers from the user and displays the sum, average, product, smallest and largest of these numbers as strings on the applet. Use the techniques shown in Fig. 23.9.

23.5 (Diameter, Circumference and Area of a Circle) Write an applet that asks the user to input the radius of a circle as a floating-point number and draws the circle’s diameter, circumference and area. Use the value 3.14159 for π. Use the techniques shown in Fig. 23.9. [Note: You may also use the predefined constant Math.PI for the value of π. This constant is more precise than the value 3.14159. Class Math is defined in the java.lang package, so you do not need to import it.] Use the following formulas (r is the radius): diameter = 2r circumference = 2πr area = πr²

23.6 (Largest and Smallest) Write an applet that reads 6 integers, determines which are the largest and smallest integers in the group and prints them. Draw the results on the applet.

23.7 (Draw a Checkerboard Pattern) Write an applet that draws a checkerboard pattern as follows:

![](img/7bdfb16b216e105fe58410de9f72b932_1002_0.png)

23.8 (Drawing Rectangles) Write an applet that draws rectangles of different sizes and locations.

23.9 (Drawing Rectangles Based on User Input) Write an applet that allows the user to input values for the arguments required by method drawRect, then draws a rectangle using the four input values.

23.10 *(Drawing Ovals and Rectangles)* Class Graphics contains method drawOval, which takes as arguments the same four arguments as method drawRect. The arguments for method drawOval specify the “bounding box” for the oval—the sides of the bounding box are the boundaries of the oval. Write a Java applet that draws an oval and a rectangle with the same four arguments. The oval will touch the rectangle at the center of each side.

23.11 *(Drawing Ovals and Rectangles)* Modify the solution to Exercise 23.10 to output ovals of different shapes and sizes.

23.12 *(Drawing Ovals Based on User Input)* Write an applet that allows the user to input the four arguments required by method drawOval, then draws an oval using the four input values.

23.13 *(TicTacToe Demonstration Applet with Java Web Start)* Package the TicTacToe demonstration applet from the JDK (discussed in Section 23.2) for use with Java Web Start, then copy the JNLP document in Fig. 23.12 and modify it so that it launches the TicTacToe applet.

## Multimedia: Applets and Applications

![](img/7bdfb16b216e105fe58410de9f72b932_1004_0.png)

> The wheel that squeaks the loudest . . . gets the grease.
> —John Billings (Henry Wheeler Shaw)

> We'll use a signal I have tried and found far-reaching and easy to yell. Waa-hoo!
> —Zane Grey

> There is a natural bootchy-kootchy motion to a goldfish.
> —Walt Disney

> Between the motion and the act falls the shadow.
> —Thomas Stearns Eliot

### Objectives

In this chapter you'll learn:

- How to get, display and scale images.
- How to create animations from sequences of images.
- How to create image maps that can sense when the cursor is over them.
- How to get, play, loop and stop sounds using an AudioClip.
- How to play video using interface Player.

| 24.1 Introduction | 24.5 Loading and Playing Audio Clips |
| --- | --- |
| 24.2 Loading, Displaying and Scaling Images | 24.6 Playing Video and Other Media with Java Media Framework |
| 24.3 Animating a Series of Images | 24.7 Wrap-Up |
| 24.4 Image Maps | 24.8 Web Resources |
| Summary | Self-Review Exercises | Answers to Self-Review Exercises | Exercises |
| Special Section: Challenging Multimedia Projects | Making a Difference | | |

### 24.1 Introduction

Multimedia—using sound, images, graphics, animation and video—makes applications “come alive.” Although most multimedia in Java applications is two-dimensional, you can use the Java 3D API to create 3D graphics applications (www.oracle.com/technetwork/java/java3d/tech/index.jsp-138252.html).

Most new computers sold today are “multimedia ready,” with DVD drives and audio and video capabilities. Economical desktop computers, laptops and smartphones are so powerful that they can store and play DVD-quality (and often, HD-quality) sound and video.

Among users who want graphics, many now want three-dimensional, high-resolution, color graphics. True three-dimensional imaging is already available. We expect high-resolution, “theater-in-the-round,” three-dimensional television to eventually become common. Sporting and entertainment events will seem to take place on your living room floor! Medical students worldwide will see operations being performed thousands of miles away, as if they were occurring in the same room. People will learn how to drive with incredibly realistic driving simulators in their homes before they get behind the wheel. The possibilities are endless and exciting.

Multimedia demands extraordinary computing power. Today’s ultrapowerful processors make effective multimedia economical. Users are eager to own faster processors, larger memories and wider communications channels that support demanding multimedia applications. Ironically, these enhanced capabilities may not cost more—fierce competition keeps driving prices down.

The Java APIs provide multimedia facilities that enable you to start developing powerful multimedia applications immediately. This chapter presents several examples, including:

- 1. the basics of manipulating images
- 2. creating smooth animations
- 3. playing audio files with the AudioClip interface
- 4. creating image maps that can sense when the cursor is over them, even without a mouse click
- 5. playing video files using the Player interface

We introduce additional JNLP features that, with the user’s permission, enable an applet or application to access files on the user’s local computer. The exercises suggest dozens of challenging and interesting projects. Multimedia leverages creativity in ways that we did not experience with “conventional” computer capabilities. [Note: Java’s multimedia
