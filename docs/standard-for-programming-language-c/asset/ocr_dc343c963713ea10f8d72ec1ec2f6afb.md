# C.3.4 Clause 7: declarations [diff.cpp11.dcl.dcl]

7.1.5
Change: constexpr non-static member functions are not implicitly const member functions.
Rationale: Necessary to allow constexpr member functions to mutate the object.
Effect on original feature: Valid C++ 2011 code may fail to compile in this International Standard. For example, the following code is valid in C++ 2011 but invalid in this International Standard because it declares the same member function twice with different return types:

```
struct S {
 constexpr const int &f();
 int &f();
 };
```

# C.3.5 Clause 8: declarators [diff.cpp11.dcl.decl]

8.6.1
Change: Classes with default member initializers can be aggregates.
Rationale: Necessary to allow default member initializers to be used by aggregate initialization.
Effect on original feature: Valid C++ 2011 code may fail to compile or may change meaning in this International Standard.

```
struct S { // Aggregate in C++ 2014 onwards.
 int m = 1;
 };
 struct X {
 operator int();
 operator S();
 };
 X a{};
 S b{a}; // uses copy constructor in C++ 2011,
 // performs aggregate initialization in this International Standard
```

# C.3.6 Clause 17: library introduction [diff.cpp11.library]

17.5.1.2
Change: New header.
Rationale: New functionality.
Effect on original feature: The C++ header <shared_mutex> is new. Valid C++ 2011 code that #includes a header with that name may be invalid in this International Standard.

# C.3.7 Clause 27: input/output library [diff.cpp11.input.output]

27.11
Change: gets is not defined.
Rationale: Use of gets is considered dangerous.
Effect on original feature: Valid C++ 2011 code that uses the gets function may fail to compile in this International Standard.

# C.4 C++ and ISO C++ 2014 [diff.cpp14]

1 This subclause lists the differences between C++ and ISO C++ 2014 (ISO/IEC 14882:2014, Programming Languages — C++), by the chapters of this document.

# C.4.1 Clause 2: lexical conventions [diff.cpp14.lex]

2.2
Change: Removal of trigraph support as a required feature.