One way of looking at the program is that it has four distinct parts:

+   - Our program code (main(), etc.)
+   - Our interface library (Window, Shape, Polygon, etc.)
+   - The FLTK library
+   - The C++ standard library

Indirectly, we also use the operating system. Leaving out the OS and the standard library, we can illustrate the organization of our graphics code like this:

![](bbox=[0.15, 0.27, 0.85, 0.75])

Appendix D explains how to get all of this to work together.

# 12.8.1 Source files

Our graphics and GUI interface library consists of just five header files and three code files: