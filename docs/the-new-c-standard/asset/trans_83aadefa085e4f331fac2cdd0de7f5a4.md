

表达式的真实状态）。因此，估计开发者处理逻辑表达式的性能，不仅仅涉及一个关于他们如何处理数学逻辑的模型。

While minimizing the number of operands in a boolean expression may have appeal to mathematically oriented developers, the result may be an expression that requires more effort to comprehend. It is not yet possible to calculate the reader effort required to comprehend a particular boolean expression. For this reason the following guideline recommendation relies on the judgment of those performing the code review.

## 布尔表达式应以有助于尽量减少读者理解所需精力的形式编写。

A comment associated with the simplified expression can be notated in at least two ways: using equations or by displaying the logic table. Few developers are sufficiently practiced at boolean algebra to be able to fluently manipulate expressions; a lot of thought is usually required. A logic table highlights all combinations of operands and, for small numbers of inputs, is easily accommodated in a comment.

Table 1248.1: Various identities in boolean algebra expressed using the || and && operators. Use of these identities may change the number of times a particular expression is evaluated (which is sometimes the rationale for rewriting it). The relative order in which expressions are evaluated may also change (e.g., when A==1 and B==0 in (A && B) || (A && C) the order of evaluation is A=> B=> A=> C, but after use of the distributive law the order becomes A=> B=> C).

| 是否保留相对顺序 | 表达式 => 替代表示 |
| :--- | :--- |
| 否 | (A && B) || ((A && B) => C => A && (B || C))<br>(A || B) && ((A || B) => C => A || (B && C))<br>Distributive laws |
| 是 | !(A && B) => (!A) || (!B)<br>!(A || B) => (!A) && (!B)<br>DeMorgan's theorem |
| 是 | A && ((A || B) => A && B<br>A || ((A && B) => A || B<br>Other identities |
| 否 | (A && B) || ((!A && C) || ((B && C) => (A && B) || ((!A) && C)) |
| 是 | (A && B) || ((A && C) => (A && B) || ((A && C) |
| 是 | (A && B) || ((A && C) => (A && B) || ((A && C)<br>The consensus identities |

An expression containing a number of logical operators, each having operands whose evaluation involves relational or equality operators, can also be written in a number of different ways, for instance:

```
1 if ((X < 4) && !( Y || (Z == 1)))
2 / * ... */
3 /
4 if ((Y != 0) && (Z != 0) && (X < 4))
5 / * ... */
6 /
7 if (((X == 4) || Y || (Z == 1)))
8 /
9 / * ... */
10 /
11 if (!(X || Y))
12 / * ... */
```

An example of complexity in an English sentence might be “Suppose five days after the day before yesterday was Friday. What day of the week is tomorrow?” Whether the use of a less complex (i.e., having less cognitive load) expression has greater cost/benefit than explicitly calling out the details of the calculation needs to be determined on a case-by-case basis.

A study by Feldman[423] found that the subjective difficulty of a concept (e.g., classifying colored polygons of various sizes) was directly proportional to its boolean complexity (i.e., the length of the shortest logically equivalent propositional formula).

Table 1248.2: Common token pairs involving &&, or || (as a percentage of all occurrences of each token). Based on the visible form of the .c files. Note: entries do not always sum to 100% because several token sequences that have very low percentages are not listed.

| 标记序列 | 第一个标记的出现百分比 | 第二个标记的出现百分比 | 标记序列 | 第一个标记的出现百分比 | 第二个标记的出现百分比 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| identifier && | 0.4 | 48.5 | && defined | 0.9 | 6.2 |
| ) || | 0.9 | 42.7 | || ! | 11.3 | 6.0 |
| identifier || | 0.2 | 39.3 | character-constant || | 4.2 | 4.2 |
| ) && | 1.1 | 34.9 | character-constant && | 5.3 | 3.3 |
| || defined | 4.8 | 21.0 | && ( | 29.7 | 0.9 |
| integer-constant || | 0.3 | 12.4 | || ) | 29.7 | 0.6 |
| integer-constant && | 0.4 | 11.5 | && identifier | 53.9 | 0.5 |
| && ! | 13.5 | 11.3 | || identifier | 51.8 | 0.3 |

## 约束

### && 操作数类型

Each of the operands shall have scalar type.

## 注释

The behavior is defined in terms of an implicit comparison against zero, an operation which is only defined for operands having a scalar type in C.

## C++

> 5.14p1 The operands are both implicitly converted to type bool (clause 4).

Boolean conversions (4.12) covers conversions for all of the scalar types and is equivalent to the C behavior.

## 其他语言

Languages that support boolean types usually require that the operands to their logical-AND operator have boolean type.

## 编码准则

The discussion on the bitwise-AND operator is also applicable here, and the discussion on the comprehension of the controlling expression in an if statement is applicable to both operands.

Table 1249.1: Occurrence of logical operators having particular operand types (as a percentage of all occurrences of each operator; an _p_ prefix indicates a literal operand). Based on the translated form of this book's benchmark programs.

| 左操作数 | 运算符 | 右操作数 | % | 左操作数 | 运算符 | 右操作数 | % |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| int | || | int | 87.7 | _long | || | _long | 2.2 |
| int | && | int | 73.9 | int | && | ptr-to | 2.2 |
| other-types | && | other-types | 12.8 | int | && | char | 1.8 |
| other-types | || | other-types | 8.4 | int | || | _long | 1.7 |
| ptr-to | && | int | 4.5 | int | && | _int | 1.3 |
| char | && | int | 2.3 | ptr-to | && | ptr-to | 1.1 |

## 语义

## 1250 如果 && 运算符的两个操作数都与 0 不相等，则应产生 1；

## 注释

The only relationship between the two operands is their appearance together in a logical-AND operation. There is no benefit, from the implementation's point of view, in performing the usual arithmetic conversions or the integer promotions on each operand.

It is sometimes necessary to test a preliminary condition before the main condition can be tested. For instance, it may be necessary to check that a pointer value is not null before dereferencing it. The test could be performed using nested if statements, as in:

```
if (px != NULL)
    if (px->ml == 1)
```

More complex languages are likely to involve the creation of a warren of nested if statements. The original designers of the C language decided that it was worthwhile creating operators to provide a shorthand notation (i.e., the logical-AND and logical-OR operators). In the preceding case use of one of these operators allows both tests to be performed within a single conditional expression (e.g., if ((px != NULL) && (px->ml == 1))). The other advantage of this operator, over nested if statements, is in the creation of expressions via the expansion of nested macro invocations. Generating nested if statements requires the use of braces to ensure that any following else arms are associated with the intended if arm. Generating these braces introduces additional complexities (at least another macro invocation in the source) that don't occur when the && operator is used.

## C++

> The result is true if both operands are true and false otherwise.

The difference in operand types is not applicable because C++ defines equality to return true or false. The difference in return value will not cause different behavior because false and true will be converted to 0 and 1 when required.

## 其他语言

The mathematical use of this operator returns true if both operands are true. Languages that support a boolean data type usually follow this convention.

## 常见实现

As discussed elsewhere, loading a value into a register often sets conditional flags as does a relational operation comparing two values. This means that in many cases machine code to compare against zero need not be generated, as, in the following condition:

```
if ((a == b) && (c < d))
```

which is likely to generate an instruction sequence of the form:

```
compare a with b
if not equal jump to else_or_endif
compare c with d
if greater than or equal to jump to else_or_endif
code for if arm
rest of program
else_or_endif:
```

