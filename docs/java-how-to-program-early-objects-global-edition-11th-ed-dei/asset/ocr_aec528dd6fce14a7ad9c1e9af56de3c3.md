```
31
32      Bounds bounds = pane.getBoundsInLocal();
33      c.setLayoutX(c.getLayoutX() + dx * scale);
34      c.setLayoutY(c.getLayoutY() + dy * scale);
35
36      if (hitRightOrLeftEdge(bounds)) {
37         dx *= -1;
38      }
39
40      if (hitTopOrBottom(bounds)) {
41         dy *= -1;
42      }
43   };
44
45   timer.start();
46 }
47
48 // determines whether the circle hit left/right of the window
49 private boolean hitRightOrLeftEdge(Bounds bounds) {
50    return (c.getLayoutX() <= (bounds.getMinX() + c.getRadius())) ||
51       (c.getLayoutX() >= (bounds.getMaxX() - c.getRadius()));
52 }
53
54 // determines whether the circle hit top/bottom of the window
55 private boolean hitTopOrBottom(Bounds bounds) {
56    return (c.getLayoutY() <= (bounds.getMinY() + c.getRadius())) ||
57       (c.getLayoutY() >= (bounds.getMaxY() - c.getRadius()));
58 }
59
60 }
```

Fig. 22.14 | Bounce a circle around a window using an AnimationTimer subclass. (Part 2 of 2.)

# Extending abstract Class AnimationTimer

Class AnimationTimer is an abstract class, so you must create a subclass. In this example, lines 19–44 create an anonymous inner class that extends AnimationTimer. Lines 20–23 define the anonymous inner class’s instance variables:

+   * As in Fig. 22.13, dx and dy incrementally change the Circle’s position and are chosen randomly so the Circle moves at different speeds during each execution.
+   * Variable velocity is used as a multiplier to determine the actual distance moved in each animation frame—we discuss this again momentarily.
+   * Variable previousFrame represents the time stamp (in nanoseconds) of the previous animation frame—this will be used to determine the elapsed time between frames. We initialized previousTime to System.nanoTime(), which returns the number of nanoseconds since the JVM launched the app. Each call to handle also receives as its argument the number of nanoseconds since the JVM launched the app.

# Overriding Method handle

Lines 26–43 override AnimationTimer method handle, which specifies what to do during each animation frame: