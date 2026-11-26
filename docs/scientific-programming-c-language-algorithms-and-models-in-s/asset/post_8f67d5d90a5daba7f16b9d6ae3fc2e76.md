
Table 3.4 Order of priority of arithmetic operators.

| Content |
|---|
| (negation, unary) |
| * (multiplication) / (division) % (modulus) |
| + (addition) - (subtraction, binary) |
| = (assignment) |

```
tc = tf - (offset * 5. / 9.);
```

instead of the correct expression

```
tc = (tf - offset) * 5. / 9.;
```

The parentheses are redundant if the operations respect the right order of priority. Instead, parentheses ( ) can be used to change the priority order as expressions contained within the most internal parenthesis are evaluated first.

Let us consider some examples on the priority of arithmetic operators.

```
a = 2; b = 3; c = 5;
d = a + b * c;
```

The variable d has value 17.

```
a = 2; b = 3; c = 5;
d = (a + b) * c;
```

The variable d has value 25.

```
a = 2; b = 3; c = 5;
d = a + (b * c);
```

The variable d has value 17. The parentheses are optional as they do not change the result.

Finally, let us return to the topic of type conversion, taking into account the different operators priority. As mentioned above, C automatically promotes types:

```
double a;
a = 9;
```

a has value 9.0, i.e., the decimal representation of the constant 9, which is here used without the decimal separator . Consider

```
double a;
a = 5 / 9;
```

the integer constant 5 is promoted to the rational number 5.0 as the second operand of / is the rational constant 9. Thus, the ratio is correctly computed as 0.555556 and assigned to a. Instead

```
double a;
a = 5 / 9;
```

results in the value 0 for a as the ratio between the two integer constants 5 and 9 is the integer part of 0.555556. Similarly,

```
int k;
k = 5 / 9;
```

assigns the value 0 to k. The integer constant 5 is promoted to the rational number 5.0, the ratio equals 0.555556 but is assigned to an integer variable, truncating the value to 0.

What happens if we write (tf - offset) * 5 / 9 without the decimal separator in 5 and 9 in Listing 3.1? In this case the result is less obvious than it seems. The multiplication and division operators have the same priority. However, as the compiler evaluates the expression from left to right, i.e., in (tf - offset) * 5 the constant 5 is promoted to double, everything is divided by the constant 9, which is also first promoted to a double, the result is correct.

Summarizing, in this case the expressions

- `(tf - offset) * 5. / 9.`
- `(tf - offset) * 5. / 9`
- `(tf - offset) * 5 / 9.`
- `(tf - offset) * 5 / 9`

all give the same result. This does not exempt us from paying particular attention to the use of the decimal separator . in rational constants. By now it should be clear that rewriting the previous conversion as

```
5 / 9 * (tf - offset)
```

gives 0 as a result. Likewise, let us examine the code

```
int k = 3;
double a, b;
a = k * 4 / 5;
b = k / 4 * k;
```

In arithmetics the fraction 4/5 equals 0.8 and both a and b equal 2.4. In C, however, the order of the operations is important and only the integer part of the expression k * 4/5 = 2.4 is evaluated, resulting in 2, which is then promoted into a double in a. For the variable b the difference is even more striking as b results to be 0! It suffices to introduce the . after the constant 4

```
int k = 3;
double a, b;
a = k * 4 / 5;
b = 4. / 5 * k;
```

to obtain the correct result for both a and b, i.e., 2.4.

## Exercise 3.1 - Conversion and priority

Evaluate the result of the following expressions in the C language, then explain the obtained results.

![](img/570d1241c963f2cc16893c13be889b10_103_0.png)

```
int i = 10, j = 4, k, n;
double a, b, c;
a = i + 3.5 * j;
k = (a - i) / j;
n = a - i / j;
b = (a - i) / j;
c = a - i / j;
```

### 3.3.2 Logical operators

In this section we discuss the operators corresponding to the logical operations described in Section 1.6.1. In C the binary operator AND is expressed by the symbol && and the binary operator OR by the symbol ||. Obviously, the rules explained in Section 1.6.1 and the corresponding truth tables remain valid. Also the unary logical negation operator ! exists, which produces the opposite logical value of the operand to which it is applied.

Some languages define a dedicated variable type, so-called boolean or logical, to treat values which are either true or false. In C, any expression which is equal to 0 when evaluated as an integer is defined as false, and everything which has a value different from 0 is defined as true. On the other hand, a true result produced by a logical expression has value 1. In Section 3.3.3 we discuss how this convention can be adopted in a non-obvious way.

Note that there does not exist an operator which corresponds to the XOR or exclusive OR. As mentioned in Section 1.6.1, there exist various ways to obtain a similar logical operation, one of which is a XOR b = ((a && b) || (!a && b)).

### 3.3.3 Other operators

To complete the C operator overview, we must include the comparative or relational operators and the sizeof() operator. We refer the reader to Chapter 14 for the discussion of operators on a single bit.

The relational operators listed in Table 3.5, serve to compare the values of variables. The expressions containing them result in either a true or false value depending on the outcome of the comparison.

| Operator | Relation |
| :--- | :--- |
| > | larger than |
| >= | larger than or equal to |
| < | smaller than |
| <= | smaller than or equal to |
| == | equal to |
| != | not equal to |

Note that the equal operator is defined as == and not as =, which is the assignment operator. Mixing up these two operators is one of the typical mistakes of newbies to programming in C.

We can now discuss the global priority hierarchy of the operators we discussed so far, which is given in Table 3.6. Remember that operators of the same priority are executed from left to right in the order in which they appear in a statement.

| Operator |
| :--- |
| ++ (post) -- (post) |
| ++ (pre) -- (pre) ! ~ (unary) |
| * / % |
| + - (binary) |
| < > |
| <= >= |
| == != |
| && |
| || |
| = += -= *= /= |

It is interesting to discuss some examples which include both logical and relational operators. What is the value of the variable b after executing the following statements ?

```
a = 2;
b = a == 2;
```

The answer is easy. First the expression a == 2 is evaluated since the equal operator == has a higher priority than the assignment operator =, and it is true. This result is set to the variable b, which therefore takes on the value 1.

```
a = 2; b = c; c = 5;
b = a >= c > b;
```

In this case the variable b takes on the value 0, as the variable a is smaller than the variable c, hence the expression a >= c is false.

The logical operators && || ! all have the same priority. Instead, the operators == and != have a lower priority than the former ones, but between them have an equal priority.

The sizeof() operator returns the number of bytes in memory for a given expression or variable type. For instance, the number of bytes of an int variable on a given system can be retrieved by including the following lines of code

```
a = sizeof(int);
```

where the variable a contains the desired information. The use of the sizeof() operator is discussed in more detail in Chapter 10.

Finally, we discuss the cast or conversion operator. In Section 3.3.1 we discussed implicit type conversion or promotion in mixed expressions. It is possible to perform an explicit type conversion to use, for example, an integer variable in decimal format without changing the variable in a permanent way. The cast operator is a unary operator which has a higher priority than the binary operators, as is the case for all unary operators.

The Syntax of the cast operator is

```
(new type) operand
```

Consider the following statements:

```
int i = 3;
double a;
a = (double) i / 2;
```

Without the `(double)` cast operator, the variable `a` would take the value 0. Instead, by including the `cast` operator the integer variable `i` is converted into a `double` only in the context of the expression where `(double)` operates, while the integer variable `i` itself remains equal to 3. The expression is promoted to a `double` and `a` takes the value 1.5.

## 3.4 Input/Output for beginners

Let us compile the Listing 3.1. The compilation does not give any errors and the program is executed without any problems. Nonetheless, we do not observe any effect of this experiment. The reason is simple: the Listing 3.1 does not contain any `input/output` statements, `I/O`, i.e., statements which receive external data or return data from the program to an external device. The most obvious extension of the program Listing 3.1 consists in asking the user to supply a value of $T_C$ for the variable `tc` and print the computed value of $T_F$ (`tf`) as this is simply the aim of a measurement unit conversion program!

Before entering the details of the syntax of I/O statements, we briefly discuss what receiving input or producing an output mean in practice. In today computers an interactive program can receive input from any device that has been designed for this aim, for instance, from the keyboard or a file on a disk. In both cases, the program receives data through a communication channel which is managed by the operating system. Programming languages supply `native` functions which operate as an interface between I/O services of the system. The same holds for producing output. A program may write on devices, such as a terminal or a file, by using output functions of the language which depend on the operating system services.

The C language uses the `scanf` function to receive input from the keyboard and the `scanf` function to receive input from a file. The output functions are `printf` to write to a terminal and `fprintf` to write to a file. These functions have a very complex syntax allowing one to use a variety of formats. In the remainder of this section, we illustrate just a part of the existing options and refer the reader to a C language manual for a complete overview [Kernighan and Ritchie (1988); Kelley and Pohl (1998)]. We anticipate that when using the `scanf` function a symbol of the C language is included whose meaning shall be clarified in Chapter 6. For now it suffices to follow the syntax of the command.
