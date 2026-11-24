
The restrict keyword can be used with pointers. It is a hint to the compiler for optimization (similar to the register keyword for variables). The restrict keyword specifies to the compiler that the pointer will be the only reference to a particular object—that is, it will not be referenced by any other pointer within the same scope. The lines

```
int * restrict intPtrA;
int * restrict intPtrB;
```

tell the compiler that, for the duration of the scope in which intPtrA and intPtrB are defined, they will never access the same value. Their use for pointing to integers (in an array, for example) is mutually exclusive.

## Expressions

Variable names, function names, message expressions, array names, constants, function calls, array references, and structure and union references are all considered expressions. Applying a unary operator (where appropriate) to one of these expressions is also an expression, as is combining two or more of these expressions with a binary or ternary operator. Finally, an expression enclosed within parentheses is also an expression.

An expression of any type other than void that identifies that a data object is called an lvalue. If it can be assigned a value, it is known as a modifiable lvalue.

Modifiable lvalue expressions are required in certain places. The expression on the left side of an assignment operator must be a modifiable lvalue. The unary address operator can be applied only to a modifiable lvalue or a function name. Finally, the increment and decrement operators can be applied only to modifiable lvalues.

## Summary of Objective-C Operators

Table B.4 summarizes the various operators in the Objective-C language. These operators are listed in order of decreasing precedence, and operators grouped together have the same precedence.

As an example of how to use Table B.4, consider the following expression:

```
b | c & d * e
```

The multiplication operator has higher precedence than both the bitwise OR and bitwise AND operators because it appears above both of these in Table B.4. Similarly, the bitwise AND operator has higher precedence than the bitwise OR operator because the former appears above the latter in the table. Therefore, this expression would be evaluated as

```
b | ( c & ( d * e ) )
```

Now, consider the following expression:

```
b * c * d
```

## Appendix B Objective-C 2.0 Language Summary

Table B.4 Summary of Objective-C Operators

| Operator | Description | Associativity |
| :--- | :--- | :--- |
| () | Function call | |
| [] | Array element reference or message expression | |
| -> | Pointer to structure member reference | Left to right |
| . | Structure member reference or method call | |
| - | Unary minus | |
| + | Unary plus | |
| ++ | Increment | |
| -- | Decrement | |
| ! | Logical negation | |
| ~ | Ones complement | Right to left |
| * | Pointer reference (indirection) | |
| & | Address | |
| sizeof | Size of an object | |
| (type) | Type cast (conversion) | |
| * | Multiplication | |
| / | Division | Left to right |
| % | Modulus | |
| + | Addition | Left to right |
| - | Subtraction | |
| << | Left shift | Left to right |
| >> | Right shift | |
| < | Less than | |
| <= | Less than or equal to | Left to right |
| > | Greater than | |
| >= | Greater than or equal to | |
| == | Equality | Left to right |
| != | Inequality | |
| & | Bitwise AND | Left to right |
| ^ | Bitwise XOR | Left to right |
| \| | Bitwise OR | Left to right |
| && | Logical AND | Left to right |
| \|\| | Logical OR | Left to right |
| ? : | Conditional | Right to left |
| = *= /= %= += -= <<= >>= &= ^= |= | Assignment operators | Right to left |
| , | Comma operator | Right to left |

Because the modulus and multiplication operators appear in the same grouping in Table B.4, they have the same precedence. The associativity listed for these operators is left to right, indicating that the expression would be evaluated as follows:

```
( b * c ) * d
```

As another example, the expression

```
++a--b
```

would be evaluated as

```
++(a--b)
```

because the -> operator has higher precedence than the + operator.

Finally, because the assignment operators group from right to left, the statement

```
a = b = 0;
```

would be evaluated as

```
a = (b = 0);
```

which would have the net result of setting the values of a and b to 0. In the case of the expression

```
x[i] + ++i
```

it is not defined whether the compiler will evaluate the left side of the plus operator or the right side first. Here, the way that it's done affects the result because the value of i might be incremented before x[i] is evaluated.

Another case in which the order of evaluation is not defined is in the expression shown here:

```
x[i] = ++i
```

In this situation, it is not defined whether the value of i will be incremented before or after its value is used to index into x.

The order of evaluation of function and method arguments is also undefined. Therefore, in the function call

```
f (i, ++i);
```

or in the message expression

```
[myFract setTo: i over: ++i];
```

i might be incremented first, thereby causing the same value to be sent as the two arguments to the function or method.

The Objective-C language guarantees that the && and || operators will be evaluated from left to right. Furthermore, in the case of &&, it is guaranteed that the second operand will not be evaluated if the first is 0; in the case of ||, it is guaranteed that the second operand will not be evaluated if the first is nonzero. This fact is worth considering when forming expressions such as

```
if ( [dataFlag && [myData checkData] ]
```

because, in this case, checkData is invoked only if the value of dataFlag is 0. As another example, if the array object is defined to contain n elements, the statement that begins

```
if (index >= 0 && index < n && (aObjectAtIndex: index) == 0)
```

references the element contained in the array only if index is a valid subscript into the array.

## Constant Expressions

A constant expression is an expression in which each of the terms is a constant value. Constant expressions are required in the following situations:

- 1. As the value after a case in a switch statement
- 2. For specifying the size of an array
- 3. For assigning a value to an enumeration identifier
- 4. For specifying the bit field size in a structure definition
- 5. For assigning initial values to external or static variables
- 6. For specifying initial values to global variables
- 7. As the expression following the #if in a #if preprocessor statement

In the first four cases, the constant expression must consist of integer constants, character constants, enumeration constants, and sizeof expressions. The only operators that can be used are the arithmetic operators, bitwise operators, relational operators, conditional expression operator, and type cast operator.

In the fifth and sixth cases, in addition to the rules cited earlier, the address operator can be implicitly or explicitly used. However, it can be applied only to external or static variables or functions. So, for example, the expression

```
&x + 10
```

would be a valid constant expression, provided that x is an external or static variable. Furthermore, the expression

```
&a[10] - 5
```

is a valid constant expression if a is an external or static array. Finally, because &a[0] is equivalent to the expression a

```
a + sizeof (char) * 100
```

is also a valid constant expression.

For the last situation that requires a constant expression (after the #if), the rules are the same as for the first four cases, except the sizeof operator, enumeration constants, and type cast operator cannot be used. However, the special defined operator is permitted (see the section “The #if Directive”).

## Arithmetic Operators

Given that
a, b are expressions of any basic data type except void;
i, j are expressions of any integer data type;
the expression

- -a negates the value of a;
- +a gives the value of a;
- a + b adds a with b;
- a - b subtracts b from a;
- a * b multiplies a by b;
- a / b divides a by b;
- i % j gives the remainder of i divided by j.

In each expression, the usual arithmetic conversions are performed on the operands (see the section “Conversion of Basic Data Types”). If a is unsigned, -a is calculated by first applying integral promotion to it, subtracting the result from the largest value of the promoted type, and adding 1 to the result.

If two integral values are divided, the result is truncated. If either operand is negative, the direction of the truncation is not defined (that is, -3 / 2 can produce -1 on some machines and -2 on others); otherwise, truncation is always toward 0 (3 / 2 always produces 1). See the section “Basic Operations with Pointers” for a summary of arithmetic operations with pointers.

## Logical Operators

Given that
a, b are expressions of any basic data type except void, or are both pointers;
the expression

- a && b has the value 1 if both a and b are nonzero and 0 otherwise (and b is evaluated only if a is nonzero);
- a || b has the value 1 if either a or b is nonzero and 0 otherwise (and b is evaluated only if a is 0);
- ! a has the value 1 if a is 0, and 0 otherwise.
