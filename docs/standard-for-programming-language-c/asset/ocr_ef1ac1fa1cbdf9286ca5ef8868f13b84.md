```
std::printf("a = %d\n", a);
}
```

— end note]

7 In the function-body, a function-local predefined variable denotes a block-scope object of static storage duration that is implicitly defined (see 3.3.3).

8 The function-local predefined variable __func__ is defined as if a definition of the form

```
static const char __func__[] = "function-name";
```

had been provided, where function-name is an implementation-defined string. It is unspecified whether such a variable has an address distinct from that of any other object in the program.103) [ Example:
struct S {
    S() : s(__func__) {} // OK
    const char* s;
};
void f(const char* s = __func__); // error: __func__ is undeclared
— end example]

# 8.4.2 Explicitly-defaulted functions [dcl.fct.def.default]

1 A function definition of the form:
attribute-specifier-seq_opt decl-specifier-seq_opt declarator virt-specifier-seq_opt = default ;

is called an explicitly-defaulted definition. A function that is explicitly defaulted shall

+   (1.1) — be a special member function,
+   (1.2) — have the same declared function type (except for possibly differing ref-qualifiers and except that in the case of a copy constructor or copy assignment operator, the parameter type may be “reference to non-const T”, where T is the name of the member function’s class) as if it had been implicitly declared, and
+   (1.3) — not have default arguments.

2 An explicitly-defaulted function that is not defined as deleted may be declared constexpr only if it would have been implicitly declared as constexpr. If a function is explicitly defaulted on its first declaration, it is implicitly considered to be constexpr if the implicit declaration would be.

3 If a function that is explicitly defaulted is declared with a noexcept-specifier that does not produce the same exception specification as the implicit declaration (15.4), then

+   (3.1) — if the function is explicitly defaulted on its first declaration, it is defined as deleted;
+   (3.2) — otherwise, the program is ill-formed.

4 [ Example:
struct S {
    constexpr S() = default; // ill-formed: implicit S() is not constexpr
    S(int a = 0) = default; // ill-formed: default argument
    void operator=(const S&) = default; // ill-formed: non-matching return type
    ~S() noexcept(false) = default; // deleted: exception specification does not match
    private:
    int i;
    S(S&); // OK: private copy constructor
};
]

103) Implementations are permitted to provide additional predefined variables with names that are reserved to the implementation (2.10). If a predefined variable is not odr-used (3.2), its string value need not be present in the program image.