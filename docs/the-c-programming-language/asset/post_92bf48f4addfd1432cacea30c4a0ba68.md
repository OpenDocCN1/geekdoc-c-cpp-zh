
```cpp
#include <typeinfo>

void g(Component* p)
{
    cout << typeid(p).name();
}
```

The character representation of a class's name is implementation-defined. This C-style string resides in memory owned by the system, so the programmer should not attempt to `delete[]` it.

### 22.5.1 Extended Type Information

A `type_info` object contains only minimal information. Therefore, finding the exact type of an object is often just the first step to acquiring and using more detailed information about that type.

Consider how an implementation or a tool could make information about types available to users at run time. Suppose I have a tool that generates descriptions of object layouts for each class used. I can put these descriptors into a `map` to allow user code to find the layout information:

```cpp
#include <typeinfo>

map<string, Layout> layout_table;

void f(B* p)
{
    Layout& x = layout_table[typeid(*p).name()]; // find the Layout based on *p's name
    // ... use x ...
}
```

The resulting data structure looks like this:

![](img/5a770be110e10d07c9c365ae98349a20_674_0.png)

Someone else might provide a completely different kind of information:

```cpp
unordered_map<type_index, Icon> icon_table;    // §31.4.3.2

void g(B* p)
{
    Icon& i = icon_table[type_index(typeid(*p))];
    // ... use i ...
}
```

The `type_index` is a standard-library type for comparing and hashing `type_info` objects (§35.5.4).

The resulting data structure looks like this:

![](img/5a770be110e10d07c9c365ae98349a20_675_0.png)

Associating typeids with information without modifying system headers allows several people or tools to associate different information with types independently of each other. This is important because the likelihood that someone can come up with a single set of information that satisfies every user is close to zero.

### 22.6 Uses and Misuses of RTTI

We should use explicit run-time type information only when necessary. Static (compile-time) checking is safer, implies less overhead, and – where applicable – leads to better-structured programs. Interfaces based on virtual functions combine static type checking with a run-time lookup in a way that gives both type safety and flexibility. However, programmers sometimes overlook these alternatives and use RTTI where it is unsuitable. For example, RTTI can be used to write thinly disguised switch-statements:

*If misuse of run-time type information:*

```cpp
void rotate(const Shape& r)
{
    if (typeid(r) == typeid(Circle)) {
        // do nothing
    }
    else if (typeid(r) == typeid(Triangle)) {
        // ... rotate triangle ...
    }
    else if (typeid(r) == typeid(Square)) {
        // ... rotate square ...
    }
    // ...
}
```

Using dynamic_cast rather than typeid would improve this code only marginally. Either way, this code is syntactically ugly and also inefficient in that it performs an expensive operation repeatedly.

Unfortunately, this is not a strawman example; such code really does get written. For many people trained in languages without equivalents to class hierarchies and virtual functions, there is an almost irresistible urge to organize software as a set of switch-statements. This urge should usually be resisted. Use virtual functions (§3.2.3, §20.3.2) rather than RTTI to handle most cases when run-time discrimination based on type is needed.

Many examples of proper use of RTTI arise when some service code is expressed in terms of one class and a user wants to add functionality through derivation. The use of val_box in §22.2 is an example of this. If the user is willing and able to modify the definitions of the library classes, say BBwindow, then the use of RTTI can be avoided; otherwise, it is needed. Even if the user is willing to modify the base classes (e.g., to add a virtual function), such modification may cause its own problems. For example, it may be necessary to introduce dummy implementations of virtual functions in classes for which those functions are not needed or not meaningful. A use of RTTI to implement a simple object I/O system can be found in §22.2.4.

For people with a background in languages that rely heavily on dynamic type checking, such as Smalltalk, pre-generics Java, or Lisp, it is tempting to use RTTI in conjunction with overly general types. Consider:

```cpp
// misuse of run-time type information:

class Object {  // polymorphic
    // ...
};

class Container : public Object {
public:
    void put(Object*);
    Object* get();
    // ...
};

class Ship : public Object { /* ... */ };

Ship* f(Ship* ps, Container* c)
{
    c->put(ps);                    // put the Ship into the container
    // ...
    Object* p = c->get();          // retrieve an Object from the container
    if (Ship* q = dynamic_cast<Ship*>(p)) {  // run-time check that the Object is a Ship
        return q;
    }
    else {
        // ... do something else (typically, error handling) ...
    }
}
```

Here, class Object is an unnecessary implementation artifact. It is overly general because it does not correspond to an abstraction in the application domain and forces the application programmer to use an implementation-level abstraction (Object). Problems of this kind are often better solved by using container templates that hold only a single kind of pointer:

```cpp
Ship* f(Ship* ps, vector<Ship*>& c)
{
    c.push_back(ps);        // put the Ship into the container
    // ...
    return c.pop_back();    // retrieve a Ship from the container
}
```

This style of code is less error-prone (better statically type checked) and less verbose than a pure-`Object`-based alternative. Combined with the use of virtual functions, this technique handles most cases. In a template, a template argument `T` takes the place of `Object` and enables static type checking (§27.2).

### 22.7 Advice

- [1] Use virtual functions to ensure that the same operation is performed independently of which interface is used for an object; §22.1.
- [2] Use `dynamic_cast` where class hierarchy navigation is unavoidable; §22.2.
- [3] Use `dynamic_cast` for type-safe explicit navigation of a class hierarchy; §22.2.1.
- [4] Use `dynamic_cast` to a reference type when failure to find the required class is considered a failure; §22.2.1.1.
- [5] Use `dynamic_cast` to a pointer type when failure to find the required class is considered a valid alternative; §22.2.1.1.
- [6] Use double dispatch or the visitor pattern to express operations on two dynamic types (unless you need an optimized lookup); §22.3.1.
- [7] Don’t call virtual functions during construction or destruction; §22.4.
- [8] Use `typeid` to implement extended type information; §22.5.1.
- [9] Use `typeid` to find the type of an object (and not to find an interface to an object); §22.5.
- [10] Prefer virtual functions to repeated `switch`-statements based on `typeid` or `dynamic_cast`; §22.6.

This page intentionally left blank

## 23 Templates

> *Your quote here.*
> – B. Stroustrup

- Introduction and Overview
- A Simple String Template
  - Defining a Template; Template Instantiation
- Type Checking
  - Type Equivalence; Error Detection
- Class Template Members
  - Data Members; Member Functions; Member Type Aliases; `static` Members; Member Types; Member Templates; Friends
- Function Templates
  - Function Template Arguments; Function Template Argument Deduction; Function Template Overloading
- Template Aliases
- Source Code Organization
  - Linkage
- Advice

### 23.1 Introduction and Overview

Templates provide direct support for generic programming (§3.4) in the form of programming using types as parameters. The C++ template mechanism allows a type or a value to be a parameter in the definition of a class, a function, or a type alias. Templates provide a straightforward way to represent a wide range of general concepts and simple ways to combine them. The resulting classes and functions can match handwritten, less general code in run-time and space efficiency.

A template depends only on the properties that it actually uses from its parameter types and does not require types used as arguments to be explicitly related. In particular, the argument types
