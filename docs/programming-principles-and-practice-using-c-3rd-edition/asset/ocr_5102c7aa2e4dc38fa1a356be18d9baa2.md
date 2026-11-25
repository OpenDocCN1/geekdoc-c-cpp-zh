# 11.1 Overview of graphics classes

Graphics and GUI libraries provide lots of facilities. By “lots” we mean hundreds of classes, often with dozens of functions applying to each. Reading a description, manual, or documentation is a bit like looking at an old-fashioned botany textbook listing details of thousands of plants organized according to obscure classifying traits. It is daunting! It can also be exciting – looking at the facilities of a modern graphics/GUI library can make you feel like a child in a candy store, but it can be hard to figure out where to start and what is really good for you.

One purpose of our interface library is to reduce the shock delivered by the complexity of a full-blown graphics/GUI library. We present just two dozen classes with hardly any operations. Yet they allow you to produce useful graphical output. A closely related goal is to introduce key graphics and GUI concepts through those classes. Already, you can write programs displaying results as simple graphics. After this chapter, your range of graphics programs will have increased to exceed most people’s initial requirements. After Chapter 14, you’ll understand most of the design techniques and ideas involved so that you can deepen your understanding and extend your range of graphical expressions as needed. You can do so either by adding to the facilities described here or by adopting a full-scale C++ graphics/GUI library.

The key interface classes are:

| Graphics interface classes (in Graph.h) | |
|---|---|
| Color | used for lines, text, and filling shapes |
| Line_style | used to draw lines |
| Point | used to express locations on a screen and within a Window |
| Mark | a point marked by a character (such as x or o) |
| Line | a line as we see it on the screen, defined by its two end Points |
| Lines | a set of Lines defined by pairs of Points |
| Open_polyline | a sequence of connected Lines defined by a sequence of Points |
| Closed_polyline | like an Open_polyline, except that a Line connects the last Point to the first |
| Marks | a sequence of points indicated by marks (such as x and o) |
| Marked_polyline | an Open_polyline with its points indicated by marks |
| Polygon | a Closed_polyline where no two Lines intersect |
| Rectangle | a common shape optimized for quick and convenient display |
| Circle | a circle defined by a center and a radius |
| Ellipse | an ellipse defined by a center and two axes |
| Function | a function of one variable graphed in a range |
| Axis | a labeled axis |
| Text | a string of characters |
| Image | the contents of an image file |

Chapter 13 examines Function and Axis. Chapter 14 presents the main GUI interface classes: