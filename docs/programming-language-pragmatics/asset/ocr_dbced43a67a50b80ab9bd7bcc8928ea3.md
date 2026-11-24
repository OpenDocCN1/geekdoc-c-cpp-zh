If the programmer wants to call a different constructor, the declaration must specify constructor arguments to drive overload resolution:

```
foo b(10, "x");    // calls foo::foo(int, char)
foo c(10, "x");    // alternative syntax in C++11
```

# EXAMPLE 10.28 Copy constructors

The most common argument list consists of a single object, of the same type as the object being declared:

```
foo a;
...
foo b(a);    // calls foo::foo(foo&)
foo c(a);    // alternative syntax
```

Usually the programmer's intent is to declare a new object whose initial value is “the same as” that of the existing object. In this case it may be more natural to write

```
foo a;        // calls foo::foo()
...
foo b = a;    // calls foo::foo(foo&)
```

In recognition of this intent, a single-argument constructor (of matching type) is sometimes called a copy constructor. It is important to realize that the equals sign (=) in this most recent declaration of b indicates initialization, not assignment. The effect is exactly the same as in the declarations foo b(a) or foo b{a}. It is not the same as in the similar code fragment

```
foo a, b;    // calls foo::foo() twice
...
b = a;       // calls foo::operator=(foo&)
```

Here a and b are initialized with the zero-argument constructor, and the later use of the equals sign indicates assignment, not initialization. The distinction is a common source of confusion in C++ programs. It arises from the combination of a value model of variables and an insistence that every elaborated object be initialized by a constructor. The rules are simpler in languages that use a uniform value model for class-type variables: if every object is created by an explicit call to new or its equivalent, each such call provides the “hook” at which to call a constructor.

# EXAMPLE 10.29 Temporary objects

In C++, the requirement that every object be constructed (and likewise destructed) applies not only to objects with names but also to temporary objects. The following, for example, entails a call to both the string(const char*) constructor and the ~string() destructor:

```
cout << string("Hi, Mom").length();    // prints 7
```