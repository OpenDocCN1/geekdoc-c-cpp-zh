The source code is organized into files like this:

| Graphics interface source files |
| :--- |
| Point.h Point |
| Graph.h all other graphics interface classes |
| Window.h Window |
| Simple_window.h Simple_window |
| GUI.h Button and the other GUI classes |
| Graph.cpp definitions of functions from Graph.h |
| Window.cpp definitions of functions from Window.h |
| GUI.cpp definitions of functions from GUI.h |

In addition to the graphics classes, we present a class that happens to be useful for holding collections for Shapes or Widgets:

| A container of Shapes or Widgets |
| :--- |
| Vector_ref a vector with an interface that makes it convenient for holding unnamed elements |

When you read the following sections, please don’t move too fast. There is little that isn’t pretty obvious, but the purpose of this chapter isn’t just to show you some pretty pictures – you see prettier pictures on your computer screen or television every day. The main points of this chapter are

+   - To show the correspondence between code and the pictures produced.
+   - To get you used to reading code and thinking about how it works.
+   - To get you to think about the design of code – in particular to think about how to represent concepts as classes in code. Why do those classes look the way they do? How else could they have looked? We made many, many design decisions, most of which could reasonably have been made differently; in some cases radically differently.

So please don’t rush. If you do, you’ll miss something important and you might then find the exercises unnecessarily hard.

# 13.2 Point and Line

The most basic part of any graphic system is the point. To define _point_ is to define how we organize our geometric space. Here, we use a conventional, computer-