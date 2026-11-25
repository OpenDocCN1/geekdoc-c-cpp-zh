```
win.attach(xa);     // attach xa to the window, win
win.set_label("Canvas #2"); // relabel the window
win.wait_for_button();      // display!
```

The sequence of actions is: make the axis object, add it to the window, and finally display it:

![](bbox=[0.211, 0.213, 0.822, 0.532])

We can see that an Axis::x is a horizontal line. We see the required number of “notches” (10) and the label “x axis”. Usually, the label will explain what the axis and the notches represent. Naturally, we chose to place the x axis somewhere near the bottom of the window. In real life, we’d represent the height and width by symbolic constants so that we could refer to “just above the bottom” as something like y_max-bottom_margin rather than by a “magic constant,” such as 300 (§4.3.1, §15.6.2).

To help identify our output we relabeled the screen to Canvas #2 using Window’s member function set_label().

Now, let’s add a y axis:

```
Axis ya (Axis::y, Point(20,300), 280, 10, "y axis");
ya.set_color(Color::cyan);    // choose a color
ya.label.set_color(Color::dark_red); // choose a color for the text
win.attach(ya);
win.set_label("Canvas #3");
win.wait_for_button();        // display!
```