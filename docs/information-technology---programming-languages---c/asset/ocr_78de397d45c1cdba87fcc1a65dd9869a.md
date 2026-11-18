+   literal
+   postfix-expression . pseudo-destructor-name
+   postfix-expression -> pseudo-destructor-name
+   sizeof unary-expression
+   sizeof ( type-id )
+   sizeof ... ( identifier )
+   alignof ( type-id )
+   typeid ( expression )
+   typeid ( type-id )
+   :: delete cast-expression
+   :: opt delete [ ] cast-expression
+   throw assignment-expression_opt
+   noexcept ( expression )

> [Note: For the standard library macro offsetof, see 18.2. — end note]

5 A class member access expression (5.2.5) is type-dependent if the expression refers to a member of the current instantiation and the type of the referenced member is dependent, or the class member access expression refers to a member of an unknown specialization. [Note: In an expression of the form x.y or xp->y the type of the expression is usually the type of the member y of the class of x (or the class pointed to by xp). However, if x or xp refers to a dependent type that is not the current instantiation, the type of y is always dependent. If x or xp refers to a non-dependent type or refers to the current instantiation, the type of y is the type of the class member access expression. — end note]

# 14.6.2.3 Value-dependent expressions

1 Except as described below, a constant expression is value-dependent if any subexpression is value-dependent.

2 An identifier is value-dependent if it is:

+   — a name declared with a dependent type,
+   — the name of a non-type template parameter,
+   — a constant with literal type and is initialized with an expression that is value-dependent.

Expressions of the following form are value-dependent if the unary-expression or expression is type-dependent or the type-id is dependent:

+   sizeof unary-expression
+   sizeof ( type-id )
+   typeid ( expression )
+   typeid ( type-id )
+   alignof ( type-id )
+   noexcept ( expression )

> [Note: For the standard library macro offsetof, see 18.2. — end note]

3 Expressions of the following form are value-dependent if either the type-id or simple-type-specifier is dependent or the expression or cast-expression is value-dependent:

+   simple-type-specifier ( expression-list_opt )
+   static_cast < type-id > ( expression )
+   const_cast < type-id > ( expression )
+   reinterpret_cast < type-id > ( expression )
+   ( type-id ) cast-expression

4 Expressions of the following form are value-dependent: