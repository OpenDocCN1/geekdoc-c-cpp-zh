```
struct B {
    B(int);
};

struct C {
    C() { }       // initializes members as follows:
    A a;          // OK: calls A::A()
    const B b;    // error: B has no default constructor
    int i;        // OK: i has indeterminate value
    int j = 5;    // OK: j has the value 5
};
— end example]
```

9 If a given non-static data member has both a brace-or-equal-initializer and a mem-initializer, the initialization specified by the mem-initializer is performed, and the non-static data member's brace-or-equal-initializer is ignored. [ Example: Given

```
struct A {
    int i = /* some integer expression with side effects */ ;
    A(int arg) : i(arg) { }
    ...
};
```

the A(int) constructor will simply initialize i to the value of arg, and the side effects in i's brace-or-equal-initializer will not take place. — end example]

10 In a non-delegating constructor, initialization proceeds in the following order:

+   — First, and only for the constructor of the most derived class (1.8), virtual base classes are initialized in the order they appear on a depth-first left-to-right traversal of the directed acyclic graph of base classes, where "left-to-right" is the order of appearance of the base classes in the derived class base-specifier-list.
+   — Then, direct base classes are initialized in declaration order as they appear in the base-specifier-list (regardless of the order of the mem-initializers).
+   — Then, non-static data members are initialized in the order they were declared in the class definition (again regardless of the order of the mem-initializers).
+   — Finally, the compound-statement of the constructor body is executed.

> [ Note: The declaration order is mandated to ensure that base and member subobjects are destroyed in the reverse order of initialization. — end note ]

11 [ Example:

```
struct V {
    V();
    V(int);
};

struct A : virtual V {
    A(O);
    A(int);
};

struct B : virtual V {
```

§ 12.6.2