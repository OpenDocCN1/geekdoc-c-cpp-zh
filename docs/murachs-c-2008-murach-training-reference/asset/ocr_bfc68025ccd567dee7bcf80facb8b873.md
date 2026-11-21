# # How to work with interfaces

C++ supports a special type of coding element known as an *interface*. In the topics that follow, you'll learn how to work with interfaces.

# ## An introduction to interfaces

An interface is similar to an abstract class as shown in figure 15-1. Abstract classes and interfaces can both include one or more members that aren't implemented. In the case of an abstract class, the implementation for these members must be provided by any derived class that inherits the abstract class. Similarly, the implementation for the members of an interface must be included in any class that *implements* the interface. The difference is that an interface can't include an implementation for any of its members, but an abstract class can.

Although a C++ class can inherit only one class (abstract or not), it can implement more than one interface. The examples in this figure show how a simple interface is declared and implemented by a class. The first example shows the declaration for a custom interface named IDisplayable. This interface includes a single method named GetDisplayText that allows an object to return a string that can be used to display the object. Any class that implements the IDisplayable interface must provide an implementation of the GetDisplayText method.

The second example shows a simplified version of a Product class that implements the IDisplayable interface. Here, you can see that the class statement for the Product class lists IDisplayable as an interface that's implemented by the class. Then, the class provides an implementation of the GetDisplayText method that returns a string that contains all three fields of the Product class.

The third example shows that a Product object that implements the IDisplayable interface can be stored in a variable of the IDisplayable type. In other words, an object created from a Product class that implements the IDisplayable interface is both a Product object and an IDisplayable object. As a result, you can use this object anywhere an IDisplayable object is expected.

In this figure, the interface name begins with the capital letter I. Although that's not a requirement, it's a coding convention that's followed by all the interfaces in the .NET Framework, and it helps you distinguish between interfaces and classes. So when you create your own interfaces, we recommend that you follow this coding convention.