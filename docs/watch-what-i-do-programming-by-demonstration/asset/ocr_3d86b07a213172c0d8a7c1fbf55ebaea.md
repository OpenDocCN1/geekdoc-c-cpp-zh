Contributed by David Kurlender
See Chapter 12, Chimera; see also analysis in this Appendix

# Generic base functionality

+   - rotating or translating parts of an illustration
+   - placing geometric constraints on illustration components

# Task description

A picture of a balance appears in the figure. To change the angle of the balance's arm, we need to rotate the two segments of the arm about the fulcrum, and reattach the trays. We would like the system to perform these tasks for us automatically whenever we adjust some component of the illustration.

The balance

![](bbox=[0.33, 0.39, 0.76, 0.63])

# Interesting aspects

Constraints can be used to relate the geometric properties of scene objects to one another, but it can be tricky to figure out all of the constraints that should be specified. In this example, the user might not think of fixing the length of the trays' strings, or fixing the orientation of the trays to be horizontal.

Also, solutions to this problem should work no matter which part of the drawing we initially adjust. This makes using a procedural approach difficult, since the steps would differ according to which object is moved first.