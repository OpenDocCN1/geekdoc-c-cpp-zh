
e is a core constant expression.

```
[Example:
int x;                        // not constant
struct A {
  constexpr A(bool b) : m(b?42:0) { }
  int m;
};
constexpr int v = A(true).m;  // OK: constructor call initializes m with the value 42
constexpr int v = A(false).m; // error: initializer for m is x, which is non-constant
constexpr int f1(int k) {
  constexpr int x = k;        // error: x is not initialized by a constant expression
  return x;                   // because lifetime of k began outside the initializer of x
}
constexpr int f2(int k) {
  int x = k;                  // OK: not required to be a constant expression
  return x;                   // because x is not constexpr
}
constexpr int incr(int &n) {
  return ++n;
}
constexpr int g(int k) {
  constexpr int x = incr(k);  // error: incr(k) is not a core constant expression
  return x;                   // because lifetime of k began outside the expression incr(k)
}
constexpr int h(int k) {
  int x = incr(k);            // OK: incr(k) is not required to be a core constant expression
  return x;
}
constexpr int y = h(1);       // OK: initializes y with the value 2
                              // h(1) is a core constant expression because
                              // the lifetime of k begins inside h(1)
]— end example]
```

3 An integral constant expression is an expression of integral or unscoped enumeration type, implicitly converted to a prvalue, where the converted expression is a core constant expression. [Note: Such expressions may be used as bit-field lengths (12.2.4), as enumerator initializers if the underlying type is not fixed (10.2), and as alignments (10.6.2). — end note]

4 A converted constant expression of type T is an expression, implicitly converted to type T, where the converted expression is a constant expression and the implicit conversion sequence contains only

- (4.1) — user-defined conversions,
- (4.2) — lvalue-to-rvalue conversions (7.1),
- (4.3) — array-to-pointer conversions (7.2),
- (4.4) — function-to-pointer conversions (7.3),
- (4.5) — qualification conversions (7.5),
- (4.6) — integral promotions (7.6),
- (4.7) — integral conversions (7.8) other than narrowing conversions (11.6.4),
- (4.8) — null pointer conversions (7.11) from `std::nullptr_t`,
- (4.9) — null member pointer conversions (7.12) from `std::nullptr_t`, and
- (4.10) — function pointer conversions (7.13).

and where the reference binding (if any) binds directly. [Note: Such expressions may be used in `new` expressions (8.3.4), as case expressions (9.4.2), as enumerator initializers if the underlying type is fixed (10.2), as array bounds (11.3.4), and as non-type template arguments (17.3). — end note] A contextually converted constant expression of type `bool` is an expression, contextually converted to `bool` (Clause 7), where the converted expression is a constant expression and the conversion sequence contains only the conversions above.

5 A constant expression is either a glvalue core constant expression that refers to an entity that is a permitted result of a constant expression (as defined below), or a prvalue core constant expression whose value satisfies the following constraints:

- (5.1) — if the value is an object of class type, each non-static data member of reference type refers to an entity that is a permitted result of a constant expression,
- (5.2) — if the value is of pointer type, it contains the address of an object with static storage duration, the address past the end of such an object (8.7), the address of a function, or a null pointer value, and
- (5.3) — if the value is an object of class or array type, each subobject satisfies these constraints for the value.

An entity is a permitted result of a constant expression if it is an object with static storage duration that is either not a temporary object or is a temporary object whose value satisfies the above constraints, or it is a function.

6 [Note: Since this document imposes no restrictions on the accuracy of floating-point operations, it is unspecified whether the evaluation of a floating-point expression during translation yields the same result as the evaluation of the same expression (or the same operations on the same values) during program execution.89 [Example:

```
bool f() {
    char array[1 + int(1 + 0.2 - 0.1 - 0.1)]; // Must be evaluated during translation
    int size = 1 + int(1 + 0.2 - 0.1 - 0.1); // May be evaluated at runtime
    return sizeof(array) == size;
}
```

It is unspecified whether the value of f() will be true or false. — end example] — end note]

89 Nonetheless, implementations should provide consistent results, irrespective of whether the evaluation was performed during translation and/or during program execution.

7 If an expression of literal class type is used in a context where an integral constant expression is required, then that expression is contextually implicitly converted (Clause 7) to an integral or unscoped enumeration type and the selected conversion function shall be constexpr. [Example:

```
struct A {
    constexpr A(int i) : val(i) {}
    constexpr operator int() const { return val; }
    constexpr operator long() const { return 42; }
private:
    int val;
};
template<int> struct X {};
constexpr A a = alignof(int);
alignas(a) int n; // error: ambiguous conversion
struct B { int n : a; }; // error: ambiguous conversion
— end example]
```

## 9 Statements
[stmt.stmt]

1 Except as indicated, statements are executed in sequence.

```
statement:
  labeled-statement
  attribute-specifier-seqopt expression-statement
  attribute-specifier-seqopt compound-statement
  attribute-specifier-seqopt selection-statement
  attribute-specifier-seqopt iteration-statement
  attribute-specifier-seqopt jump-statement
  declaration-statement
  attribute-specifier-seqopt try-block
init-statement:
  expression-statement
  simple-declaration
condition:
  expression
  attribute-specifier-seqopt decl-specifier-seq declarator brace-or-equal-initializer
```

The optional attribute-specifier-seq appertains to the respective statement.

2 The rules for conditions apply both to selection-statements and to the for and while statements (9.5). The declarator shall not specify a function or an array. The decl-specifier-seq shall not define a class or enumeration. If the auto type-specifier appears in the decl-specifier-seq, the type of the identifier being declared is deduced from the initializer as described in 10.1.7.4.

3 A name introduced by a declaration in a condition (either introduced by the decl-specifier-seq or the declarator of the condition) is in scope from its point of declaration until the end of the substatements controlled by the condition. If the name is redeclared in the outermost block of a substatement controlled by the condition, the declaration that redeclares the name is ill-formed. [ Example:

```
if (int x = f()) {
  int x;          // ill-formed, redeclaration of x
} else {
  int x;          // ill-formed, redeclaration of x
}
```

] — end example ]

4 The value of a condition that is an initialized declaration in a statement other than a switch statement is the value of the declared variable contextually converted to bool (Clause 7). If that conversion is ill-formed, the program is ill-formed. The value of a condition that is an initialized declaration in a switch statement is the value of the declared variable if it has integral or enumeration type, or of that variable implicitly converted to integral or enumeration type otherwise. The value of a condition that is an expression is the value of the expression, contextually converted to bool for statements other than switch; if that conversion is ill-formed, the program is ill-formed. The value of the condition will be referred to as simply “the condition” where the usage is unambiguous.

5 If a condition can be syntactically resolved as either an expression or the declaration of a block-scope name, it is interpreted as a declaration.

6 In the decl-specifier-seq of a condition, each decl-specifier shall be either a type-specifier or constexpr.
