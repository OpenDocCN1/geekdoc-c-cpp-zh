![](bbox=[0.31, 0.12, 0.72, 0.39])

FIGURE 2.44 Three-dimensional gasket after four recursion steps.

# 2.11 ADDING INTERACTION

In this section, we develop event-driven input through a set of simple examples that use the callback mechanism that we introduced in Section 2.7. We examine various events that are recognized by the window system, and, for those of interest to our application, we write callback functions that govern how the application program responds to these events.

# 2.11.1 Using the Pointing Device

We start by altering the main function in the gasket program. In the original version, we used functions in the GLUT library to put a window on the screen and then entered the event loop by executing the function glutMainLoop. We entered the loop but could do nothing else because there were no callbacks other than the display callback. We could not even terminate the program, except through an external system-dependent mechanism, such as pressing control-c. Our first example will remedy this omission by using the pointing device to terminate a program. We accomplish this task by having the program execute a standard termination function called exit when a particular mouse button is depressed.

We discuss only those events recognized by GLUT. Standard window systems such as the X Window System or Microsoft Windows recognize many more events, which differ among systems. However, the GLUT library recognizes a small set of events that is common to most window systems and is sufficient for developing basic interactive graphics programs. Because GLUT has been implemented for the major window systems, we can use our simple applications on multiple systems by recompiling the application.