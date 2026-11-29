
intersect and just write the code skeleton for selecting the right functions.

First we define Shape with a function for intersection:

```cpp
class Circle;
class Triangle;
class Shape {
public:
    virtual bool intersect(const Shape&) const = 0;
    virtual bool intersect(const Circle&) const = 0;
    virtual bool intersect(const Triangle&) const = 0;
};
```

Next we need to define Circle and Triangle to override those virtual functions:

```cpp
class Circle : public Shape {
public:
    bool intersect(const Shape&) const override;
    virtual bool intersect(const Circle&) const override;
    virtual bool intersect(const Triangle&) const override;
};
```

```cpp
class Triangle : public Shape {
public:
    bool intersect(const Shape&) const override;
    virtual bool intersect(const Circle&) const override;
    virtual bool intersect(const Triangle&) const override;
};
```

Now each class can handle all possible classes in the Shape hierarchy, so we just have to decide what should be done for each combination:

```cpp
bool Circle::intersect(const Shape& s) const { return s.intersect(*this); }
bool Circle::intersect(const Circle&) const { cout << "intersect(circle,circle)\n"; return true; }
bool Circle::intersect(const Triangle&) const { cout << "intersect(circle,triangle)\n"; return true; }
bool Triangle::intersect(const Shape& s) const { return s.intersect(*this); }
bool Triangle::intersect(const Circle&) const { cout << "intersect(triangle,circle)\n"; return true; }
bool Triangle::intersect(const Triangle&) const { cout << "intersect(triangle,triangle)\n"; return true; }
```

The interesting functions here are Circle::intersect(const Shape&) and Triangle::intersect(const Shape&). These need to handle a Shape& argument because that argument must refer to a derived class. The trick/technique is to simply do a virtual call with the arguments in the reverse order.

That done, we are in one of the four functions that can actually do an intersection calculation.

We can test this by making a vector of all pairs of Shape* values and calling intersect() for those:

```cpp
void test(Triangle& t, Circle& c)
{
    vector<pair<Shape*, Shape*>> vs { {&t,&t}, {&t,&c}, {&c,&t}, {&c,&c} };
    for (auto p : vs)
        p.first->intersect(*p.second);
}
```

Using Shape*s ensures that we rely on run-time resolution of the types. We get:

- intersect(triangle,triangle)
- intersect(triangle,circle)
- intersect(circle,triangle)
- intersect(circle,circle)

If you consider this elegant, you need to raise your standards, but it gets the task done. As the class hierarchy grows, the need for virtual functions grows exponentially. That is not acceptable in most cases. Expanding this to three or more arguments is trivial, but tedious. Worst of all, each new operation and each new derived class require a modification to every class in the hierarchy: this double-dispatch technique is highly intrusive. Ideally, I would have preferred a simple intercept(Shape&,Shape&) function with overriders specified for the desired combinations of particular shapes. That is possible [Pirkelbauer,2009], but not in C++11.

## Section 22.3.1 Double Dispatch

The awkwardness of double dispatch does not make the problem it is trying to address less important. It is not unusual to want an action, such as intersect(x,y), that depends on the types of two (or more) operands. Workarounds abound. For example, finding the intersection of rectangles is simple and efficient. So, for many applications, people have found it sufficient to define a “bounding box” for each shape and then calculate intersections on bounding boxes. For example:

```cpp
class Shape {
public:
    virtual Rectangle box() const = 0;
    // the rectangle encloses the shape
    // ...
};
class Circle : public Shape {
public:
    Rectangle box() const override;
    // ...
};
class Triangle : public Shape {
public:
    Rectangle box() const override;
    // ...
};
```

```cpp
bool intersect(const Rectangle&, const Rectangle&);
// simple to calculate
```

```cpp
bool intersect(const Shape& s1, const Shape& s2)
{
    return intersect(s1.box(), s2.box());
}
```

Another technique is to precompute a lookup table for combinations of types [Stroustrup,1994]:

```cpp
bool intersect(const Shape& s1, const Shape& s2)
{
    auto i = index(typeid(s1), typeid(s2));
    return intersect_tbl[i](s1, s2);
}
```

Variations of this idea are widely used. Many variants use precomputed values stored in objects to speed up type identification (§27.4.2).

## 22.3.2 Visitors

The visitor pattern [Gamma,1994] is a partial solution to the exponential growth of virtual functions and overriders and the unpleasant intrusiveness of the (too) simple double-dispatch technique.

Consider how to apply two (or more) operations to every class in a class hierarchy. Basically, we will do a double dispatch for a hierarchy of nodes and a hierarchy of operations to select the correct operation for the correct node. The operations are called visitors; here they are defined in classes derived from class Visitor. The nodes are a hierarchy of classes with a virtual function accept() that takes Visitor& v. For this example, I use a hierarchy of Nodes that describe language constructs, as is common in tools based on abstract syntax trees (ASTs):

```cpp
class Visitor;
class Node {
public:
    virtual void accept(Visitor&) = 0;
};
class Expr : public Node {
public:
    void accept(Visitor&) override;
};
class Stmt : public Node {
public:
    void accept(Visitor&) override;
};
```

So far, so good: the Node hierarchy simply provides a virtual function accept() that takes a Visitor& argument representing what should be done to a Node of a given type.

I do not use const here, because in general an operation from a **Visitor** may update either the Node “visited” or the Visitor itself.

Now the Node’s accept() performs the double-dispatch trick and passes the Node itself to the Visitor’s accept():

```cpp
void Expr::accept(Visitor& v) { v.accept(*this); }
```

```cpp
void Stmt::accept(Visitor& v) { v.accept(*this); }
```

The Visitor declares a set of operations:

```cpp
class Visitor {
public:
    virtual void accept(Expr&) = 0;
    virtual void accept(Stmt&) = 0;
};
```

We can then define sets of operations by deriving from **Visitor** and overriding its accept() functions.

For example:

```cpp
class Do1_visitor : public Visitor {
public:
    void accept(Expr&) { cout << "do1 to Expr\n"; }
    void accept(Stmt&) { cout << "do1 to Stmt\n"; }
};
```

```cpp
class Do2_visitor : public Visitor {
public:
    void accept(Expr&) { cout << "do2 to Expr\n"; }
    void accept(Stmt&) { cout << "do2 to Stmt\n"; }
};
```

We can test by making a vector of pairs of pointers to ensure that run-time type resolution is used:

```cpp
void test(Expr& e, Stmt& s)
{
    vector<pair<Node*, Visitor*>> vn { {&e,&do1}, {&s,&do1}, {&e,&do2}, {&s,&do2} };
    for (auto p : vn)
        p.first->accept(*p.second);
}
```

We get:

- do1 to Expr
- do1 to Stmt
- do2 to Expr
- do2 to Stmt

As opposed to the simple double dispatch, the visitor pattern is heavily used in real-world programming. It is only mildly intrusive (the accept() function), and many variations on the basic idea are used. However, many operations on class hierarchies are hard to express as visitors. For example, an operation that needs access to multiple nodes of different types in a graph cannot be trivially implemented as a visitor. So, I consider the visitor pattern an inelegant workaround. Alternatives exist, for example, [Solodkyy,2012], but not in plain C++11.

Most alternatives to visitors in C++ are based on the idea of explicit iteration over a homogeneous data structure (e.g., a vector or a graph of nodes containing pointers to polymorphic types).

At each element or node, a call of a virtual function can perform the desired operation, or some optimization based on stored data can be applied (e.g., see §27.4.2).

## 22.4 Construction and Destruction

A class object is more than simply a region of memory (§6.4). A class object is built from “raw memory” by its constructors, and it reverts to “raw memory” as its destructors are executed. Construction is bottom-up, destruction is top-down, and a class object is an object to the extent that it has been constructed or destroyed. This order is necessary to ensure that an object is not accessed before it has been initialized. It is unwise to try to access base and member objects early or out of order through “clever” pointer manipulation (§17.2.3). The order of construction and destruction is reflected in the rules for RTTI, exception handling (§13.3), and virtual functions (§20.3.2).

It is unwise to rely on details of the order of construction and destruction, but you can observe that order by calling virtual functions, dynamic_cast (§22.2), or typeid (§22.5) at a point where the object isn’t complete. At such a point in a constructor, the (dynamic) type of the object reflects only what is constructed so far. For example, if the constructor for Component in the hierarchy from §22.2.2 calls a virtual function, it will invoke a version defined for Storable or Component, but not one from Receiver, Transmitter, or Radio. At that point of construction, the object isn’t yet a
