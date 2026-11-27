Each default argument is instantiated independently. [ Example:

```
template<class T> void f(T x, T y = ydef(T()), T z = zdef(T()));
class A { };
A zdef();
void g(A a, A b, A c) {
  f(a, b, c);        // no default argument instantiation
  f(a, b);           // default argument z = zdef(T()) instantiated
  f(a);              // ill-formed: ydef is not declared
}
— end example ]
```

The noexcept-specifier of a function template specialization is not instantiated along with the function declaration; it is instantiated when needed (15.4). If such an noexcept-specifier is needed but has not yet been instantiated, the dependent names are looked up, the semantics constraints are checked, and the instantiation of any template used in the noexcept-specifier is done as if it were being done as part of instantiating the declaration of the specialization at that point.

[ Note: 14.6.4.1 defines the point of instantiation of a template specialization. — end note ]

There is an implementation-defined quantity that specifies the limit on the total depth of recursive instantiations (B), which could involve more than one template. The result of an infinite recursion in instantiation is undefined. [ Example:

```
template<class T> class X {
  X<T*> p;         // OK
  K<T*> a;         // implicit generation of X<T*> requires
                   //   the implicit instantiation of X<T*> which requires
};               //   the implicit instantiation of X<T*> which ...
— end example ]
```

# 14.7.2 Explicit instantiation

A class, function, variable, or member template specialization can be explicitly instantiated from its template. A member function, member class or static data member of a class template can be explicitly instantiated from the member definition associated with its class template. An explicit instantiation of a function template or member function of a class template shall not use the inline or constexpr specifiers.

The syntax for explicit instantiation is:

```
explicit-instantiation:
  externopt template-declaration
```

There are two forms of explicit instantiation: an explicit instantiation definition and an explicit instantiation declaration. An explicit instantiation declaration begins with the extern keyword.

If the explicit instantiation is for a class or member class, the elaborated-type-specifier in the declaration shall include a simple-template-id. If the explicit instantiation is for a function or member function, the unqualified-id in the declaration shall be either a template-id or, where all template arguments can be deduced, a template-name or operator-function-id. [ Note: The declaration may declare a qualified-id, in which case the unqualified-id of the qualified-id must be a template-id. — end note ] If the explicit instantiation is for a member function, a member class or a static data member of a class template specialization, the name of the class template specialization in the qualified-id for the member name shall be a simple-template-id. If the explicit instantiation is for a variable, the unqualified-id in the declaration shall be a template-id. An