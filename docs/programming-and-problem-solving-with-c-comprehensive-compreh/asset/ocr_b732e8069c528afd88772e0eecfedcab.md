![](bbox=[0.156, 0.092, 0.846, 0.186])

A word of caution is in order here: When you have classes that contain other classes that contain other classes, you should use the preprocessor commands #ifndef SOMECLASS #define SOMECLASS ... #endif around the lower-level classes, to avoid duplicate definitions.

+   - **QUICK CHECK**
+     - 13.5.1 What value is used to keep a list of objects sorted? (p. 695)
+     - 13.5.2 What value can we use to keep a sorted list of Entry objects? (p. 695)

# ## 13.6 More on UML Diagrams

In Chapter 12, we introduced UML diagrams that show how classes relate to one another. It is clear that the sorted list of Entry objects is quite complex. Let's examine how the classes relate to one another.

Class Entry contains (through composition) objects of classes Name and TimeOfDay.