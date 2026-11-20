might change the coordinate system the `Shape` uses to store the points describing its outline, or improve the performance of the `draw` method by adding some improved checks to verify that the `Shape` is within the window bounds before executing the code that does the drawing. As long as the new coordinate system and the new, improved `draw` method produce the same result as the old version in all cases, no other code has to be changed. Code that uses the `Shape` class automatically benefits from the improved `draw` method the next time the program is compiled and linked.

# Inheritance

Inheritance provides a way to create new classes by extending or modifying the behavior of an existing class. Suppose that you want to add an `AnnotatedShape` class to the drawing program. An `AnnotatedShape` draws a shape and a text annotation below the shape, as shown in Figure 3.2.

![](bbox=[0.35, 0.39, 0.65, 0.49])

Figure 3.2 An AnnotatedShape

You could code `AnnotatedShape` from scratch, but that would be wasteful. Most of the code in `AnnotatedShape` would duplicate the code in `Shape`. It would be much better if you could specify that `AnnotatedShape` was the same as `Shape` except:

+   - An `AnnotatedShape` has one more variable, a string variable to hold the text of the annotation.
+   - An `AnnotatedShape` has two extra methods that set and retrieve the text of the annotation.
+   - `AnnotatedShape`'s `draw` method has a different implementation than `Shape`'s draw method. It has to draw the annotation as well as the shape.

If you define `AnnotatedShape` like this, then in object-oriented speak:

+   - `AnnotatedShape` inherits from `Shape`.
+   - `AnnotatedShape`'s implementation of the `draw` method `overrides` `Shape`'s implementation of `draw`.
+   - `AnnotatedShape` is a `subclass` of `Shape`.
+   - `Shape` is `AnnotatedShape`'s `superclass`.