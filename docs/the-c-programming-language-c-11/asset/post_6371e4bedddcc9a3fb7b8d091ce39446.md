
simple aggregates of built-in types. Alternatively, lack of suitable “small efficient types” in an application can lead to gross run-time and space inefficiencies when overly general and expensive classes are used.

## 16.4 Advice

- [1] Represent concepts as classes; §16.1.
- [2] Separate the interface of a class from its implementation; §16.1.
- [3] Use public data (structs) only when it really is just data and no invariant is meaningful for the data members; §16.2.4.
- [4] Define a constructor to handle initialization of objects; §16.2.5.
- [5] By default declare single-argument constructors explicit; §16.2.6.
- [6] Declare a member function that does not modify the state of its object const; §16.2.9.
- [7] A concrete type is the simplest kind of class. Where applicable, prefer a concrete type over more complicated classes and over plain data structures; §16.3.
- [8] Make a function a member only if it needs direct access to the representation of a class; §16.3.2.
- [9] Use a namespace to make the association between a class and its helper functions explicit; §16.3.2.
- [10] Make a member function that doesn’t modify the value of its object a const member function; §16.2.9.1.
- [11] Make a function that needs access to the representation of a class but needn’t be called for a specific object a static member function; §16.2.12.

*This page intentionally left blank*

## Construction, Cleanup, Copy, and Move

> Ignorance more frequently begets confidence than does knowledge.
> – Charles Darwin

- Introduction
- Constructors and Destructors
  - Constructors and Invariants; Destructors and Resources; Base and Member Destructors;
  - Calling Constructors and Destructors; virtual Destructors
- Class Object Initialization
  - Initialization Without Constructors; Initialization Using Constructors; Default Constructors;
  - Initializer-List Constructors
- Member and Base Initialization
  - Member Initialization; Base Initializers; Delegating Constructors; In-Class Initializers; static Member Initialization
- Copy and Move
  - Copy; Move
- Generating Default Operations
  - Explicit Defaults; Default Operations; Using Default Operations; deleted Functions
- Advice

## 17.1 Introduction

This chapter focuses on technical aspects of an object’s “life cycle”: How do we create an object, how do we copy it, how do we move it around, and how do we clean up after it when it goes away? What are proper definitions of “copy” and “move”? For example:

```
string ident(string arg)    // string passed by value (copied into arg)
{
    return arg;             // return string (move the value of arg out of ident()) to a caller
}
```

```
int main()
{
    string s1 {"Adams"};    // initialize string (construct in s1).
    s1 = ident(s1);         // copy s1 into ident
    // move the result of ident(s1) into s1;
    // s1's value is "Adams".

    string s2 {"Pratchett"}; // initialize string (construct in s2)
    s1 = s2;                // copy the value of s2 into s1
    // both s1 and s2 have the value "Pratchett".
}
```

Clearly, after the call of ident(), the value of s1 ought to be "Adams". We copy the value of s1 into the argument arg, then we move the value of arg out of the function call (back) into s1. Next, we construct s2 with the value "Pratchett" and copy it into s1. Finally, at the exit from main() we destroy the variables s1 and s2. The difference between move and copy is that after a copy two objects must have the same value, whereas after a move the source of the move is not required to have its original value. Moves can be used when the source object will not be used again. They are particularly useful for implementing the notion of moving a resource (§3.2.1.2, §5.2).

Several functions are used here:

- A copy constructor initializing a string with a string literal (used for s1 and s2)
- A copy constructor copying a string (into the function argument arg)
- A move constructor moving the value of a string (from arg out of ident()) into a temporary variable holding the result of ident(s1)
- A move assignment moving the value of a string (from the temporary variable holding the result of ident(s1) into s1)
- A copy assignment copying a string (from s2 into s1)
- A destructor releasing the resources owned by s1 and s2, and the temporary variable holding the result of ident(s1)

An optimizer can eliminate some of this work. For example, in this simple example the temporary variable is typically eliminated. However, in principle, these operations are executed.

Constructors, copy and move assignment operations, and destructors directly support a view of lifetime and resource management. An object is considered an object of its type after its constructor completes, and it remains an object of its type until its destructor starts executing. The interaction between object lifetime and errors is explored further in §13.2 and §13.3. In particular, this chapter doesn't discuss the issue of half-constructed and half-destroyed objects.

Construction of objects plays a key role in many designs. This wide variety of uses is reflected in the range and flexibility of the language features supporting initialization.

Constructors, destructors, and copy and move operations for a type are not logically separate. We must define them as a matched set or suffer logical or performance problems. If a class X has a destructor that performs a nontrivial task, such as free-store deallocation or lock release, the class is likely to need the full complement of functions:

```
class X {
X(Sometype); // "ordinary constructor". create an object
X(); // default constructor
X(const X&); // copy constructor
X(X&&); // move constructor
X& operator=(const X&); // copy assignment: clean up target and copy
X& operator=(X&&); // move assignment: clean up target and move
~X(); // destructor: clean up
... ;
};
```

There are five situations in which an object is copied or moved:

- As the source of an assignment
- As an object initializer
- As a function argument
- As a function return value
- As an exception

In all cases, the copy or move constructor will be applied (unless it can be optimized away).

In addition to the initialization of named objects and objects on the free store, constructors are used to initialize temporary objects (§6.4.2) and to implement explicit type conversion (§11.5).

Except for the “ordinary constructor,” these special member functions can be generated by the compiler; see §17.6.

This chapter is full of rules and technicalities. Those are necessary for a full understanding, but most people just learn the general rules from examples.

## 17.2 Constructors and Destructors

We can specify how an object of a class is to be initialized by defining a constructor (§16.2.5, §17.3). To complement constructors, we can define a destructor to ensure “cleanup” at the point of destruction of an object (e.g., when it goes out of scope). Some of the most effective techniques for resource management in C++ rely on constructor/destructor pairs. So do other techniques relying on a pair of actions, such as do/undo, start/stop, before/after, etc. For example:

```
struct Tracer {
string mess;
Tracer(const string& s) :mess(s) { clog << mess; }
Tracer() { clog << "*** <mess>"; }
};
```

```
void f(const vector<int>& v)
{
Tracer tr {"in f\n"};
for (auto x : v) {
Tracer tr {string{"v loop "}+to_string(x)+"\n"}; // §25.2.5.1
// ...
}
}
```

We could try a call:

```
f((2,3,5));
```

This would print to the logging stream:

```
in f()
v loop 2
v loop 3
v loop 2
v loop 3
v loop 5
v loop 5
v loop 5
in f()
```

## 17.2.1 Constructors and Invariants

A member with the same name as its class is called a constructor. For example:

```
class Vector {
public:
Vector(int s);
... 
};
```

A constructor declaration specifies an argument list (exactly as for a function) but has no return type. The name of a class cannot be used for an ordinary member function, data member, member type, etc., within the class. For example:

```
struct S {
S(); // fine
void S(int); // error: no type can be specified for a constructor
int S; // error: the class name must denote a constructor
enum S { foo, bar }; // error: the class name must denote a constructor
};
```

A constructor's job is to initialize an object of its class. Often, that initialization must establish a class invariant, that is, something that must hold whenever a member function is called (from outside the class). Consider:

```
class Vector {
public:
Vector(int s);
... 
private:
double* elem; // elem points to an array of sz doubles
int sz; // sz is non-negative
};
```

Here (as is often the case), the invariant is stated as comments: “elem points to an array of sz doubles” and “sz is non-negative.” The constructor must make that true. For example:
