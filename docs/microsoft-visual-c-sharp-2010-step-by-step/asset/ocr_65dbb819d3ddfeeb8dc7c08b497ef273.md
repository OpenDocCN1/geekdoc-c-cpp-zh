So, how do you access these methods? The answer is that you reference the Horse object through the appropriate interface, like this:

```
Horse horse = new Horse();
...
IJourney journeyHorse = horse;
int legsInJourney = journeyHorse.NumberOfLegs();
LandBound landBoundHorse = horse;
int legsOnHorse = landBoundHorse.NumberOfLegs();
```

I recommend explicitly implementing interfaces when possible.

# Interface Restrictions

The essential idea to remember is that an interface never contains any implementation. The following restrictions are natural consequences of this:

+   - You're not allowed to define any fields in an interface, not even static ones. A field is an implementation detail of a class or structure.
+   - You're not allowed to define any constructors in an interface. A constructor is also considered to be an implementation detail of a class or structure.
+   - You're not allowed to define a destructor in an interface. A destructor contains the statements used to destroy an object instance. (Destructors are described in Chapter 14, “Using Garbage Collection and Resource Management.”)
+   - You cannot specify an access modifier for any method. All methods in an interface are implicitly public.
+   - You cannot nest any types (such as enumerations, structures, classes, or interfaces) inside an interface.
+   - An interface is not allowed to inherit from a structure or a class, although an interface can inherit from another interface. Structures and classes contain implementation; if an interface were allowed to inherit from either, it would be inheriting some implementation.

# Defining and Using Interfaces

In the following exercises, you will define and implement interfaces that constitute part of a simple graphical drawing package. You will define two interfaces called IDraw and IColor, and you will define classes that implement them. Each class will define a shape that can be drawn on a canvas that enables you to draw lines, text, and shapes.) (A canvas is a WPF control that enables you to draw lines, text, and shapes.)