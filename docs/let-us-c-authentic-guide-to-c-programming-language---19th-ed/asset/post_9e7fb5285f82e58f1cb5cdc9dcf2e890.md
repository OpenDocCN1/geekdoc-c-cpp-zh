
(d) No operator is assumed to be present. It must be written explicitly. In the following example, the multiplication operator after b must be explicitly written.

```
a = c.d.b(y)       usual arithmetic statement
a = c * d * b * ( x * y )   C statement
```

(e) There is no operator in C to perform exponentiation operation. Exponentiation has to be carried out as shown below:

```
float a ;
a = pow ( 3.0, 2.0 ) ;
printf ( "%f", a ) ;
```

Here pow( ) function is a standard library function. It is being used to raise 3.0 to the power of 2.0. The pow( ) function works only with real numbers, hence we used 3.0 and 2.0.

Note that for pow( ) to work, it is necessary to #include <math.h>. #include is a preprocessor directive. We would learn more about standard library functions in Chapter 8 and about preprocessor in Chapter 12.

You can explore other mathematical functions like abs( ), sqrt( ), sin( ), cos( ), tan( ), etc., declared in math.h on your own.

## Integer and Float Conversions

To effectively develop C programs, it is necessary to understand the rules used for implicit conversion of floating point and integer values. These are mentioned below. Note them carefully.

- (a) An arithmetic operation between an integer and integer always yields an integer result.
- (b) An operation between a real and real always yields a real result.
- (c) An operation between an integer and real always yields a real result. In this operation, the integer is first promoted to a real and then the operation is performed. Hence the result is real.

I think a few practical examples shown in Figure 2.1 would put the issue beyond doubt.

| Operation | Result | Operation | Result |
|---|---|---|---|
| 5 / 2 | 2 | 2 / 5 | 0 |
| 5.0 / 2 | 2.5 | 2.0 / 5 | 0.4 |
| 5 / 2.0 | 2.5 | 2 / 5.0 | 0.4 |
| 5.0 / 2.0 | 2.5 | 2.0 / 5.0 | 0.4 |

Figure 2.1 Integer and float conversion.

## Type Conversion in Assignments

If types of expressions on RHS and LHS of = are not same then the value of the expression on RHS is promoted or demoted depending on the type of the variable on left-hand side of =. For example, consider the following assignment statements:

```
int i;
float b;
i = 3.5;
b = 30;
```

Here though 3.5 is a **float**, it cannot be stored in i since it is an **int**. Hence 3.5 (**float**) is demoted to 3 (**int**) and then stored in i. Opposite happens in the next statement. Here, 30 is promoted to 30.0 and then stored in **b**, since **b** being a **float** variable cannot hold anything except a **float** value.

Instead of a simple expression used in the above examples, if a complex expression is used, still the same rules apply. For example, consider the following program fragment:

```
float a, b, c; int s;
s = a * b * c / 100 + 32 / 4 - 3 * 1.1;
```

Here, in the assignment statement, some operands are **ints** whereas others are **floats**. As we know, during evaluation of the expression, the **ints** would be promoted to **floats** and the result of the expression would be a **float**. But when this **float** value is assigned to **s**, it is again demoted to an **int** and then stored in **s**.

Observe the results of the arithmetic statements shown in Figure 2.2. It has been assumed that **k** is an integer variable and **a** is a real variable.

| Arithmetic Instruction | Result | Arithmetic Instruction | Result |
| :--- | :--- | :--- | :--- |
| k = 2 / 9 | 0 | a = 2 / 9 | 0.0 |
| k = 2.0 / 9 | 0 | a = 2.0 / 9 | 0.222222 |
| k = 2 / 9.0 | 0 | a = 2 / 9.0 | 0.222222 |
| k = 2.0 / 9.0 | 0 | a = 2.0 / 9.0 | 0.222222 |
| k = 9 / 2 | 4 | a = 9 / 2 | 4.0 |
| k = 9.0 / 2 | 4 | a = 9.0 / 2 | 4.5 |
| k = 9 / 2.0 | 4 | a = 9 / 2.0 | 4.5 |
| k = 9.0 / 2.0 | 4 | a = 9.0 / 2.0 | 4.5 |

Figure 2.2 Type conversion in assignments.

Note that though the following statements give the same result, 0, the results are obtained differently.

```
k = 2 / 9 ;
k = 2.0 / 9 ;
```

In the first statement, since both 2 and 9 are integers, the result is an integer, i.e. 0. This 0 is then assigned to k. In the second statement 9 is promoted to 9.0 and then the division is performed. Division yields 0.222222. However, this cannot be stored in k, k being an int. Hence it is demoted to 0 and then stored in k.

## Hierarchy of Operations

While evaluating an arithmetic statement, some issues may crop up. For example, does the expression 2 * x - 3 * y correspond to (2x)-(3y) or to 2(x-3y)? Similarly, does A / B * C correspond to A / (B * C) or to (A / B) * C? To answer these questions satisfactorily, one has to understand the 'hierarchy' of operations. The priority or precedence in which the operations are performed is called the hierarchy of operations. The hierarchy of commonly used operators is shown in Figure 2.3.

| Priority | Operators | Description |
| :--- | :--- | :--- |
| 1st | * / % | Multiplication, Division, Modular division |
| 2nd | + - | Addition, Subtraction |
| 3rd | = += -= | Assignment |

Figure 2.3 Hierarchy of operators.

Within parentheses the same hierarchy as mentioned in Figure 2.3 is operative. Also, if there are more than one set of parentheses, the operations within the innermost parentheses would be performed first, followed by the operations within the second innermost pair and so on.

A few examples would clarify the issue further.

### Example 2.1: Determine the hierarchy of operations and evaluate the following expression, assuming that i is an integer variable:

```
i = 2 * 3 / 4 + 4 / 4 + 8 - 2 + 5 / 8      operation: *
i = 6 / 4 + 4 / 4 + 8 - 2 + 5 / 8        operation: /
i = 1 + 4 / 4 + 8 - 2 + 5 / 8            operation: /
i = 1 + 1 + 8 - 2 + 5 / 8                operation: /
i = 1 + 1 + 8 - 2 + 0                    operation: /
i = 2 + 8 - 2 + 0                        operation: +
i = 10 - 2 + 0                           operation: +
i = 8 + 0                                operation: -
i = 8                                    operation: +
```

Note that 6 / 4 gives 1 and not 1.5 because 6 and 4 both are integers and therefore 6 / 4 must evaluate to an integer. Similarly, 5 / 8 evaluates to zero, since 5 and 8 are integers and hence 5 / 8 must return an integer value.

### Example 2.2: Determine the hierarchy of operations and evaluate the following expression, assuming that k is a float variable:

```
k = 3 / 2 * 4 + 3 / 8
k = 1 * 4 + 3 / 8         operation: /
k = 4 + 3 / 8             operation: *
k = 4 + 0                 operation: /
k = 4                     operation: +
```

Note that 3 / 8 gives zero, again for the same reason mentioned in the previous example.

All the 45 operators in C are ranked according to their precedence. We haven't encountered many of these operators, so we won't pursue the subject of precedence any further here. A full-fledged list of all operators and their precedence is given in Appendix B.

So far, we have seen how arithmetic statements written in C are evaluated. But our knowledge would be incomplete unless we know how to convert a general algebraic expression to a C statement. Some examples of algebraic expressions and their equivalent C expressions are shown in Figure 2.4.

| Algebraic Expression | C Expression |
|---|---|
| a x b - c x d | a * b - c * d |
| (m + n) (a + b) | (m + n) * (a + b) |
| 3x^4 + 2x + 5 | 3 * x * x * x * x + 2 * x + 5 |
| (a + b + c) / (d + e) | (a + b + c) / (d + e) |
| (2by)/(d+1) - x/(3(z+y)) | 2 * b * y / (d + 1) - x / (3 * (z + y)) |

Figure 2.4 Algebraic expressions and their C equivalent.

## Associativity of Operators

When an expression contains two operators of equal priority, the tie between them is settled using associativity of operators. All operators in C either have Left to Right associativity or Right to Left associativity. Let us understand this with the help of a few examples.

Consider the expression a = 3 / 2 * 5 ;

Here there is a tie between operators of same priority, that is between / and *. This tie is settled using the associativity of / and *. Both enjoy Left to Right associativity. Therefore firstly / operation is done followed by *.

Consider one more expression.

```
a = b = 3 ;
```

Here, both assignment operators have the same priority. So, order of operations is decided using associativity of = operator. = associates from Right to Left. Therefore, second = is performed earlier than first =.
