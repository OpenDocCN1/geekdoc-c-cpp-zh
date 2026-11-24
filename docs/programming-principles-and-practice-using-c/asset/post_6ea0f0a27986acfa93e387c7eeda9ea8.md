
- Protected: If a member is protected, its name can be used only by members of the class in which it is declared and members of classes derived from that.
- Public: If a member is public, its name can be used by all functions.

Or graphically:

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_531_0.png)

A base can also be private, protected, or public:

- If a base of class D is private, its public and protected member names can be used only by members of D.
- If a base of class D is protected, its public and protected member names can be used only by members of D and members of classes derived from D.
- If a base is public, its name can be used by all functions.

These definitions ignore the concept of "friend" and a few minor details, which are beyond the scope of this book. If you want to become a language lawyer you need to study Stroustrup, The Design and Evolution of C++ and The C++ Programming Language, and the 2003 ISO C++ standard. We don't recommend becoming a language lawyer (someone knowing every little detail of the language definition); being a programmer (a software developer, an engineer, a user, whatever you prefer to call someone who actually uses the language) is much more fun and typically much more useful to society.

## 14.3.5 Pure virtual functions

An abstract class is a class that can be used only as a base class. We use abstract classes to represent concepts that are abstract; that is, we use abstract classes for concepts that are generalizations of common characteristics of related entities. Thick books of philosophy have been written trying to precisely define abstract concept (or abstraction or generalization or ...). However you define it philosophically, the notion of an abstract concept is immensely useful. Examples are "animal" (as opposed to any particular kind of animal), “device driver” (as opposed to the driver for any particular kind of device), and “publication” (as opposed to any particular kind of book or magazine). In programs, abstract classes usually define interfaces to groups of related classes (class hierarchies).

In §14.2.1, we saw how to make a class abstract by declaring its constructor protected. There is another – and much more common – way of making a class abstract: state that one or more of its virtual functions needs to be overridden in a derived class. For example:

```
class B { // abstract base class
public:
    virtual void f() = 0; // pure virtual function
    virtual void g() = 0;
};
```

```
B b; // error: B is abstract
```

The curious =0 notation says that the virtual functions B::f() and B::g() are “pure”; that is, they must be overridden in some derived class. Since B has pure virtual functions, we cannot create an object of class B. Overriding the pure virtual functions solves this “problem”:

```
class D1 : public B {
public:
    void f();
    void g();
};
```

```
D1 d1; // OK
```

Note that unless all pure virtual functions are overridden, the resulting class is still abstract:

```
class D2 : public B {
public:
    void f(); // no g()
};
```

```
D2 d2; // error: D2 is (still) abstract
```

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_532_0.png)

```
class D3 : public D2 {
public:
    void g();
};
D3 d3; // ok
```

Classes with pure virtual functions tend to be pure interfaces; that is, they tend to have no data members (the data members will be in the derived classes) and consequently have no constructors (if there are no data members to initialize, a constructor is unlikely to be needed).

## 14.4 Benefits of object-oriented programming

When we say that Circle is derived from Shape, or that Circle is a kind of Shape, we do so to obtain (either or both)

- Interface inheritance: A function expecting a Shape (usually as a reference argument) can accept a Circle (and can use a Circle through the interface provided by Shape).
- Implementation inheritance: When we define Circle and its member functions, we can take advantage of the facilities (such as data and member functions) offered by Shape.

A design that does not provide interface inheritance (that is, a design for which an object of a derived class cannot be used as an object of its public base class) is a poor and error-prone design. For example, we might define a class called Never_do_this with Shape as its public base. Then we could override Shape::draw() with a function that didn't draw the shape, but instead moved its center 100 pixels to the left. That "design" is fatally flawed because even though Never_do_this provides the interface of a Shape, its implementation does not maintain the semantics (meaning, behavior) required of a Shape. Never do that!

Interface inheritance gets its name because its benefits come from code using the interface provided by a base class ("an interface"; here, Shape) and not having to know about the derived classes ("implementations"; here, classes derived from Shape).

Implementation inheritance gets its name because the benefits come from the simplification in the implementation of derived classes (e.g., Circle) provided by the facilities offered by the base class (here, Shape).

Note that our graphics design critically depends on interface inheritance: the "graphics engine" calls Shape::draw() which in turn calls Shape's virtual function draw_lines() to do the real work of putting images on the screen. Neither the "graphics engine" nor indeed class Shape knows which kinds of shapes exist. In particular, our "graphics engine" (FLTK plus the operating system's graphics facilities) was written and compiled years before our graphics classes! We just define particular shapes and attach() them to Windows as Shapes (Window::attach() takes a Shape& argument; see §E.3). Furthermore, since class Shape doesn't know about your graphics classes, you don't need to recompile Shape each time you define a new graphics interface class.

In other words, we can add new Shapes to a program without modifying existing code. This is a holy grail of software design/development/maintenance: extension of a system without modifying it. There are limits to which changes we can make without modifying existing classes (e.g., Shape offers a rather limited range of services), and the technique doesn't apply well to all programming problems (see, for example, Chapters 17–19 where we define vector; inheritance has little to offer for that). However, interface inheritance is one of the most powerful techniques for designing and implementing systems that are robust in the face of change.

Similarly, implementation inheritance has much to offer, but it is no panacea. By placing useful services in Shape, we save ourselves the bother of repeating work over and over again in the derived classes. That can be most significant in real-world code. However, it comes at the cost that any change to the interface of Shape or any change to the layout of the data members of Shape necessitates a recompilation of all derived classes and their users. For a widely used library, such recompilation can be simply infeasible. Naturally, there are ways of gaining most of the benefits while avoiding most of the problems; see §14.3.5.

## Drill

Unfortunately, we can't construct a drill for the understanding of general design principles, so here we focus on the language features that support object-oriented programming.

- 1. Define a class B1 with a virtual function vf() and a non-virtual function f(). Define both of these functions within class B1. Implement each function to output its name (e.g. "B1::vf()"). Make the functions public. Make a B1 object and call each function.
- 2. Derive a class D1 from B1 and override vf(). Make a D1 object and call vf() and f() for it.
- 3. Define a reference to B1 (a B1&) and initialize that to the D1 object you just defined. Call vf() and f() for that reference.
- 4. Now define a function called f() for D1 and repeat 1–3. Explain the results.
- 5. Add a pure virtual function called pvf() to B1 and try to repeat 1–4. Explain the result.
- 6. Define a class D2 derived from D1 and override pvf() in D2. Make an object of class D2 and invoke f(), vf(), and pvf() for it.
