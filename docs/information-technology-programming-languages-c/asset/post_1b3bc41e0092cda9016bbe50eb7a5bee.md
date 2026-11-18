
8 If, for a given set of template arguments, a specialization of a template is instantiated that refers to a member of the current instantiation with a qualified-id or class member access expression, the name in the qualified-id or class member access expression is looked up in the template instantiation context. If the result of this lookup differs from the result of name lookup in the template definition context, name lookup is ambiguous.

```
Example:
struct A {
  int m;
};
struct B {
  int m;
};
template<typename T>
struct C : A, T {
  int f() { return this->m; } // finds A::m in the template definition context
  int g() { return m; } // finds A::m in the template definition context
};
template int C<B>::f(); // error: finds both A::m and B::m
template int C<B>::g(); // OK: transformation to class member access syntax
// does not occur in the template definition context; see 12.2.2
—end example
```

9 A type is dependent if it is

- (9.1) — a template parameter,
- (9.2) — a member of an unknown specialization,
- (9.3) — a nested class or enumeration that is a dependent member of the current instantiation,
- (9.4) — a cv-qualified type where the cv-unqualified type is dependent,
- (9.5) — a compound type constructed from any dependent type,
- (9.6) — an array type whose element type is dependent or whose bound (if any) is value-dependent,
- (9.7) — a function type whose exception specification is value-dependent,
- (9.8) — a simple-template-id in which either the template name is a template parameter or any of the template arguments is a dependent type or an expression that is type-dependent or value-dependent or is a pack expansion [Note: This includes an injected-class-name (Clause 12) of a class template used without a template-argument-list. — end note],
- (9.9) — denoted by decltype(expression), where expression is type-dependent (17.6.2.2).

10 [Note: Because typedefs do not introduce new types, but instead simply refer to other types, a name that refers to a typedef that is a member of the current instantiation is dependent only if the type referred to is dependent. — end note]

## 17.6.2.2 Type-dependent expressions [temp.dep.expr]

1 Except as described below, an expression is type-dependent if any subexpression is type-dependent.

2 this is type-dependent if the class type of the enclosing member function is dependent (17.6.2.1).

3 An id-expression is type-dependent if it contains

- (3.1) — an identifier associated with name lookup with one or more declarations declared with a dependent type,
- (3.2) — an identifier associated by name lookup with a non-type template-parameter declared with a type that contains a placeholder type (10.1.7.4),
- (3.3) — an identifier associated by name lookup with one or more declarations of member functions of the current instantiation declared with a return type that contains a placeholder type,
- (3.4) — an identifier associated by name lookup with a structured binding declaration (11.5) whose brace-or-equal-initializer is type-dependent,
- (3.5) — the identifier __func__ (11.4.1), where any enclosing function is a template, a member of a class template, or a generic lambda,
- (3.6) — a template-id that is dependent,
- (3.7) — a conversion-function-id that specifies a dependent type, or
- (3.8) — a nested-name-specifier or a qualified-id that names a member of an unknown specialization;

or if it names a dependent member of the current instantiation that is a static data member of type “array of unknown bound of T” for some T (17.5.1.3). Expressions of the following forms are type-dependent only if the type specified by the type-id, simple-type-specifier or new-type-id is dependent, even if any subexpression is type-dependent:

```
simple-type-specifier ( expression-list_opt )
::opt new new-placement_opt new-type-id new-initializer_opt
::opt new new-placement_opt ( type-id ) new-initializer_opt
dynamic_cast < type-id > ( expression )
static_cast < type-id > ( expression )
const_cast < type-id > ( expression )
reinterpret_cast < type-id > ( expression )
( type-id ) cast-expression
```

4 Expressions of the following forms are never type-dependent (because the type of the expression cannot be dependent):

- literal
- postfix-expression . pseudo-destructor-name
- postfix-expression -> pseudo-destructor-name
- sizeof unary-expression
- sizeof ( type-id )
- sizeof ... ( identifier )
- alignof ( type-id )
- typeid ( expression )
- noexcept-expression
- :: delete cast-expression
- :: delete [ ] cast-expression
- throw assignment-expression_opt
- noexcept ( expression )

> [Note: For the standard library macro offsetof, see 21.2. — end note]

5 A class member access expression (8.2.5) is type-dependent if the expression refers to a member of the current instantiation and the type of the referenced member is dependent, or the class member access expression refers to a member of an unknown specialization. [Note: In an expression of the form x.y or xp->y the type of the expression is usually the type of the member y of the class of x (or the class pointed to by xp). However, if x or xp refers to a dependent type that is not the current instantiation, the type of y is always dependent. If x or xp refers to a non-dependent type or refers to the current instantiation, the type of y is the type of the class member access expression. — end note]

6 A braced-init-list is type-dependent if any element is type-dependent or is a pack expansion.

7 A fold-expression is type-dependent.

## 17.6.2.3 Value-dependent expressions [temp.dep.constexpr]

1 Except as described below, an expression used in a context where a constant expression is required is value-dependent if any subexpression is value-dependent.

An id-expression is value-dependent if:

- (2.1) — it is type-dependent,
- (2.2) — it is the name of a non-type template parameter,
- (2.3) — it names a static data member that is a dependent member of the current instantiation and is not initialized in a member-declarator,
- (2.4) — it names a static member function that is a dependent member of the current instantiation, or
- (2.5) — it is a constant with literal type and is initialized with an expression that is value-dependent.

Expressions of the following form are value-dependent if the unary-expression or expression is type-dependent or the type-id is dependent:

```
sizeof unary-expression
sizeof ( type-id )
typeid ( expression )
typeid ( type-id )
alignof ( type-id )
alignof ( type-id )
noexcept ( expression )
```

> [Note: For the standard library macro `offsetof`, see 21.2. — end note]

Expressions of the following form are value-dependent if either the type-id or simple-type-specifier is dependent or the expression or cast-expression is value-dependent:

```
simple-type-specifier ( expression-list_opt )
static_cast < type-id > ( expression )
const_cast < type-id > ( expression )
reinterpret_cast < type-id > ( expression )
( type-id ) cast-expression
```

Expressions of the following form are value-dependent:

```
sizeof ... ( identifier )
fold-expression
```

An expression of the form `&qualified-id` where the qualified-id names a dependent member of the current instantiation is value-dependent. An expression of the form `&cast-expression` is also value-dependent if evaluating cast-expression as a core constant expression (8.20) succeeds and the result of the evaluation refers to a templated entity that is an object with static or thread storage duration or a member function.

## 17.6.2.4 Dependent template arguments [temp.dep.temp]

A type template-argument is dependent if the type it specifies is dependent.

A non-type template-argument is dependent if its type is dependent or the constant expression it specifies is value-dependent.

Furthermore, a non-type template-argument is dependent if the corresponding non-type template-parameter is of reference or pointer type and the template-argument designates or points to a member of the current instantiation or a member of a dependent type.

A template template-argument is dependent if it names a template-parameter or is a qualified-id that refers to a member of an unknown specialization.
