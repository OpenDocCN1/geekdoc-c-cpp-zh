if Rectangle inherits from Shape, and Shape has three pure virtual functions, Rectangle must override all three or it, too, will be an ADT.

A virtual function is declared to be abstract by writing = 0 after the function declaration, as in this statement:

```
virtual long getArea() = 0;
```

Here's a rewrite of the Shape class to be an abstract data type:

```
class Shape
{
public:
    Shape() { }
    virtual ~Shape() { }
    virtual long getArea() = 0;
    virtual long getPerim() = 0;
    virtual void draw() = 0;
private:
};
```

If this definition of Shape were substituted in lines 3–11 of Listing 18.3, it would become impossible to make an object of class Shape.

# Implementing Pure Virtual Functions

Typically, the pure virtual functions in an abstract base class are never implemented. Because no objects of that type are ever created, there is no reason to provide implementations, and the ADT works purely as the definition of an interface to objects that derive from it.

It is possible, however, to provide an implementation to a pure virtual function. The function can then be called by objects derived from the ADT, perhaps to provide common functionality to all the overridden functions.

The Shape2 program in Listing 18.4 defines Shape as an ADT and includes an implementation for the pure virtual function draw(). The Circle class overrides draw(), as it must, and then chains up to the base class function for additional functionality.

In this example, the additional functionality is simply an additional message displayed. A more robust graphical class could set up a shared drawing mechanism, perhaps setting up a window that all derived classes will use.

# LISTING 18.4 The Full Text of Shape2.cpp

```
1: #include <iostream>
2:
3: class Shape
4: {
```