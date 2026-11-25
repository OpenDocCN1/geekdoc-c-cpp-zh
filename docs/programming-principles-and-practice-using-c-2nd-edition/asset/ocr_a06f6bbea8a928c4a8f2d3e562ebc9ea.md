```
```cpp
class D2 : public B {
public:
    void f() override;
    // no g()
};
D2 d2; // error: D2 is (still) abstract
```
```

```
```cpp
class D3 : public D2 {
public:
    void g() override;
};
D3 d3; // OK
```
```

Classes with pure virtual functions tend to be pure interfaces; that is, they tend to have no data members (the data members will be in the derived classes) and consequently have no constructors (if there are no data members to initialize, a constructor is unlikely to be needed).

# 14.4 Benefits of object-oriented programming

When we say that Circle is derived from Shape, or that Circle is a kind of Shape, we do so to obtain (either or both)

+   - Interface inheritance: A function expecting a Shape (usually as a reference argument) can accept a Circle (and can use a Circle through the interface provided by Shape).

+   - Implementation inheritance: When we define Circle and its member functions, we can take advantage of the facilities (such as data and member functions) offered by Shape.

A design does not provide interface inheritance (that is, a design for which an object of a derived class cannot be used as an object of its public base class) is a poor and error-prone design. For example, we might define a class called Never_do_this with Shape as its public base. Then we could override Shape::draw() first() with a function that didn't draw the shape, but instead moved its center 100 pixels to the left. That “design” is fatally flawed because even though Never_do_this