
## Operator Precedence

An operator's precedence determines its order of evaluation. Table 4.6 lists the precedence of all C operators so far, from highest to lowest.

The table shows that function calls are evaluated first. The unary operators, ! (not), + (plus sign), - (minus sign), and & (address of), which have a single operand, are evaluated second. Next come all the binary operators in the sequence: arithmetic, relational, equality, and logical (&& and then ||). The assignment operator (=) is evaluated last. Notice that the precedence of operators + and - depends on whether they have one operand or two. In the expression

```
-x - y * z
```

The unary minus is evaluated first (-x), then *, and then the second - .

You can use parentheses to change the order of operator evaluation. In the expression

```
(x < y || x < z) && x > 0.0
```

C evaluates || before &&.

If you remove the parentheses from the expression, C would evaluate && before ||, thereby changing the meaning of the expression.

You can also use parentheses to clarify the meaning of expressions. If x, min, and max are type double, the C compiler will interpret the expression

```
x + y < min + max
```

correctly as

```
(x + y) < (min + max)
```

because + has higher precedence than <, but the second expression is clearer.

| Operator | Precedence |
|---|---|
| function calls | highest (evaluated first) |
| ! + - & (unary operators) | |
| * / % | |
| + - | |
| < <= > >= | |
| == != | |
| && | |
| || | |
| = | lowest (evaluated last) |

unary operator
an operator that has one operand

## EXAMPLE 4.2

Expressions 1 to 4 below contain different operands and operators. Each expression's value is given in the corresponding comment, assuming x, y, and z are type double, flag is type int, and the variables have the values

| x | y | z | flag |
|---|---|---|---|
| 3.0 | 4.0 | 2.0 | 0 |

- 1. `!flag` ... `/* !0 is 1 (true) */`
- 2. `x + y / z <= 3.5` ... `/* 5.0 <= 3.5 is 0 (false) */`
- 3. `!flag || (y + z >= x - z)` ... `/* 1 || 1 is 1 (true) */`
- 4. `!(flag || (y + z >= x - z))` ... `/* !(0 || 1) is 0 (false) */`

Figure 4.1 shows the evaluation tree and step-by-step evaluation for expression 3.

## Short-Circuit Evaluation

Although Fig. 4.1 shows the evaluation of the entire logical expression, C evaluates only part of the expression. An expression of the form a || b must be true if a is true. Consequently, C stops evaluating the expression when it determines that the value of !flag is 1 (true).

Similarly, an expression of the form a && b must be false if a is false, so C would stop evaluating such an expression if its first operand evaluates to 0. This

### FIGURE 4.1 Evaluation Tree and Step-by-Step Evaluation for !flag || (y + z >= x - z)

![](img/e2e5ec857f54673e4aa2136a3f11f564_199_0.png)

### FIGURE 4.2
Range of True Values for
min < x && x < max
short-circuit evaluation
stopping evaluation of a logical expression as soon as its value can be determined

![](img/e2e5ec857f54673e4aa2136a3f11f564_200_0.png)

technique of stopping evaluation of a logical expression as soon as its value can be determined is called **short-circuit evaluation**.

We can use short-circuit evaluation to prevent potential run-time errors. The condition (num % div == 0) tests whether div is a divisor of num. For example, if num is 6 and div is 2, the remainder is 0 so the condition is true. If num is 6 and div is 4, the remainder is 2 so the condition is false.

What if div is 0? In this case, the remainder calculation would cause a *division by zero* run-time error. However, we can prevent this error by using the revised condition (div != 0 && (num % div == 0)). The remainder would not be calculated when div is 0 because div != 0 is false.

## Writing English Conditions in C

To solve programming problems, you must convert conditions expressed in English to C. Many algorithm steps require testing to see if a variable's value is within a specified range of values. For example, if min represents the lower bound of a range of values and max represents the upper bound (min is less than max), the expression min <= x && x <= max tests whether x lies within the range min through max, inclusive. In Fig. 4.2 this range is shaded. The expression is 1 (true) if x lies within this range and 0 (false) if x is outside the range.

### EXAMPLE 4.3

Table 4.7 shows some English conditions and the corresponding C expressions. Each expression is evaluated assuming x is 3.0, y is 4.0, and z is 2.0.

| English Condition | Logical Expression | Evaluation |
|---|---|---|
| x and y are greater than z | x > z && y > z | 1 && 1 is 1 (true) |
| x is equal to 1.0 or 3.0 | x == 1.0 || x == 3.0 | 0 || 1 is 1 (true) |
| x is in the range z to y, inclusive | z <= x && x <= y | 1 && 1 is 1 (true) |
| x is outside the range z to y | !(z <= x && x <= y)<br>z > x || x > y | !(1 && 1) is 0 (false)<br>0 || 0 is 0 (false) |

![](img/e2e5ec857f54673e4aa2136a3f11f564_201_0.png)

The first logical expression shows the C code for the English condition “x and y are greater than z.” You may be tempted to write this as

```
x && y > z /* invalid logical expression */
```

However, if we apply the precedence rules to this expression, we quickly see that it does not have the intended meaning. Also, the type double variable x is an invalid operand for the logical operator &&.

The third logical expression shows the C code for the mathematical relationship z <= x <= y. The boundary values, 2.0 and 4.0, are included in the range of x values that yield a true result.

The last table entry shows a pair of logical expressions that are true when x is outside the range bounded by z and y. We get the first expression in the pair by complementing the expression just above it. The second expression states that x is outside the range if z is larger than x or x is larger than y. In Fig. 4.3 the shaded areas represent the values of x that yield a true result. Both y and z are excluded from the set of values that yield a true result.

## Comparing Characters

We can also compare characters in C using the relational and equality operators. Table 4.8 shows some examples of these comparisons.

The first three lines of Table 4.8 show that the digits, characters, and letters are ordered as expected (that is, '0' < '1' < '2' < ... < '8' < '9' and 'a' < 'b' < 'c' ... < 'y' < 'z'). The next two lines show that the lowercase and uppercase form of

| Expression | Value |
|---|---|
| '9' >= '0' | 1 (true) |
| 'a' < 'e' | 1 (true) |
| 'B' <= 'A' | 0 (false) |
| 'z' == 'z' | 1 (true) |
| 'a' <= 'A' | system dependent |
| 'a' <= ch && ch <= 'z' | 1 (true) if ch is a lowercase letter |

the same letter have different values and their order is system dependent. The expression 'a' <= 'a' is false for ASCII (see Table 2.7). The last entry shows an expression that is true if ch is a lowercase letter. (On some systems, this expression also will be true for some characters that are not lowercase letters.)

## Logical Assignment

The simplest form of a logical expression in C is a single int value or variable intended to represent the value true or false. We can use assignment statements to set such variables to true (a nonzero value) or false (0).

```
EXAMPLE 4.4

Given the declarations

int age;        /* input - a person's age     */
char gender;    /* input - a person's gender  */
int senior_citizen; /* logical - indicates senior status */

Assume that a value of 1 for senior_citizen indicates that the person is a senior citizen (65 years old or over). You can use the assignment statement

senior_citizen = 1;   /* Set senior status */

to set senior_citizen to true.

A more likely scenario is to set the value of senior_citizen based on the value scanned into age:

scanf("%d", &age);        /* Read the person's age */
senior_citizen = (age >= 65);   /* Set senior status */

In the assignment above, the condition in parentheses evaluates first. Its value is 1 (true) if the value scanned into age is 65 or greater. Consequently, the value of senior_citizen is true when age satisfies the condition and false otherwise.

The logical operators &&, ||, and ! can be applied to senior_citizen. The expression

!senior_citizen

is 1 (true) if the value of age is less than 65. Finally, the logical expression

senior_citizen && gender == 'M'

is 1 (true) if senior_citizen is 1 (true) and the character in gender is M.
```
