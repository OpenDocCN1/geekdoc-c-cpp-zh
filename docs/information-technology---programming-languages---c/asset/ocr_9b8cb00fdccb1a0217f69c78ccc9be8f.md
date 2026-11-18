affect these associated namespaces and classes. — end note] An implementation may define the closure type differently from what is described below provided this does not alter the observable behavior of the program other than by changing:

+   - the size and/or alignment of the closure type,
+   - whether the closure type is trivially copyable (Clause 9),
+   - whether the closure type is a standard-layout class (Clause 9), or
+   - whether the closure type is a POD class (Clause 9).

An implementation shall not add members of rvalue reference type to the closure type.

4 If a lambda-expression does not include a lambda-declarator, it is as if the lambda-declarator were (). If a lambda-expression does not include a trailing-return-type, it is as if the trailing-return-type denotes the following type:

+   - if the compound-statement is of the form

```
{ attribute-specifier-seq_opt return expression ; }
```

the type of the returned expression after lvalue-to-value conversion (4.1), array-to-pointer conversion (4.2), and function-to-pointer conversion (4.3);

+   - otherwise, void.

```
[Example:
auto x1 = [] (int i) { return i; }; // OK: return type is int
auto x2 = [] { return { 1, 2 }; }; // error: the return type is void (a
braced-init-list is not an expression)
// braced-init-list is not an expression)
— end example]
```

5 The closure type for a lambda-expression has a public inline function call operator (13.5.4) whose parameters and return type are described by the lambda-expression's parameter-declaration-clause and trailing-return-type respectively. This function call operator is declared const (9.3.1) if and only if the lambda-expression's parameter-declaration-clause is not followed by mutable. It is neither virtual nor declared volatile. Default arguments (8.3.6) shall not be specified in the parameter-declaration-clause of a lambda-declarator. Any exception-specification specified on a lambda-expression applies to the corresponding function call operator. An attribute-specifier-seq in a lambda-declarator appertains to the type of the corresponding function call operator. [Note: Names referenced in the lambda-declarator are looked up in the context in which the lambda-expression appears. — end note]

6 The closure type for a lambda-expression with no lambda-capture has a public non-virtual non-explicit const conversion function to pointer to function having the same parameter and return types as the closure type's function call operator. The value returned by this conversion function shall be the address of a function that, when invoked, has the same effect as invoking the closure type's function call operator.

7 The lambda-expression's compound-statement yields the function-body (8.4) of the function call operator, but for purposes of name lookup (3.4), determining the type and value of this (9.3.2) and transforming id-expressions referring to non-static class members into class member access expressions using (*this) (9.3.1), the compound-statement is considered in the context of the lambda-expression. [Example:

```
struct S1 {
int x, y;
int operator()(int);
void f() {
}
```

# § 5.1.2