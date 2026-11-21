+   - You're not allowed to define a destructor in an interface. A destructor contains the statements used to destroy an object instance. (Destructors are described in Chapter 14, “Using garbage collection and resource management.”)

+   - You cannot specify an access modifier for any method. All methods in an interface are implicitly public.

+   - You cannot nest any types (such as enumerations, structures, classes, or interfaces) inside an interface.

+   - An interface is not allowed to inherit from a structure, record, or class, although an interface can inherit from another interface. Structures, records, and classes contain implementation details; if an interface were allowed to inherit from any of these types, it would be inheriting some implementation details.

# # Defining and using interfaces

In the following exercises, you’ll define and implement interfaces that constitute part of a simple graphical drawing package. You will define two interfaces, called IDraw and IColor, and then you’ll define classes that implement them. Each class will define a shape that can be drawn on a canvas on a form. (A canvas is a control that you can use to draw lines, text, and shapes on the screen.)

The IDraw interface defines the following methods:

+   - **SetLocation** With this method, you can specify the position of the top-left corner as x- and y-coordinates of the shape on the canvas.

+   - **Draw** This method actually draws the shape on the canvas at the location specified by using the SetLocation method.

The IColor interface defines the following method:

+   - **SetColor** You use this method to specify the color of the shape. When the shape is drawn on the canvas, it will appear in this color.

# ## To define the IDraw and IColor interfaces

+   1. Start Microsoft Visual Studio 2022, if it is not already running.

+   2. Open the **Drawing** solution, which is located in the **\\Microsoft Press\\VCSBS\\Chapter 13\\ Drawing** folder in your **Documents** folder.

The Drawing project is a graphical application. It contains a form called DrawingPad. This form contains a canvas control called drawingCanvas. You will use this form and canvas to test your code.

+   3. In Solution Explorer, select the **Drawing** project. On the **Project** menu, select **Add New Item**.