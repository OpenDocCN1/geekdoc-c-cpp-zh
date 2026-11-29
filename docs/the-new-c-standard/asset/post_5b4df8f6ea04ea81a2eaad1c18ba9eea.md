
1079 Forward references: type names (6.7.6), initialization (6.7.8).

## 6.5.3 Unary operators

```
unary-expression:
    postfix-expression
    ++ unary-expression
    -- unary-expression
    unary-operator cast-expression
    sizeof unary-expression
    sizeof ( type-name )
unary-operator: one of
    & * + - ~ !
```

### Commentary

Note that the operand of unary-operator is a cast-expression, not a unary-expression. A unary operator usually refers to an operator that takes a single argument. Technically all of the operators listed here, plus the postfix increment and decrement operators, could be considered as being unary operators.

Unary plus was adopted by the C89 Committee from several implementations, for symmetry with unary minus,

### Other Languages

Some languages (i.e., Ada and Pascal) specify the unary operators to have lower precedence than the multiplicative operators; for instance, -x/y is equivalent to -(x/y) in Ada, but (-x)/y in C. Most languages call all operators that take a single-operand unary operators.

Languages that support the unary + operator include Ada, Fortran, and Pascal. Some languages use the keyword NOT rather than !. In the case of Cobol this keyword can also appear to the left of an operator, indicating negation of the operator (i.e. NOT < meaning not less than).

### Coding Guidelines

Coding guidelines need to be careful in their use of the term unary operator. Its meaning, as developers understand it, may be different from its actual definition in C. The operators in a unary-expression occur to the left of the operand. The only situation where a developer's incorrect assumption about precedence relationships might lead to a difference between predicted and actual behavior is when a postfix operator occurs immediately to the right of the unary-expression.

Except when sizeof ( type-name ) is immediately followed visually by a token having the lexical form of an additive operator, if a unary-expression is not immediately followed by a postfix operator it need not be parenthesized.

Although the expression sizeof (int)-1 may not occur in the visible source code, it could easily occur as the result of macro replacement of the operand of the sizeof operator. This is one of the reasons behind the guideline recommendation specifying the parenthesizing of macro bodies (without parentheses the expression is equivalent to (sizeof(int))-1).

### Example

```
struct s {
    int x;
};
4 struct s *a;
5 int x;
6 void f(void)
7 {
8 <
9 x<-->x;
10 x<--->x;
11 x<--- -->x;
12 x<--- -->x;
13 sizeof(long); /* Could be mistaken for sizeof of a cast-expression. */
14 (sizeof(long))-3;
15 sizeof((long)-3);
16 }
```

### Usage

See the Usage section of postfix-expression for ++ and -- digraph percentages.

Table 1080.1: Common token pairs involving sizeof, unary-operator, prefix ++, or prefix -- (as a percentage of all occurrences of each token). Based on the visible form of the .c files.

| Token Sequence | % Occurrence of First Token | % Occurrence of Second Token | Token Sequence | % Occurrence of First Token | % Occurrence of Second Token |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ! defined | 2.0 | 16.7 | ! ( | 14.5 | 0.5 |
| -->v | 0.3 | 7.8 | -->v identifier | 30.2 | 0.4 |
| v floating-constant | 0.3 | 6.7 | -->v C | 9.0 | 0.4 |
| v v+v | 0.5 | 6.3 | -->integer-constant | 20.1 | 0.2 |
| ! -->v | 0.2 | 4.8 | ++v identifier | 97.3 | 0.1 |
| -->v integer-constant | 69.0 | 4.1 | -->identifier | 56.3 | 0.1 |
| -->v identifier | 98.1 | 1.9 | < | 72.4 | 0.1 |
| sizeof( | 97.5 | 1.8 | -->v integer-constant | 49.0 | 0.0 |
| -->v identifier | 86.8 | 1.0 | -->v identifier | 97.1 | 0.0 |
| ! identifier | 81.9 | 0.8 | | | |

![](img/6ea6e31db55f4232776e312caa41a33e_1011_0.png)

Figure 1080.1: Number of integer-constants having a given value appearing as the operand of the unary minus and unary ~ operators. Based on the visible form of the .c files.

Table 1080.2: Occurrence of the unary-operators, prefix ++, and prefix -- having particular operand types (as a percentage of all occurrences of the particular operator, an _prefix indicates a literal operand). Based on the translated form of this book's benchmark programs.

| Operator | Type | % | Operator | Type | % | Operator | Type | % |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ~v | _int | 96.0 | ~ | unsigned long | 6.8 | ! | _long | 2.7 |
| *v | ptr-to | 95.3 | &v | int | 6.2 | ~ | unsigned char | 2.5 |
| +v | _int | 72.2 | -v | unsigned int | 6.0 | &v | unsigned char | 2.4 |
| --v | int | 54.7 | *v | unsigned long | 5.6 | ! | unsigned long | 2.1 |
| ! | int | 50.0 | ++v | long | 5.6 | ! | unsigned int | 2.0 |
| -- | int | 49.3 | v | float | 5.6 | ++v | unsigned char | 1.9 |
| &v | other-types | 45.1 | ! | other-types | 5.6 | --v | unsigned long | 1.7 |
| ++v | int | 43.8 | ++v | unsigned long | 5.2 | -- | unsigned int | 1.7 |
| ++v | ptr-to | 33.3 | &v | struct * | 4.9 | ! | unsigned char | 1.6 |
| --v | int | 25.5 | --v | unsigned long | 4.7 | -- | other-types | 1.6 |
| --v | unsigned int | 25.1 | ! | unsigned int | 4.7 | --v | -- | 1.4 |
| ! | ptr-to | 20.1 | v | fnptr-to | 4.1 | --v | other-types | 1.3 |
| --v | ptr-to | 14.6 | &v | unsigned long | 4.0 | ++v | long | 1.2 |
| &v | struct | 13.9 | --v | other-types | 4.0 | --v | int | 1.2 |
| &v | char | 13.1 | &v | long | 3.4 | ! | _int | 1.2 |
| ++v | unsigned int | 12.6 | &v | unsigned int | 3.0 | ++v | unsigned short | 1.1 |
| ++v | int | 11.1 | &v | unsigned short | 2.9 | &v | char * | 1.1 |
| ! | char | 9.2 | ! | enum | 2.9 | &v | | |

### 6.5.3.1 Prefix increment and decrement operators

### Constraints

1081 The operand of the prefix increment or decrement operator shall have qualified or unqualified real or pointer type and shall be a modifiable lvalue.

### Commentary

This constraint mirrors that for the postfix forms of these operators.

### C++

The use of an operand of type bool with the prefix ++ operator is deprecated (5.3.2p1); there is no corresponding entry in annex D, but the proposed response to C++ DR #145 inserted one. In the case of the decrement operator:

> The operand shall not be of type bool.

A C source file containing an instance of the prefix -- operator applied to an operand having type _Bool is likely to result in a C++ translator issuing a diagnostic.

### Coding Guidelines

Enumerated types are usually thought about in symbolic rather than arithmetic terms. The increment and decrement operators can also be given a symbolic interpretation. They are sometimes thought about in terms of moving on to the next symbolic name in a list. This move to next operation relies on the enumeration constants being represented by successive numeric values. While this usage is making use of representation information, there is often a need to step through a series of symbolic names (and C provides no other built-in mechanism), for instance, iterating over the named constants defined by an enumerated type.

- Dev 569.1 The operand of a prefix increment or decrement operator may have an enumerated type, provided the enumeration constants defined by that type have successive numeric values.

### Semantics

The value of the operand of the prefix ++ operator is incremented.

### Commentary

The ordering of this and the following C sentence is the reverse of that specified for the postfix ++ operator.

### Common Implementations

The implementation of this operator is usually very straight-forward. A value is loaded into a register, incremented, and then stored back into the original object, leaving the result in the register. Some CISC processors contain instructions that increment the contents of storage directly. Processors that have a stack-based architecture either need to contain store instructions that leave the value on the stack, or be willing to pay the penalty of another load from storage.

### Coding Guidelines

Translators have now progressed to the point where the optimizations many of them perform are much more sophisticated than those needed to detect the more verbose sequence of operations equivalent to the prefix ++ operator. The writers of optimizers study existing source code to find out what constructs occur frequently (they don’t want to waste time and money implementing optimizations for constructs that rarely occur). However, in existing code it is rare to see an object being incremented (or decremented) without one of these operators being used. Consequently optimizers are unlikely to attempt to transform the C statement i=i+1 into ++i (which they might have to do for say Pascal, which has no increment operators requiring optimizers to analyze expression looking for operations that effectively increment object). So the assertion that ++i can be written as i=i+1 and that it will be optimized by the translator is not guaranteed, even for a highly optimizing translator. However, this is rarely an important issue anyway; the difference in quality of generated machine code rarely has any impact on program performance.

From the coding guidelines perspective, uses of these operators can be grouped into three categories:

- 1. The only operator in an expression statement. In this context the result returned by the operation is ignored. The statement simply increments/decrements its operand. Use of the prefix, rather than the postfix, form does not follow the pattern seen at the start of most visible source code statement lines—an identifier followed by an operator (see Figure 940.2). A reader’s scanning of the source looking for objects that are modified will be disrupted by the initial operator. For this reason, use of the postfix form is recommended.

- 2. One of the operators in a full expression that contains other operators. It is possible to write the code so that a prefix operator does not occur in the same expression as other operators. The evaluation can be moved back before the containing expression (see the postfix operators for a fuller discussion of this point).
    - 1 ....++i...
    - becomes the equivalent form:
    - 1 i++;
    - 2 ...++i...

The total cognitive effort needed to comprehend the equivalent form may be less than the prefix form, and the peak effort is likely to be less (because the operations may have been split into smaller chunks in serial rather than nested form).

- 3. The third point is the same as for the postfix operators.

- Cp 1082.1 The prefix operators shall not appear in an expression statement.
