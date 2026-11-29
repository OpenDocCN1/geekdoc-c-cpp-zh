
## Commentary

There are algorithms (e.g., in graphics applications) that require the bits in an integer value to be complemented, and processors invariably contain an instruction for performing this operation. Complementing the bits in a floating-point value is a very rarely required operation and processors do not contain such an instruction. This constraint reflects this common usage.

## Other Languages

While many languages do not contain an equivalent of the ~ operator, their implementations sometimes include it as an extension.

## Coding Guidelines

Some coding guideline documents only recommend against the use of operands having a signed type. The argument is that the representation of unsigned types is defined by the standard, while signed types might have one of several representations. In practice, signed types almost universally have the same representation—two's complement. However, the possibility of variability of integer representation across processors is not the only important issue here. The ~ operator treats its operand as a sequence of bits, not a numeric value. As such it may be making use of representation information and the guideline recommendation dealing with this issue would be applicable.

## 1103 of the ! operator, scalar type.

## Commentary

The logical negation operator is defined in terms of the equality operator, whose behavior in turn is only defined for scalar types.

## C++

The C++ Standard does not specify any requirements on the type of the operand of the ! operator.

> The operand of the logical negation operator ! is implicitly converted to bool (clause 4);

But the behavior is only defined if operands of scalar type are converted to bool:

> An rvalue of arithmetic, enumeration, pointer, or pointer to member type can be converted to an rvalue of type bool

## Other Languages

Some languages require the operand to have a boolean type.

## Coding Guidelines

The following are two possible ways of thinking about this operator are:

- 1. As a shorthand form of the ! operator in a conditional expression. That is, in the same way the two forms if (x) and if (x == 0) are equivalent, the two forms if (!x) and if (x != 0) are equivalent.

- 2. As a logical negation operator that reverses the state of a boolean value (it can take as its operand a value in either of the possible boolean representation models and map it to the model that uses the 0/1 for its boolean representation).

A double negative is very often interpreted as a positive statement in English (e.g., “It is not unknown for double negatives to occur in C source”). The same semantics that apply in C. However, in some languages (e.g., Spanish) a double negative is interpreted as making the statement more negative (this usage does occur in casual English speech, e.g., “you haven’t seen nothing yet”), but it is rare and frowned on socially[120].

The token ! is commonly called the not operator. This term is a common English word whose use in a sentence is similar to its use in a C expression. Through English language usage the word not, or an equivalent form, can appear as part of an identifier spelling (e.g., not_finished, no_signal, or unfinished). The use of such identifiers in an expression can create a double negative (e.g., !not_finished or not_finished != 1).

A simple expression containing a double negation is likely to require significantly more cognitive resources to comprehend than a one that does not. Changing the semantic associations of an identifier from (those implied by) not_finished to finished would require that occurrences of not_finished be changed to !finished (plus associated changes to any appearances of the identifier as the operand of the ! or the equality operators).

Calculating the difference in cognitive cost/benefit between using an identifier spelling that represents a negated form and one that does not requires information on a number of factors. For instance, whether any double negative forms actually appear in the source, the extent to which the _not_ spelling form provides a good fit to the application domain, and any cognitive cost differences between the alternative forms not_finished and !finished. Given the uncertainty in the cost/benefit analysis no guideline recommendation is given here.

Table 1103.1: Occurrence of the unary ! operator in various contexts (as a percentage of all occurrences of this operator and the percentage of all occurrences of the given context that contains this operator). Based on the visible form of the .c files.

| Context | % of ! | % of Contexts |
|---|---|---|
| if control-expression | 91.0 | 17.4 |
| while control-expression | 2.3 | 8.2 |
| for control-expression | 0.3 | 0.7 |
| switch control-expression | 0.0 | 0.0 |
| other contexts | 6.4 | — |

## Semantics

The result of the unary + operator is the value of its (promoted) operand.

## Commentary

Also, the result of the unary + is not an lvalue.

## Other Languages

Many languages do not include a unary + operator.

## Common Implementations

Early versions of K&R C treated p=+2 as being equivalent to p=+2,[734]

## Coding Guidelines

One use of the unary + operator is to remove the lvalue-ness of an object appearing as an argument in a macro invocation. This usage guarantees that the object passed as an argument cannot be modified or have its address taken.

Use of the unary + operator is very rare in developer-written source. If it appears immediately after the = operator in existing code, the possible early K&R interpretation might be applicable. The usage is now sufficiently rare that a discussion on whether to do nothing, replace every occurrence by the sequence +=, introduce a separating white-space character, parenthesize the value being assigned, or do something else is considered worthwhile.

## Example

```
1 /@
2 * Sum up to three values. Depending on the arguments
3 * passed + is either a unary or binary operator.
4 */
5 #define ADD3(a, b, c) (a + b + c + 0)
    ADD3(1, 2, 3) => (1 + 2 + 3 + 0)
    ADD3(1, 2, ) => (1 2 + + 0)
    ADD3(1, , 3) => (1 + + 3 + 0)
    ADD3(1, , ) => (1 + + + 0)
    ADD3( , , ) => ( + + + 0)
```

1105 The integer promotions are performed on the operand, and the result has the promoted type.

## Commentary

The two contexts in which the integer promotions would not be performed, unless the unary + operator is applied, are the right operand of a simple assignment and the operand of the sizeof operator.

1106 The result of the unary - operator is the negative of its (promoted) operand.

## Commentary

The expression -x is not always equivalent to 0-x; for instance, if x has the value 0.0, the results will be -0.0 and 0.0, respectively.

## Common Implementations

Most processors include a single instruction that performs the negation operation. On many RISC processors this instruction is implemented by the assembler using an alias of the subtract instruction (for integer operands only). On such processors there is usually a register hardwired to contain the value zero (the IBM/Motorola POWERPC[186] does not); subtracting the operand from this register has the required effect. For IEC 60559 floating-point representations, the negation operator simply changes the value of the sign bit.

## Coding Guidelines

If the operand has an unsigned type, the result will always be a positive or zero value. This issue is discussed elsewhere.

## Example

The expression -1 is the unary - operator applied to the integer constant 1.

1107 The integer promotions are performed on the operand, and the result has the promoted type.

## Commentary

Because unary operators have a single operand, it is not necessary to perform the usual arithmetic conversions (the integer promotions are performed on the operands of the unary operators for the same reason).

## Coding Guidelines

The integer promotions may convert an unsigned type to a signed type. However, this can only happen if the signed type can represent all of the values of the unsigned type. This is reflected in the guideline recommendation for unsigned types.

1108 The result of the ~ operator is the bitwise complement of its (promoted) operand (that is, each bit in the result is set if and only if the corresponding bit in the converted operand is not set).

## Commentary

The term bitwise not is sometimes used to denote this operator (it is sometimes also referred to by the character used to represent it, tilde). Because its use is much less frequent than logical negation, this term is rarely shortened.
