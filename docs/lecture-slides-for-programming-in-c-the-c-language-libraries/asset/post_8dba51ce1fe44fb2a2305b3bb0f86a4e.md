
## Problematic Code with Non-Virtual Destructor

```cpp
class Base {
public:
    Base() {}
    ~Base() {} // non-virtual destructor
    // ...
};

class Derived : public Base {
public:
    Derived() : buffer_(new char[10'000]) {}
    ~Derived() { delete[] buffer_; }
    // ...
private:
    char* buffer_;
};

void process(Base* bp) {
    // ...
    delete bp; // always invokes only Base::~Base
}

int main() {
    process(new Base);
    process(new Derived); // leaks memory
}
```

```cpp
1 class Base {
2 public:
3     Base() {}
4     virtual ~Base() {} // virtual destructor
5     // ...
6 };
7
8 class Derived : public Base {
9 public:
10     Derived() : buffer_(new char[10'000]) {}
11     ~Derived() { delete[] buffer_; }
12     // ...
13 private:
14     char* buffer_;
15 };
16
17 void process(Base* bp) {
18     // ...
19     delete bp; // invokes destructor polymorphically
20 }
21
22 int main() {
23     process(new Base);
24     process(new Derived);
25 }
```

## Preventing Creation of Derived Classes

- in some situations, may want to prevent deriving from class
- language provides means for accomplishing this
- in class/struct declaration, after name of class can add keyword **final** to prevent deriving from class
- example:

```cpp
class Widget final { /* ... */ };
class Gadget : public Widget { /* ... */ };
// ERROR: cannot derive from Widget
```

- might want to prevent deriving from class with destructor that is not virtual
- preventing derivation can sometimes also facilitate better compiler optimization (e.g., via devirtualization)
- might want to prevent derivation so that objects can be copied safely without fear of slicing

## Covariant Return Type

- in some special cases, language allows relaxation of rule that type of overriding function f must be same as type of virtual function f overrides
- in particular, requirement that return type be same is relaxed
- return type of derived-class function is permitted to be type derived (directly or indirectly) from return type of base-class function
- this relaxation of return type more formally known as covariant return type
- case of pointer return type: if original return type B*, return type of overriding function may be D*, provided B is public base of D (i.e., may return pointer to more derived type)
- case of reference return type: if original return type B& (or B&&), return type of overriding function may be D& (or D&&), provided B is public base of D (i.e., may return reference to more derived type)
- covariant return type can sometimes be exploited in order to avoid need for type casts

```cpp
class Base {
public:
    virtual Base* clone() const {
        return new Base(*this);
    }
    // ...
};

class Derived : public Base {
public:
    // use covariant return type
    Derived* clone() const override {
        return new Derived(*this);
    }
    // ...
};

int main() {
    Derived* d = new Derived;
    Derived* d2 = d->clone();
    // OK: return type is Derived*
    // without covariant return type, would need cast:
    // Derived* d2 = static_cast<Derived*>(d->clone());
}
```

- sometimes desirable to require derived class to override virtual function
- pure virtual function: virtual function that must be overridden in every derived class
- to declare virtual function as pure, add “= 0” at end of declaration
- example:

```cpp
class Widget {
public:
    virtual void doStuff() = 0; // pure virtual
    // ...
};
```

- pure virtual function can still be defined, although likely only useful in case of virtual destructor

- class with one or more pure virtual functions called abstract class
- cannot directly instantiate objects of abstract class (can only use them as base class objects)
- class that derives from abstract class need not override all of its pure virtual methods
- class that does not override all pure virtual methods of abstract base class will also be abstract
- most commonly, abstract classes have no state (i.e., data members) and used to provide interfaces, which can be inherited by other classes
- if class has no pure virtual functions and abstract class is desired, can make destructor pure virtual (but must provide definition of destructor since invoked by derived classes)

## Abstract Class Example

```cpp
#include <cmath>

class Shape {
public:
    virtual bool isPolygon() const = 0;
    virtual float area() const = 0;
    virtual ~Shape() {};
};

class Rectangle : public Shape {
public:
    Rectangle(float w, float h) : w_(w), h_(h) {}
    bool isPolygon() const override {return true;}
    float area() const override {return w_ * h_;}

private:
    float w_; // width of rectangle
    float h_; // height of rectangle
};

class Circle : public Shape {
public:
    Circle(float r) : r_(r) {}
    float area() const override {return M_PI * r_ * r_;}
    bool isPolygon() const override {return false;}

private:
    float r_; // radius of circle
};
```

```cpp
class Abstract {
public:
    virtual ~Abstract() = 0; // pure virtual destructor
    // ... (no other virtual functions)
};

inline Abstract::~Abstract()
{ /* possibly empty */ }
```

## The dynamic_cast Operator

- often need to upcast and downcast (as well as cast sideways) in inheritance hierarchy
- dynamic_cast can be used to safely perform type conversions on pointers and references to classes
- syntax: dynamic_cast<T>(expr)
- types involved must be polymorphic (i.e., have at least one virtual function)
- inspects run-time information about types to determine whether cast can be safely performed
- if conversion is valid (i.e., expr can validly be cast to T), casts expr to type T and returns result
- if conversion is not valid, cast fails
- if expr is of pointer type, nullptr is returned upon failure
- if expr is of reference type, std::bad_cast exception is thrown upon failure (where exceptions are discussed later)

```cpp
#include <cassert>

class Base {
public:
    virtual void doStuff() { /* ... */ };
    // ...
};

class Derived1 : public Base { /* ... */ };
class Derived2 : public Base { /* ... */ };

bool isDerived1(Base& b) {
    return dynamic_cast<Derived1*>(&b) != nullptr;
}

int main() {
    Base b;
    Derived1 d1;
    Derived2 d2;
    assert(isDerived1(b) == false);
    assert(isDerived1(d1) == true);
    assert(isDerived1(d2) == false);
}
```

## Cost of Run-Time Polymorphism

- typically, run-time polymorphism does not come without run-time cost in terms of both time and memory
- in some contexts, cost can be significant
- typically, virtual functions implemented using virtual function table
- each polymorphic class has virtual function table containing pointers to all virtual functions for class
- each polymorphic class object has pointer to virtual function table
- memory cost to store virtual function table and pointer to table in each polymorphic object
- in most cases, impossible for compiler to inline virtual function calls since function to be called cannot be known until run time
- each virtual function call is made through pointer, which adds overhead

- when derived type known at compile time, may want behavior similar to virtual functions but without run-time cost (by performing binding at compile time instead of run time)
- can be achieved with technique known as curiously-recurring template pattern (CRTP)
- class Derived derives from class template instantiation using Derived itself as template argument
- example:

```cpp
template <class Derived>
class Base {
  // ...
};

class Derived : public Base<Derived> {
  // ...
};
```

```cpp
#include <iostream>

template <class Derived>
class Base {
public:
    void interface() {
        std::cout << "Base::interface called\n";
        static_cast<Derived*>(this)->implementation();
    }
    // ...
};

class Derived : public Base<Derived> {
public:
    void implementation() {
        std::cout << "Derived::implementation called\n";
    }
    // ...
};

int main() {
    Derived d;
    d.interface();
    // calls Base::interface which, in turn, calls
    // Derived::implementation
    // no virtual function call, however
}
```
