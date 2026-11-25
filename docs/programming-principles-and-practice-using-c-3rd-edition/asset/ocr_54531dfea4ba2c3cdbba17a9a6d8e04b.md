# 14.5.1 Control inversion

What happened was that we moved the control of the order of execution from the program to the widgets: whichever widget the user activates, runs. For example, click on a button and its callback runs. When that callback returns, the program settles back, waiting for the user to do something else. Basically, a call app.exec() tells “the system” to look out for the widgets and invoke the appropriate callbacks. In theory, app.exec() could tell you, the programmer, which widget requested attention and leave it to you to call the appropriate function. However, in Qt and most other GUI systems, app.exec() simply invokes the appropriate callback, saving you the bother of writing code to select it.

A “conventional program” is organized like this:

![](bbox=[0.15, 0.32, 0.8, 0.4])

A “GUI program” is organized like this:

![](bbox=[0.15, 0.44, 0.8, 0.55])

One implication of this “control inversion” is that the order of execution is completely determined by the actions of the user. This complicates both program organization and debugging. It is hard to imagine what a user will do and hard to imagine every possible effect of a random sequence of callbacks. This makes systematic testing a nightmare. The techniques for dealing with GUI testing are beyond the scope of this book, but we encourage you to be extra careful with code driven by users through callbacks. In addition to the obvious control flow problems, there are also problems of visibility and difficulties with keeping track of which widget is connected to what data. To minimize hassle, it is essential to keep the GUI portion of a program simple and to build a GUI program incrementally, testing at each stage. When working on a GUI program, it is almost essential to draw little diagrams of the objects and their interactions.

How does the code triggered by the various callbacks communicate? The simplest way is for the functions to operate on data stored in the window, as was done in the example in §14.5. There, the Lines_window’s next() function, invoked by pressing the “Next point” button, reads data from the in_box (next_xy) and updates the lines member variable and the Out_box (xy_out). Obviously, a function invoked by a callback can do anything: it could open files, connect to the Web, etc. However, for now, we’ll just consider the simple case in which we hold our data in a window.