![](bbox=[0.265, 0.155, 0.695, 0.395])

There is Java terminology for many of the things in this example:

+   - Object—Each of the colored points in the picture is an object. Each object has its own data—its own position and color—not shared with the other points.
+   - Field—Each object includes three fields: an x coordinate, a y coordinate, and a color.
+   - Method—The things that the objects know how to do are called the methods of the objects. The points all know how to move themselves and how to report their positions.
+   - Instance of a class—The points may be different, but they have a lot in common. They are all points, after all. They all contain three fields (not the same data, but the same kinds of data), and they have the same methods. In Java, they are all instances of the same class.

This example illustrates an object-oriented way of thinking about programming problems. You may have noticed the almost anthropomorphic descriptions of the actions a point might take: “a colored point on the screen should be able to move itself.” That is the object-oriented point of view. In object-oriented programming, programs are designed using objects—little bundles of data that know how to do things to themselves. We don’t say, “the computer knows how to move the point.” Instead we say, “the point knows how to move itself.” That makes all the difference. Object-oriented languages, like Java, are designed to make this way of thinking easier.

Here is a quick preview, a bare-bones Java definition of the Point class: