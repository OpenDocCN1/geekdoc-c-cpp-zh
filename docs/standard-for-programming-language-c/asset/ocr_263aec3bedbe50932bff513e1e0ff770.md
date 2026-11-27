```
struct B {
constexpr B(int x) : i(0) { } // x is unused
int i;
};

int global;

struct D : B {
constexpr D() : B(global) { } // ill-formed, no diagnostic required
}; // value-to-value conversion on non-constant global

— end example]
```

+   6 If the instantiated template specialization of a constexpr function template or member function of a class template would fail to satisfy the requirements for a constexpr function or constexpr constructor, that specialization is still a constexpr function or constexpr constructor, even though a call to such a function cannot appear in a constant expression. If no specialization of the template would satisfy the requirements for a constexpr function or constexpr constructor when considered as a non-template function or constructor, the template is ill-formed; no diagnostic required.

+   7 A call to a constexpr function produces the same result as a call to an equivalent non-constexpr function in all respects except that

+   (7.1) — a call to a constexpr function can appear in a constant expression (5.20) and

+   (7.2) — copy elision is mandatory in a constant expression (12.8).

+   8 The constexpr specifier has no effect on the type of a constexpr function or a constexpr constructor. [Example: constexpr int bar(int x, int y) // OK { return x + y + x*y; } // ... int bar(int x, int y) // error: redefinition of bar { return x * 2 + 3 * y; } — end example]

+   9 A constexpr specifier used in an object declaration declares the object as const. Such an object shall have literal type and shall be initialized. In any constexpr variable declaration, the full-expression of the initialization shall be a constant expression (5.20). [Example: struct pixel { int x, y; }; constexpr pixel ur = { 1294, 1024 }; // OK constexpr pixel origin; // error: initializer missing — end example]

# 7.1.6 The inline specifier [dcl.inline]

+   1 The inline specifier can be applied only to the declaration or definition of a variable or function.

+   2 A function declaration (8.3.5, 9.2.1, 11.3) with an inline specifier declares an inline function. The inline specifier indicates to the implementation that inline substitution of the function body at the point of call is to be preferred to the usual function call mechanism. An implementation is not required to perform this inline substitution at the point of call; however, even if this inline substitution is omitted, the other rules for inline functions defined by 7.1.2 shall still be respected.