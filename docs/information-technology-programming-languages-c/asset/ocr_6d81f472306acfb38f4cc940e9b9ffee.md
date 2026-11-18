# 17 Templates [temp]

1 A template defines a family of classes, functions, or variables, or an alias for a family of types.

```
template-declaration:
    template < template-parameter-list > declaration
    template-parameter-list:
    template-parameter
    template-parameter-list , template-parameter
```

> [Note: The > token following the template-parameter-list of a template-declaration may be the product of replacing a >> token by two consecutive > tokens (17.2). — end note]

The declaration in a template-declaration shall

+   (1.1) — declare or define a function, a class, or a variable, or
+   (1.2) — define a member function, a member class, a member enumeration, or a static data member of a class template or of a class nested within a class template, or
+   (1.3) — define a member template of a class or class template, or
+   (1.4) — be a deduction-guide, or
+   (1.5) — be an alias-declaration.

A template-declaration is a declaration. A template-declaration is also a definition if its declaration defines a function, a class, a variable, or a static data member. A declaration introduced by a template declaration of a variable is a variable template. A variable template at class scope is a static data member template.

```
[Example:
    template<class T>
    constexpr T pi = T(3.1415926535897932385L);
    template<class T>
    T circular_area(T r) {
    return pi<T> * r * r;
    }
    struct matrix_constants {
    template<class T>
    using paul_i = hermitian_matrix<T, 2>;
    template<class T>
    constexpr paul_i<T> sigma1 = { { 0, 1 }, { 1, 0 } };
    template<class T>
    constexpr paul_i<T> sigma2 = { { 0, -1i }, { 1i, 0 } };
    template<class T>
    constexpr paul_i<T> sigma3 = { { 1, 0 }, { 0, -1 } };
    };
    — end example]
```

2 A template-declaration can appear only as a namespace scope or class scope declaration. In a function template declaration, the last component of the declarator-id shall not be a template-id. [Note: That last component may be an identifier, an operator-function-id, a conversion-function-id, or a literal-operator-id. In a class template declaration, if the class name is a simple-template-id, the declaration declares a class template partial specialization (17.5.5). — end note]