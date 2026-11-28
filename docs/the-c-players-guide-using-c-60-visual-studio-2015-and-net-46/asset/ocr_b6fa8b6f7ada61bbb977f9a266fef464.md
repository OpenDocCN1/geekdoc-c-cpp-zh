# # Inheritance

# ## In a Nutshell

+   - Inheritance is a way to reuse classes by expanding them into more specific types of classes. For instance, a `Square` class can be derived from (or inherit from) a `Polygon` class, giving it all of the features that the `Polygon` class has.
+   - Any class can be used as a base class, except for sealed classes.
+   - To indicate a class is derived from another, you use the colon followed by the base class name. For example class `Square : Polygon { /* ... */ }`.
+   - The `protected` access modifier means that anything within the class can use it, as well as anything in any derived class.

Imagine that you are trying to keep track of geometric polygons, like triangles, rectangles, squares, pentagons, and so on. You can probably imagine creating a `Polygon` class that stores the number of sides the polygon has, and maybe also a way to keep track of the actual positions of the vertices (corners) of the polygon.

Your `Polygon` class could be used to represent any of these polygons, but let's imagine that for a square, you want to be able to do some extra things with it. For example, you might want to create one using only a size (since the width and height are the same length in a square), or maybe you want to be able to create a method that returns the area of the square.

One approach would be to create a `Square` class with instance variables to keep track of the number of sides and the locations of the vertices, like the `Polygon` class has, plus the extra stuff you want. The problem with this is that now you have two entirely different classes, and if you want to make a change in the way people work with polygons, you'll also need to make a change in the way they work with squares. More than that, while you could create an array of polygons (`Polygon[]` polygons) you wouldn't be able to put squares in that list, even though in your head, they *are* polygons, and should be able to be treated as polygons.

After all, a square is just a special type of a polygon.