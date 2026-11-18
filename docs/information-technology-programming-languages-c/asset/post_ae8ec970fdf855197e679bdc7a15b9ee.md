
- LR operator<<(L, R);
- L operator<<<(L, R);
- L operator>>(L, R);

where LR is the result of the usual arithmetic conversions between types L and R.

19 For every triple (L, vq, R), where L is an arithmetic type, and R is a promoted arithmetic type, there exist candidate operator functions of the form

```
vq L& operator*(vq L&, R);
vq L& operator*=(vq L&, R);
vq L& operator/=(vq L&, R);
vq L& operator+=(vq L&, R);
vq L& operator-=(vq L&, R);
vq L& operator-=(vq L&, R);
```

20 For every pair (T, vq), where T is any type, there exist candidate operator functions of the form

```
T*vq& operator*(T*vq&, T*);
```

21 For every pair (T, vq), where T is an enumeration or pointer to member type, there exist candidate operator functions of the form

```
vq T& operator~(vq T&, T);
```

22 For every pair (T, vq), where T is a cv-qualified or cv-unqualified object type, there exist candidate operator functions of the form

```
T*vq& operator*=(T*vq&, std::ptrdiff_t);
T*vq& operator+=(T*vq&, std::ptrdiff_t);
```

23 For every triple (L, vq, R), where L is an integral type, and R is a promoted integral type, there exist candidate operator functions of the form

```
vq L& operator%(vq L&, R);
vq L& operator%=(vq L&, R);
vq L& operator>>=(vq L&, R);
vq L& operator<<=(vq L&, R);
vq L& operator&=(vq L&, R);
vq L& operator^=(vq L&, R);
vq L& operator|=(vq L&, R);
vq L& operator|=(vq L&, R);
```

24 There also exist candidate operator functions of the form

```
bool operator!(bool);
bool operator&&(bool, bool);
bool operator||(bool, bool);
```

25 For every pair of promoted arithmetic types L and R, there exist candidate operator functions of the form

```
LR operator?:(bool, L, R);
```

where LR is the result of the usual arithmetic conversions between types L and R. [Note: As with all these descriptions of candidate functions, this declaration serves only to describe the built-in operator for purposes of overload resolution. The operator "?:" cannot be overloaded. — end note]

26 For every type T, where T is a pointer, pointer-to-member, or scoped enumeration type, there exist candidate operator functions of the form

```
T operator?:(bool, T, T);
```

## 17 Templates [temp]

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

- (1.1) — declare or define a function, a class, or a variable, or
- (1.2) — define a member function, a member class, a member enumeration, or a static data member of a class template or of a class nested within a class template, or
- (1.3) — define a member template of a class or class template, or
- (1.4) — be a deduction-guide, or
- (1.5) — be an alias-declaration.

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

In a *template-declaration*, explicit specialization, or explicit instantiation the *init-declarator-list* in the declaration shall contain at most one declarator. When such a declaration is used to declare a class template, no declarator is permitted.

A template name has linkage (6.5). Specializations (explicit or implicit) of a template that has internal linkage are distinct from all specializations in other translation units. A template, a template explicit specialization (17.7.3), and a class template partial specialization shall not have C linkage. Use of a linkage specification other than "C" or "C++" with any of these constructs is conditionally-supported, with implementation-defined semantics. Template definitions shall obey the one-definition rule (6.2). [ *Note*: Default arguments for function templates and for member functions of class templates are considered definitions for the purpose of template instantiation (17.7) and must also obey the one-definition rule. — *end note* ]

A class template shall not have the same name as any other template, class, function, variable, enumeration, enumerator, namespace, or type in the same scope (6.3), except as specified in 17.5.5. Except that a function template can be overloaded either by non-template functions (11.3.5) with the same name or by other function templates with the same name (17.8.3), a template name declared in namespace scope or in class scope shall be unique in that scope.

- A templated entity is

  - (6.1) — a template,
  - (6.2) — an entity defined (6.1) or created (15.2) in a templated entity,
  - (6.3) — a member of a templated entity,
  - (6.4) — an enumerator for an enumeration that is a templated entity, or
  - (6.5) — the closure type of a *lambda-expression* (8.1.5.1) appearing in the declaration of a templated entity.

  [ *Note*: A local class, a local variable, or a friend function defined in a templated entity is a templated entity. — *end note* ]

A function template, member function of a class template, variable template, or static data member of a class template shall be defined in every translation unit in which it is implicitly instantiated (17.7.1) unless the corresponding specialization is explicitly instantiated (17.7.2) in some translation unit; no diagnostic is required.

### 17.1 Template parameters

The syntax for *template-parameters* is:

```
template-parameter:
    type-parameter
    parameter-declaration

type-parameter:
    type-parameter-key ...opt identifieropt
    type-parameter-key identifieropt = type-id
    template < template-parameter-list > type-parameter-key ...opt identifieropt
    template < template-parameter-list > type-parameter-key identifieropt = id-expression

type-parameter-key:
    class
    typename
```

> [ Note: The > token following the *template-parameter-list* of a *type-parameter* may be the product of replacing a >> token by two consecutive > tokens (17.2). — end note]

There is no semantic difference between class and typename in a type-parameter-key. typename followed by an unqualified-id names a template type parameter. typename followed by a qualified-id denotes the type in a non-type^135) parameter-declaration. A template-parameter of the form class identifier is a type-parameter.

```
[Example:
class T /* ... */ *;
int i;
template<class T, T i> void f(T t) {
  T t1 = i; // template-parameters T and i
  ::T t2 = ::i; // global namespace members T and i
}
```

Here, the template f has a type-parameter called T, rather than an unnamed non-type template-parameter of class T. — end example] A storage class shall not be specified in a template-parameter declaration. Types shall not be defined in a template-parameter declaration.

3 A type-parameter whose identifier does not follow an ellipsis defines its identifier to be a typedef-name (if declared without template) or template-name (if declared with template) in the scope of the template declaration. [Note: A template argument may be a class template or alias template. For example,

```
template<class T> class myarray /* ... */;
template<class K, class V, template<class T> class C = myarray>
class Map {
  C<K> key;
  C<V> value;
};
— end note]
```

4 A non-type template-parameter shall have one of the following (optionally cv-qualified) types:

- (4.1) — integral or enumeration type,
- (4.2) — pointer to object or pointer to function,
- (4.3) — lvalue reference to object or lvalue reference to function,
- (4.4) — pointer to member,
- (4.5) — std::nullptr_t, or
- (4.6) — a type that contains a placeholder type (10.1.7.4).

5 [Note: Other types are disallowed either explicitly below or implicitly by the rules governing the form of template-arguments (17.3). — end note] The top-level cv-qualifiers on the template-parameter are ignored when determining its type.

6 A non-type non-reference template-parameter is a prvalue. It shall not be assigned to or in any other way have its value changed. A non-type non-reference template-parameter cannot have its address taken. When a non-type non-reference template-parameter is used as an initializer for a reference, a temporary is always used. [Example:

```
template<const int& x, int i> void f() {
  i++; // error: change of template-parameter value
  &x; // OK
  &i; // error: address of non-reference template-parameter
  int& ri = i; // error: non-const reference bound to temporary
  const int& cri = i; // OK: const reference bound to temporary
}
```

135) Since template template-parameters and template template-arguments are treated as types for descriptive purposes, the terms non-type parameter and non-type argument are used to refer to non-type, non-template parameters and arguments.
