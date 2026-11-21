A conditional expression has this syntax:

```
<conditional-expression> ::=
    if <expression> then <expression> else <expression>
```

The <expression> in the if part must have the type bool, and the <expression> in the then part must have the same type as the <expression> in the else part. If the <expression> in the if part is true, the <expression> in the then part is evaluated and gives the value for the whole <conditional-expression>. Otherwise, the <expression> in the else part is evaluated and gives the value for the whole <conditional-expression>. Like the orelse and andalso operators described above, the conditional expression is short-circuiting. The only part evaluated is the one actually needed.

# 5.6 Type Conversion and Function Application

Here is an example of a type error in ML:

```
- 1 * 2;
val it = 2 : int
- 1.0 * 2.0;
val it = 2.0 : real
- 1.0 * 2;
Error: operator and operand don't agree [literal]
  operator domain: real * real
  operand:         real * int
  in expression:
  1.0 * 2
```

The first two expressions evaluated correctly. We have already seen that the * operator, and others like + and -, work on different types of pairs. When the same operator works differently on different types of operands, it is said to be overloaded. Chapter 8 will discuss overloading further. The + operator has one definition that applies to a pair of int values and another that applies to a pair of real values. But it does not have a definition that applies if the first operand is a real and the second is an int, so the third expression in the example above causes a type error.

In many languages, including Java, a mixed-type expression like 1.0 * 2 would be handled without error by converting the integer operand to a real number before multiplying. ML does not work this way. It has predefined functions that a program can use to convert values from one type to another, but it never does such conversions automatically.