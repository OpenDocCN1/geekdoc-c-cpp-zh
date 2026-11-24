```
// define variables and/or compute values, produce output
cin >> var; // wait for input

// define variables and/or compute values, produce output
cin >> var; // wait for input

// define variables and/or compute values, produce output
cin >> var; // wait for input
```

![](bbox=[0.098, 0.342, 0.135, 0.375])

From an implementation point of view, these two kinds of programs are quite different. When your program executes `cin>>var`, it stops and waits for “the system” to bring back characters you typed. However, the system (the graphical user interface system) that looks after your screen and tracks the mouse as you use it works on a rather different model: the GUI keeps track of where the mouse is and what the user is doing with the mouse (clicking, etc.). When your program wants an action, it must

+   * Tell the GUI what to look for (e.g., “Someone clicked the ‘Next’ button”)
+   * Tell what is to be done when someone does that
+   * Wait until the GUI detects an action that the program is interested in

What is new and different here is that the GUI does not just return to our program as it is designed to respond in different ways to different user actions, such as clicking on one of many buttons, resizing windows, redrawing the window after it has been obscured by another, and popping up pop-up menus.

For starters, we just want to say, “Please wake me up when someone clicks my button”; that is, “Please continue executing my program when someone clicks the mouse button and the cursor is in the rectangular area where the image of my button is displayed.” This is just about the simplest action we could imagine. However, such an operation isn’t provided by “the system” so we wrote one ourselves. Seeing how that is done is the first step in understanding GUI programming.

# 16.3 A simple window

![](bbox=[0.098, 0.742, 0.135, 0.775])

Basically, “the system” (which is a combination of a GUI library and the operating system) continuously tracks where the mouse is and whether its buttons are pressed or not. A program can express interest in an area of the screen and ask “the system” to call a function when “something interesting” happens. In this particular case, we ask the system to call one of our functions (a “callback function”) when the mouse button is clicked “on our button.” To do that we must

+   * Define a button
+   * Get it displayed