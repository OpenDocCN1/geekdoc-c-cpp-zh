-- end note]

7 Access to the deallocation function is checked statically. Hence, even though a different one might actually be executed, the statically visible deallocation function is required to be accessible. [Example: For the call on line " // 1" above, if `B::operator delete()` had been `private`, the delete expression would have been ill-formed. — end example]

8 [Note: If a deallocation function has no explicit `noexcept`-specifier, it has a non-throwing exception specification (15.4). — end note]

# 12.6 Initialization [class.init]

1 When no initializer is specified for an object of (possibly cv-qualified) class type (or array thereof), or the initializer has the form `()`, the object is initialized as specified in 8.6.

2 An object of class type (or array thereof) can be explicitly initialized; see 12.6.1 and 12.6.2.

3 When an array of class objects is initialized (either explicitly or implicitly) and the elements are initialized by constructor, the constructor shall be called for each element of the array, following the subscript order; see 8.3.4. [Note: Destructors for the array elements are called in reverse order of their construction. — end note]

# 12.6.1 Explicit initialization [class.expl.init]

1 An object of class type can be initialized with a parenthesized `expression-list`, where the `expression-list` is construed as an argument list for a constructor that is called to initialize the object. Alternatively, a single `assignment-expression` can be specified as an initializer using the `=` form of initialization. Either direct-initialization semantics or copy-initialization semantics apply; see 8.6. [Example:

```
struct complex {
    complex();
    complex(double);
    complex(double,double);
};

complex sqrt(complex,complex);

complex a(1);        // initialize by a call of complex(double)
complex b = a;       // initialize by a copy of a
complex c = complex(1,2); // construct complex(1,2) using complex(double,double),
                        // copy/move it into c
complex d = sqrt(b,c); // call sqrt(complex,complex) and copy/move the result into d
complex e;           // initialize by a call of complex()
complex f = 3;       // construct complex(3) using complex(double), copy/move it into f
complex g = { 1, 2 }; // initialize by a call of complex(double, double)
```

— end example] [Note: Overloading of the assignment operator (13.5.3) has no effect on initialization. — end note]

2 An object of class type can also be initialized by a braced-init-list. List-initialization semantics apply; see 8.6 and 8.6.4. [Example:

```
complex v[6] = { 1, complex(1,2), complex(), 2 };
```

Here, `complex::complex(double)` is called for the initialization of `v[0]` and `v[3]`, `complex::complex(double, double)` is called for the initialization of `v[1]`, `complex::complex()` is called for the initialization of `v[2]`, `v[4]`, and `v[5]`. For another example,

```
struct X {
    int i;
```