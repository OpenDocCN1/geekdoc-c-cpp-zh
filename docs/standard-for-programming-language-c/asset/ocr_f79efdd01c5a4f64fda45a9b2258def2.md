# 14.6.2.3 Value-dependent expressions

1 Except as described below, an expression used in a context where a constant expression is required is value-dependent if any subexpression is value-dependent.

2 An id-expression is value-dependent if:

+   (2.1) — it is type-dependent,
+   (2.2) — it is the name of a non-type template parameter,
+   (2.3) — it names a static data member that is a dependent member of the current instantiation and is not initialized in a member-declarator,
+   (2.4) — it names a static member function that is a dependent member of the current instantiation, or
+   (2.5) — it is a constant with literal type and is initialized with an expression that is value-dependent.

Expressions of the following form are value-dependent if the unary-expression or expression is type-dependent or the type-id is dependent:

```
sizeof unary-expression
sizeof ( type-id )
typeid ( expression )
typeid ( type-id )
alignof ( type-id )
noexcept ( expression )
```

> [ Note: For the standard library macro offsetof, see 18.2. — end note ]

3 Expressions of the following form are value-dependent if either the type-id or simple-type-specifier is dependent or the expression or cast-expression is value-dependent:

```
simple-type-specifier ( expression-list_opt )
static_cast < type-id > ( expression )
const_cast < type-id > ( expression )
reinterpret_cast < type-id > ( expression )
( type-id ) cast-expression
```

4 Expressions of the following form are value-dependent:

```
sizeof ... ( identifier )
fold-expression
```

5 An expression of the form &qualified-id where the qualified-id names a dependent member of the current instantiation is value-dependent. An expression of the form &cast-expression is also value-dependent if evaluating cast-expression as a core constant expression (5.20) succeeds and the result of the evaluation refers to a templated entity that is an object with static or thread storage duration or a member function.

# 14.6.2.4 Dependent template arguments

1 A type template-argument is dependent if the type it specifies is dependent.

2 A non-type template-argument is dependent if its type is dependent or the constant expression it specifies is value-dependent.

3 Furthermore, a non-type template-argument is dependent if the corresponding non-type template-parameter is of reference or pointer type and the template-argument designates or points to a member of the current instantiation or a member of a dependent type.

4 A template template-argument is dependent if it names a template-parameter or is a qualified-id that refers to a member of an unknown specialization.