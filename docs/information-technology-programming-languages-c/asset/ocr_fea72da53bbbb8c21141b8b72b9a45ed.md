```
struct S {
    constexpr const int &f();
    int &();
};
```

# C.3.5 Clause 11: declarators [diff.cpp11.dcl.dcl]

# 11.6.1

Change: Classes with default member initializers can be aggregates.

Rationale: Necessary to allow default member initializers to be used by aggregate initialization.

Effect on original feature: Valid C++ 2011 code may fail to compile or may change meaning in this International Standard.

```
struct S {
    int n = 1; // Aggregate in C++ 2014 onwards.
};
struct X {
    operator int();
    operator S();
};
X a();
S f(a); // uses copy constructor in C++ 2011,
    // performs aggregate initialization in this International Standard
```

# C.3.6 Clause 20: library introduction [diff.cpp11.library]

# 20.5.1.2

Change: New functionality.

Rationale: New functionality.

Effect on original feature: The C++ header <shared_mutex> is new. Valid C++ 2011 code that #includes a header with that name may be invalid in this International Standard.

# C.3.7 Clause 30: input/output library [diff.cpp11.input.output]

# 30.11

Change: gets is not defined.

Rationale: Use of gets is considered dangerous.

Effect on original feature: Valid C++ 2011 code that uses the gets function may fail to compile in this International Standard.

# C++ and ISO C++ 2014 [diff.cpp14]

1 This subclause lists the differences between C++ and ISO C++ 2014 (ISO/IEC 14882:2014, Programming Languages — C++), by the chapters of this document.

# C.4.1 Clause 5: lexical conventions [diff.cpp14.lex]

# 5.2

Change: Removal of trigraph support as a required feature.

Rationale: Prevents accidental uses of trigraphs in non-raw string literals and comments.

Effect on original feature: Valid C++ 2014 code that uses trigraphs may not be valid or may have different semantics in this International Standard. Implementations may choose to translate trigraphs as specified in C++ 2014 if they appear outside of a raw string literal, as part of the implementation-defined mapping from physical source file characters to the basic source character set.

# 5.9

Change: pp-number can contain p sign and P sign.