narrowing conversion (see below) is required to convert the element to T, the program is ill-formed.

```
[Example:
    int x1 {2};             // OK
    int x2 {2,0};           // error: narrowing
— end example]
```

+   (3.9) — Otherwise, if T is a reference type, a prvalue of the type referenced by T is generated. The prvalue initializes its result object by copy-list-initialization or direct-list-initialization, depending on the kind of initialization for the reference. The prvalue is then used to direct-initialize the reference. [Note: As usual, the binding will fail and the program is ill-formed if the reference type is an lvalue reference to a non-const type. — end note]

```
[Example:
    struct S {
        S(std::initializer_list<double>);     // #1
        S(std::string);                       // #2
        ... / ...
    };
    const S& r1 = { 1, 2, 3.0 };              // OK: invoke #1
    const S& r2 = { "Spinach" };              // OK: invoke #2
    S& r3 = { 1, 2, 3 };                      // error: initializer is not an lvalue
    const int& i1 = { 1 };                    // OK
    const int& i2 = { 1.1 };                  // error: narrowing
    const int (&iar)[2] = { 1, 2 };           // OK: iar is bound to temporary array
— end example]
```

+   (3.10) — Otherwise, if the initializer list has no elements, the object is value-initialized.

```
[Example:
    int** pp {};                              // initialized to null pointer
— end example]
```

+   (3.11) — Otherwise, the program is ill-formed.

```
[Example:
    struct A { int i; int j; };
    A a1 { 1, 2 };                            // aggregate initialization
    A a2 { 1.2 };                             // error: narrowing
    struct B {
        B(std::initializer_list<int>);
    };
    B b1 { 1, 2 };                            // creates initializer_list<int> and calls constructor
    B b2 { 1, 2.0 };                          // error: narrowing
    struct C {
        C(int i, double j);
    };
    C c1 = { 1, 2.2 };                        // calls constructor with arguments (1, 2.2)
    C c2 = { 1.1, 2 };                        // error: narrowing
    int j { 1 };                              // initialize to 1
    int k {};                                 // initialize to 0
— end example]
```

4 Within the initializer-list of a braced-init-list, the initializer-clauses, including any that result from pack