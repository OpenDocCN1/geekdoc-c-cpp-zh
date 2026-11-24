```
win.attach(x);
win.attach(y);
win.attach(current_year);
gui_main();
```

All the code could be placed inside `main()`, but we prefer to keep the helper classes Scale and Distribution outside together with Distribution's input operator. In case you have forgotten what we were producing, here is the output again:

![](bbox=[0.2, 0.28, 0.78, 0.59])

# Drill

Function graphing drill:

+   1. Make an empty 600-by-600 Window labeled “Function graphs.”
+   2. Note that you’ll need to make a project with the properties specified in the “installation of FLTK” note from the course website.
+   3. You’ll need to move Graph.cpp and Window.cpp into your project.
+   4. Add an x axis and a y axis each of length 400, labeled “1 == 20 pixels” and with a notch every 20 pixels. The axes should cross at (300,300).
+   5. Make both axes red.

In the following, use a separate Shape for each function to be graphed: