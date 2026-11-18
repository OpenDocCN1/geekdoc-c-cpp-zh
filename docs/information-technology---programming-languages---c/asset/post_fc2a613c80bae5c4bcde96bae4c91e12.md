
- B. Since the result has type “pointer to member of D of type cv T”, it can be dereferenced with a D object. The result is the same as if the pointer to member of B were dereferenced with the B subobject of D. The null member pointer value is converted to the null member pointer value of the destination type.57

## 4.12 Boolean conversions

- 1 A prvalue of arithmetic, unscoped enumeration, pointer, or pointer to member type can be converted to a prvalue of type bool. A zero value, null pointer value, or null member pointer value is converted to false; any other value is converted to true. A prvalue of type std::nullptr_t can be converted to a prvalue of type bool; the resulting value is false.

## 4.13 Integer conversion rank

- 1 Every integer type has an integer conversion rank defined as follows:

  - No two signed integer types other than char and signed char (if char is signed) shall have the same rank, even if they have the same representation.
  - The rank of a signed integer type shall be greater than the rank of any signed integer type with a smaller size.
  - The rank of long long int shall be greater than the rank of long int, which shall be greater than the rank of int, which shall be greater than the rank of short int, which shall be greater than the rank of signed char.
  - The rank of any unsigned integer type shall equal the rank of the corresponding signed integer type.
  - The rank of any standard integer type shall be greater than the rank of any extended integer type with the same size.
  - The rank of char shall equal the rank of signed char and unsigned char.
  - The rank of bool shall be less than the rank of all other standard integer types.
  - The ranks of char16_t, char32_t, and wchar_t shall equal the ranks of their underlying types (3.9.1).
  - The rank of any extended signed integer type relative to another extended signed integer type with the same size is implementation-defined, but still subject to the other rules for determining the integer conversion rank.
  - For all integer types T1, T2, and T3, if T1 has greater rank than T2 and T2 has greater rank than T3, then T1 shall have greater rank than T3.

> [Note: The integer conversion rank is used in the definition of the integral promotions (4.5) and the usual arithmetic conversions (Clause 5). — end note]

57) The rule for conversion of pointers to members (from pointer to member of base to pointer to member of derived) appears inverted compared to the rule for pointers to objects (from pointer to derived to pointer to base) (4.10, Clause 10). This inversion is necessary to ensure type safety. Note that a pointer to member is not an object pointer or a function pointer and the rules for conversions of such pointers do not apply to pointers to members. In particular, a pointer to member cannot be converted to a void*.

## 5 Expressions [expr]

> [Note: Clause 5 defines the syntax, order of evaluation, and meaning of expressions.58) An expression is a sequence of operators and operands that specifies a computation. An expression can result in a value and can cause side effects. — end note]

> [Note: Operators can be overloaded, that is, given meaning when applied to expressions of class type (Clause 9) or enumeration type (7.2). Uses of overloaded operators are transformed into function calls as described in 13.5. Overloaded operators obey the rules for syntax specified in Clause 5, but the requirements of operand type, value category, and evaluation order are replaced by the rules for function call. Relations between operators, such as ++a meaning a=a+1, are not guaranteed for overloaded operators (13.5), and are not guaranteed for operands of type bool. — end note]

Clause 5 defines the effects of operators when applied to types for which they have not been overloaded. Operator overloading shall not modify the rules for the built-in operators, that is, for operators applied to types for which they are defined by this Standard. However, these built-in operators participate in overload resolution, and as part of that process user-defined conversions will be considered where necessary to convert the operands to types appropriate for the built-in operator. If a built-in operator is selected, such conversions will be applied to the operands before the operation is considered further according to the rules in Clause 5; see 13.3.1.2, 13.6.

If during the evaluation of an expression, the result is not mathematically defined or not in the range of representable values for its type, the behavior is undefined. [Note: most existing implementations of C++ ignore integer overflows. Treatment of division by zero, forming a remainder using a zero divisor, and all floating point exceptions vary among machines, and is usually adjustable by a library function. — end note]

If an expression initially has the type “reference to T” (8.3.2, 8.5.3), the type is adjusted to T prior to any further analysis. The expression designates the object or function denoted by the reference, and the expression is an lvalue or an xvalue, depending on the expression.

> [Note: An expression is an xvalue if it is:
> - the result of calling a function, whether implicitly or explicitly, whose return type is an rvalue reference to object type,
> - a cast to an rvalue reference to object type,
> - a class member access expression designating a non-static data member of non-reference type in which the object expression is an xvalue, or
> - a .* pointer-to-member expression in which the first operand is an xvalue and the second operand is a pointer to data member.]

In general, the effect of this rule is that named rvalue references are treated as lvalues and unnamed rvalue references to objects are treated as xvalues; rvalue references to functions are treated as lvalues whether named or not. — end note]

[Example:
```
struct A {
int m;
};
&& operator+(A, A);
&& f();

A a;
&& ar = static_cast<&&>(a);
```
]

58) The precedence of operators is not directly specified, but it can be derived from the syntax.

The expressions f(), f(m), static_cast<&&>(a), and a + a are xvalues. The expression ar is an lvalue. — end example]

- 7 In some contexts, unevaluated operands appear (5.2.8, 5.3.3, 5.3.7, 7.1.6.2). An unevaluated operand is not evaluated. [Note: In an unevaluated operand, a non-static class member may be named (5.1) and naming of objects or functions does not, by itself, require that a definition be provided (3.2). — end note]

- 8 Whenever a glvalue expression appears as an operand of an operator that expects a prvalue for that operand, the lvalue-to-value (4.1), array-to-pointer (4.2), or function-to-pointer (4.3) standard conversions are applied to convert the expression to a prvalue. [Note: because cv-qualifiers are removed from the type of an expression of non-class type when the expression is converted to a prvalue, an lvalue expression of type const int can, for example, be used where a prvalue expression of type int is required. — end note]

- 9 Many binary operators that expect operands of arithmetic or enumeration type cause conversions and yield result types in a similar way. The purpose is to yield a common type, which is also the type of the result. This pattern is called the usual arithmetic conversions, which are defined as follows:

  - If either operand is of scoped enumeration type (7.2), no conversions are performed; if the other operand does not have the same type, the expression is ill-formed.
  - If either operand is of type long double, the other shall be converted to long double.
  - Otherwise, if either operand is double, the other shall be converted to double.
  - Otherwise, if either operand is float, the other shall be converted to float.
  - Otherwise, the integral promotions (4.5) shall be performed on both operands.59) Then the following rules shall be applied to the promoted operands:

    - If both operands have the same type, no further conversion is needed.
    - Otherwise, if both operands have signed integer types or both have unsigned integer types, the operand with the type of lesser integer conversion rank shall be converted to the type of the operand with greater rank.
    - Otherwise, if the operand that has unsigned integer type has rank greater than or equal to the rank of the type of the other operand, the operand with signed integer type shall be converted to the type of the operand with unsigned integer type.
    - Otherwise, if the type of the operand with signed integer type can represent all of the values of the type of the operand with unsigned integer type, the operand with unsigned integer type shall be converted to the type of the operand with signed integer type.
    - Otherwise, both operands shall be converted to the unsigned integer type corresponding to the type of the operand with signed integer type.

59) As a consequence, operands of type bool, char16_t, char32_t, wchar_t, or an enumerated type are converted to some integral type.
