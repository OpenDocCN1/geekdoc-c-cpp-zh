
### C++
The result is an lvalue if T is a reference type, otherwise the result is an rvalue.

Reference types are not available in C, so this specification is not a difference in behavior for a conforming C program.

### Common Implementations
Some implementations (e.g., gcc) allow casts to yield an lvalue.

```
int loc;
(char)loc = 0x02; /* Set one of the bytes of an object to 0x02. */
```

1141 Thus, a cast to a qualified type has the same effect as a cast to the unqualified version of the type.

### Commentary
Type qualifiers affect how translators treat objects, not values. The standard specifies some requirements on pointers to unqualified/qualified versions of types.

### C++
Casts that involve qualified types can be a lot more complex in C++ (5.2.11). There is a specific C++ cast notation for dealing with this form of type conversion, const_cast<T> (where T is some type).

> [Note: some conversions which involve only changes in cv-qualification cannot be done using const_cast. For instance, conversions between pointers to functions are not covered because such conversions lead to values whose use causes undefined behavior.]

The other forms of conversions involve types not available in C.

### Coding Guidelines
Casting to a qualified type can occur through the use of typedef names. Explicitly specifying a type qualifier in the visible source is sufficiently rare that it does not warrant a guideline (while it may not affect the behavior of a translator, the developer’s beliefs about such a cast are uncertain).

1142 87- If the value of the expression is represented with greater precision or range than required by the type named by the cast (6.3.1.8), then the cast specifies a conversion even if the type of the expression is the same as the named type.

### Commentary
This footnote clarifies that the permission to perform operations with greater precision (values having floating-point types may be represented to greater precision than is implied by the type of the expression) does not apply to the cast operator. The issues surrounding this usage are discussed elsewhere. The footnote was moved to normative text by the response to DR #318.

### C++
The C++ Standard is silent on this subject.

### Common Implementations
The representation used during the evaluation of operands having floating-point type is usually dictated by the architecture of the processor. Processors that operate on a single representation often have instructions for converting to other representations (which can be used to implement the cast operation). An alternative implementation technique, in those cases where no conversion instruction is available, is for the implementation to specify all floating-point types as having the same representation.

## 6.5.5 Multiplicative operators

```
multiplicative-expression:
cast-expression
multiplicative-expression * cast-expression
multiplicative-expression / cast-expression
multiplicative-expression % cast-expression
```

### Commentary
The use of the term multiplicative is based on the most commonly occurring of the three operators. Table 338.2 lists various results based on operating on infinities and NaNs; annex F (of the C Standard) discusses some of the expression optimizing transformations these results may prohibit.

When two values are multiplied or divided the result may have a probability distribution that differs from the one from which the values were drawn. For instance, multiplication of two independent values drawn from a uniform distribution, sharing the same range of possible values, has a logarithmic distribution (one of the reasons why some samples of numeric values follow Benford's law[569]) and division of two independent values drawn from a normal distribution has a Cauchy distribution.[1201] An algorithm for calculating the probability distributions of the products of two random variables is given by Glen, Leemis and Drew.[566]

### C++
In C++ there are two operators (pointer-to-member operators, .* and ->*) that form an additional precedence level between cast-expression and multiplicative-expression. The nonterminal name for such expressions is pm-expression, which appears in the syntax for multiplicative-expression.

### Other Languages
Many languages designed before C did not support a remainder operator. Pascal uses rem to denote this operator, while Ada uses both rem and mod (corresponding to the two interpretations of its behavior).

### Common Implementations
Multiplicative operators often occur in the bodies of loops with one of their operands being a loop counter. It is sometimes possible to transform the loop, by making use of a regular pattern of loop increments; multiplicative operations can be replaced by additive operations,[289] while replacing division, remainder, or modulo operations requires the introduction of a nested loop.[1240]

### Coding Guidelines
No deviation is listed in the parenthesizing guideline recommendation for the remainder operator because developers are very unlikely to have received any significant practice in its usage (compared to the other two operators, which will have been encountered frequently during their schooling).

Unlike multiplication, people do not usually learn division tables at school. The published studies of multiplicative operators have not been as broad and detailed as those for the additive operators. Many of those that have been performed investigated mental multiplication, with a few studies of mental division (those that have been performed involved operands that gave an exact integer result, unlike division operations in source code which may not be exact), and your author could find no studies investigating the remainder operation.

- A study by Parkman[1075] showed subjects a series of simple multiplication problems of the form p x q = n and asked them to respond as quickly as possible as to whether the value n was correct (both p and q were single-digit values). The time taken for subjects to respond was measured.

The results followed the pattern found in an earlier study involving addition; that is, it was possible to fit the results to a number of straight lines (i.e., RT = ax + b). In one case x was determined by the value min(p, q), in the other by p * q.

- A study by LeFevre, Bisanz, Daley, Buffone, Greenham, and Sadesky[838] gave subjects single-digit multiplication problems to solve and then asked them what procedure they had used to solve the

![](img/6ea6e31db55f4232776e312caa41a33e_1046_0.png)

Figure 1143.1: Mean percentage of errors in simple multiplication (e.g., 3×7) and division (e.g., 81/9) problems as a function of the operand value (see paper for a discussion of the effect of the relative position of the minimum/maximum operand values). Adapted from Campbell.[195]

problems. In 80% of trials subjects reported retrieving the answer from memory; other common solution techniques included: 6.4% deriving it (e.g., 6×7 ⇒ 6×6 + 6), 4.5% number series (e.g., 3×5 ⇒ 5, 10, 15), and 3.8% repeated addition (e.g., 2×4 ⇒ 4 + 4).

- A study by Campbell[195] measured the time taken for subjects to multiply numbers between two and nine, and to divide that number (that gave an exact result) by a number between two and nine. The results showed a number of performance parallels (i.e., plots of their response times and error rates, shown in Figure 1143.1, had a similar shape) between the two operations, although division was more difficult. These parallels suggest that similar internal processes are used to perform both operations.

- A study by LeFevre and Morris[839] supported the idea that multiplication and division are stored in separate mental representations and that sometimes the solution to difficult division problems was recast as a multiplication problem (e.g., 56/8 as 8×? = 56).

Adults (who spent five to six years as children learning their times tables) can recall answers to single digit multiplication questions in under a second, with an error rate of 7.6%.[196] The types of errors made can be put into the following categories[551] (see Table 1143.1):

- Operand errors. One of the digits in an operand being multiplied is replaced by another digit. For example, 8×8 = 40 is an operand error because it shares an operand, 8, with 5×8 = 40.
- Close operand errors. This is a subclass of operand errors, with the replaced digit being within ±2 of the actual digit (e.g., 5×4 = 24). This behavior is referred to as the operand distance effect.
- Frequent product errors. The result of the multiplication is given as one of the numbers 12, 16, 18, 24 or 36. These five numbers frequently occur as the result of multiplying operands between 2 and 9.
- Table errors. Here the result is a value that is an answer to multiplying two unrelated digits, other than those actually given (e.g., 4×5 = 12).
- Operation errors. Here the multiplication operation is replaced by an addition operation (e.g., 4×5 = 9).
- Non-table errors. Here the result is a value that is not an answer to multiplying any two single digits; for instance, 4×3 = 13, where 13 is not the product of any pair of integers.
