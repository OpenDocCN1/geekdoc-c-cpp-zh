
Unary operator overload resolution (§7.3.3) is applied to select a specific operator implementation. Predefined ++ and -- operators exist for the following types: sbyte, byte, short, ushort, int, uint, long, ulong, char, float, double, decimal, and any enum type. The predefined ++ operators return the value produced by adding 1 to the operand, and the predefined -- operators return the value produced by subtracting 1 from the operand. In a checked context, if the result of this addition or subtraction is outside the range of the result type and the result type is an integral type or enum type, a System.OverflowException is thrown.

The runtime processing of a prefix increment or decrement operation of the form ++x or --x consists of the following steps:

- If x is classified as a variable:
  - x is evaluated to produce the variable.
  - The selected operator is invoked with the value of x as its argument.
  - The value returned by the operator is stored in the location given by the evaluation of x.
  - The value returned by the operator becomes the result of the operation.
- If x is classified as a property or indexer access:
  - The instance expression (if x is not static) and the argument list (if x is an indexer access) associated with x are evaluated, and the results are used in the subsequent get and set accessor invocations.
  - The get accessor of x is invoked.
  - The selected operator is invoked with the value returned by the get accessor as its argument.
  - The set accessor of x is invoked with the value returned by the operator as its value argument.

> **VLADIMIR RESHETNIKOV** If either the get-accessor or set-accessor is missing or is not accessible, a compile-time error occurs.

- The value returned by the operator becomes the result of the operation.

The ++ and -- operators also support postfix notation (§7.6.9). Typically, the result of x++ or x-- is the value of x before the operation, whereas the result of ++x or --x is the value of x after the operation. In either case, x itself has the same value after the operation.

> **ERIC LIPPERT** Note the weasel word "typically" in the specification. Indeed, this is almost always the case, but the specification does not *require* that to be the case. The value of x after the operation could be any old thing; someone could be mutating x on another thread, x could be a property that returns random values when you call its getter, and so on.
>
> Consider this code:
> `index = 0; value = this.arr[index++];`
>
> I often hear this code described as follows: "This gets the element at index zero and then increments index to one; the increment happens after the array lookup because the ++ comes after the index." If you read the specification carefully, you'll see that this statement is completely wrong. The correct order of events is (1) remember the current value of index, (2) increment index, and (3) do the array lookup using the remembered value. The increment happens *before* the lookup, not after it.

## 7.7.6 Cast Expressions

A cast-expression is used to explicitly convert an expression to a given type.

```
cast-expression:
  ( type ) unary-expression
```

A cast-expression of the form (T)E, where T is a type and E is a unary-expression, performs an explicit conversion (§6.2) of the value of E to type T. If no explicit conversion exists from E to T, a binding-time error occurs. Otherwise, the result is the value produced by the explicit conversion. The result is always classified as a value, even if E denotes a variable.

> **ERIC LIPPERT** The cast operator is a bit of an odd duck, both because of its unusual syntax and because of its semantics. A cast operator is usually used to mean either (1) I claim that at runtime the value will not be of the cast type; do whatever it takes to make me a new value of the required type; or (2) I claim that at runtime the value *will* be of the cast type; verify my claim by throwing an exception if I'm wrong. The attentive reader will note that these are *opposites*. Though it's a neat trick to have one operator do two opposite things, as a result, it's easy to get confused about what the cast operator is *actually* doing.

The grammar for a cast-expression leads to certain syntactic ambiguities. For example, the expression (x)-y could be interpreted either as a cast-expression (a cast of -y to type x) or as an additive-expression combined with a parenthesized-expression (which computes the value x - y).

To resolve cast-expression ambiguities, the following rule exists: A sequence of one or more tokens (§2.3.3) enclosed in parentheses is considered the start of a cast-expression only if at least one of the following conditions is true:

- The sequence of tokens is correct grammar for a type, but not for an expression.
- The sequence of tokens is correct grammar for a type, and the token immediately following the closing parentheses is the token '.', the token '[', the token '(', an identifier (§2.4.1), a literal (§2.4.4), or any keyword (§2.4.3) except as and is.

The term “correct grammar” above means only that the sequence of tokens must conform to the particular grammatical production. It specifically does not consider the actual meaning of any constituent identifiers. For example, if x and y are identifiers, then x.y is correct grammar for a type, even if x.y does not actually denote a type.

From the disambiguation rule it follows that, if x and y are identifiers, (x).y, (x)(y), and (x)[y] are cast-expressions, but (x) - y is not, even if x identifies a type. However, if x is a keyword that identifies a predefined type (such as int), then all four forms are cast-expressions (because such a keyword could not possibly be an expression by itself).

## 7.8 Arithmetic Operators

The *, /, %, +, and - operators are called the arithmetic operators.

```
multiplicative-expression:
unary-expression
multiplicative-expression * unary-expression
multiplicative-expression / unary-expression
multiplicative-expression % unary-expression
```

```
additive-expression:
multiplicative-expression
additive-expression + multiplicative-expression
additive-expression - multiplicative-expression
```

If an operand of an arithmetic operator has the compile-time type dynamic, then the expression is dynamically bound (§7.2.2). In this case the compile-time type of the expression is dynamic, and the resolution described below will take place at runtime using the runtime type of those operands that have the compile-time type dynamic.

> **PETER SESTOFT** When a value of a simple type such as `double` is assigned to a variable of type `dynamic`, it must typically be boxed (stored as an object in the heap) at runtime. Thus arithmetic computations with operands of type `dynamic` are likely to be slower than those with simple compile-time types. For instance, this loop is roughly six times slower (on Microsoft .NET 4.0) than if `sum` were declared to have type `double`:
> ```
> dynamic sum = 0;
> for (int i=0; i<count; i++)
>     sum += (1.0 * i);
> ```
> Actually, this is very fast compared to arithmetics in some other dynamically typed languages.

### 7.8.1 Multiplication Operator

For an operation of the form x * y, binary operator overload resolution (§7.3.4) is applied to select a specific operator implementation. The operands are converted to the parameter types of the selected operator, and the type of the result is the return type of the operator.

The predefined multiplication operators are listed below. The operators all compute the product of x and y.

- Integer multiplication:
  - `int operator *(int x, int y);`
  - `uint operator *(uint x, uint y);`
  - `long operator *(long x, long y);`
  - `ulong operator *(ulong x, ulong y);`

In a checked context, if the product is outside the range of the result type, a System.OverflowException is thrown. In an unchecked context, overflows are not reported and any significant high-order bits outside the range of the result type are discarded.

- Floating point multiplication:
  - `float operator *(float x, float y);`
  - `double operator *(double x, double y);`

The product is computed according to the rules of IEEE 754 arithmetic. The following table lists the results of all possible combinations of non-zero finite values, zeros, infinities, and NaNs. In the table, x and y are positive finite values; z is the result of x * y. If the result is too large for the destination type, z is infinity. If the result is too small for the destination type, z is zero.
