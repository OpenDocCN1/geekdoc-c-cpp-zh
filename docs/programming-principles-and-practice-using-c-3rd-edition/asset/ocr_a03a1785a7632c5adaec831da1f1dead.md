# 14.2 The “Next” button

How did we provide that “Next” button that we used to drive the graphics examples in Chapter 10? There, we do graphics in a window using a button. Obviously, that is a simple form of GUI programming. In fact, it is so simple that we could argue that it isn’t “true GUI.” However, let’s see how it was done because it will lead directly into the kind of programming that everyone recognizes as GUI programming.

Our code in Chapter 10 – Chapter 13 is conventionally structured like this:

```
// ... create objects and/or manipulate objects, display them in Window win ...
win.wait_for_button();
```

```
// ... create objects and/or manipulate objects, display them in Window win ...
win.wait_for_button();
```

```
// ... create objects and/or manipulate objects, display them in Window win ...
win.wait_for_button();
```

Each time we reach wait_for_button(), we can look at our objects on the screen until we hit the button to get the output from the next part of the program. From the point of view of program logic, this is no different from a program that writes lines of output to a screen (a console window), stopping now and then to receive input from the keyboard. For example:

```
// ... define variables and/or compute values, produce output ...
cin >> var; // wait for input
```

```
// ... define variables and/or compute values, produce output ...
cin >> var; // wait for input
```

```
// ... define variables and/or compute values, produce output ...
cin >> var; // wait for input
```

The implementations of these two kinds of programs are quite different. When your program executes cin >> var, it stops and waits for “the system” to bring back characters you typed. However, the system (the graphical user interface system) that looks after your screen and tracks the mouse as you use it works on a rather different model: the GUI keeps track of where the mouse is and what the user is doing with the mouse (clicking, etc.). When your program wants an action, it must

+   • Tell the GUI what to look for (e.g., “Someone clicked the ‘Next’ button”)
+   • Tell what is to be done when someone does that
+   • Wait until the GUI detects an action that the program is interested in

What is new and different here is that the GUI does not stop and wait for the user to respond; it is designed to respond in different ways to different user actions, such as clicking on one of many buttons, resizing windows, redrawing the window after it has been obscured by another, and popping up pop-up menus. This is called control inversion (see §14.5.1).

For starters, we just want to say, “Please wake me up when someone clicks my button”; that is, “Please stop executing my program until someone clicks the mouse button and the cursor is in the rectangular area where the image of my button is displayed. Then wake me up.” This is just about the simplest action we could imagine. However, such an operation isn’t directly provided by “the