+   14.1 Design principles
+   14.1.1 Types
+   14.1.2 Operations
+   14.1.3 Naming
+   14.1.4 Mutability
+   14.2 Shape
+   14.2.1 An abstract class
+   14.2.2 Access control
+   14.2.3 Drawing shapes
+   14.2.4 Copying and mutability

+   14.3 Base and derived classes
+   14.3.1 Object layout
+   14.3.2 Deriving classes and defining virtual functions
+   14.3.3 Overriding
+   14.3.4 Access
+   14.3.5 Pure virtual functions
+   14.4 Benefits of object-oriented programming

# 14.1 Design principles

What are the design principles for our graphics interface classes? First: What kind of question is that? What are “design principles” and why do we need to look at those instead of getting on with the serious business of producing neat pictures?

# 14.1.1 Types

Graphics is an example of an application domain. So, what we are looking at here is an example of how to present a set of fundamental application concepts and facilities to programmers (like us). If the concepts are presented confusingly, inconsistently, incompletely, or in other ways poorly represented in our code, the difficulty of producing graphical output is increased. We want our graphics classes to minimize the effort of a programmer trying to learn and to use them.

Our ideal of program design is to represent the concepts of the application domain directly in code. That way, if you understand the application domain, you understand the code and vice versa. For example:

+   * Window – a window as presented by the operating system
+   * Line – a line as you see it on the screen
+   * Point – a coordinate point
+   * Color – as you see it on the screen
+   * Shape – what’s common for all shapes in our graphics/GUI view of the world

The last example, Shape, is different from the rest in that it is a generalization, a purely abstract notion. We never see just a shape on the screen; we see a particular shape, such as a line or a hexagon. You’ll find that reflected in the definition of our types: try to make a Shape variable and the compiler will stop you.

The set of our graphics interface classes is a library; the classes are meant to be used together and in combination. They are meant to be used as examples to