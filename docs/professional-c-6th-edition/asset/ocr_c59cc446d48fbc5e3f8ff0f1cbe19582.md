> **WARNING** When designing your interface, do not expose implementation details to your clients.

Sometimes libraries require client code to keep information returned from one interface to pass it to another. This information is sometimes called a *handle* and is often used to keep track of specific instances that require state to be remembered between calls. A real-world example of this is OpenGL, a 2D/3D rendering library. Many functions of OpenGL return and work with handles, which are represented by the type `GLuint`. For example, if you use the OpenGL function `glGenBuffers()` to create a buffer, it returns you the buffer as a `GLuint` handle. Whenever you want to call another function to do something with that buffer, you must pass the `GLuint` handle to that function.

If your library design requires a handle, don't expose its internals. Make that handle into an *opaque* class, in which the programmer can't access the internal data members, neither directly nor through public getters or setters. Don't require the client code to tweak variables inside this handle. An example of a bad design would be a library that requires you to set a specific member of a structure in a supposedly opaque handle in order to turn on error logging.

> **NOTE** Unfortunately, C++ is fundamentally unfriendly to the principle of good abstraction when writing classes. The syntax requires you to combine your *public* interfaces and non-public (*private* or *protected*) data members and member functions together in one class definition, thereby exposing some of the internal implementation details of the class to its clients. Chapter 9, “Mastering Classes and Objects,” describes some techniques for working around this in order to present clean interfaces.

Abstraction is so important that it should guide your entire design. As part of every decision you make, ask yourself whether your choice fulfills the principle of abstraction. Put yourself in your clients’ shoes and determine whether you’re requiring knowledge of the internal implementation in the interface. You should rarely, if ever, make exceptions to this rule.

While designing reusable code using abstraction, you should focus on the following:

+   * First, you must *structure the code* appropriately. What class hierarchies will you use? Should you use templates? How should you divide the code into subsystems?
+   * Second, you must design the *interfaces*, which are the “entries” into your library to access the functionality you provide.

Both topics are discussed in the upcoming sections.

# Structure Your Code for Optimal Reuse

You must consider reuse from the beginning of your design on all levels, that is, from a single function, over a class, to entire libraries and frameworks. In the text that follows, all these different levels are called *components*. The following strategies will help you organize your code properly. Note that