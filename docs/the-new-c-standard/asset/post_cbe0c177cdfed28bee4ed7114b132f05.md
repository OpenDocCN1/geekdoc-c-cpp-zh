
## undefined behavior

behavior, upon use of a nonportable or erroneous program construct or of erroneous data, for which this International Standard imposes no requirements

### Commentary

The term nonportable is discussed elsewhere.

Although a sequence of source code may be an erroneous program construct, a translator is only required to issue a diagnostic message for a syntax violation or a constraint violation. The erroneous data can occur during translation, or during execution. For instance, division by zero within a constant expression or a division operator whose right operand had been assigned a zero value during the execution of a previous statement.

The C Standard does not contain any requirements for issuing diagnostics at execution time.

### C90

> > Behavior, upon use of a nonportable or erroneous program construct or of erroneous data, or of indeterminately valued objects, for which this International Standard imposes no requirements.

Use of an indeterminate value need not result in undefined behavior. If the value is read from an object that has unsigned char type, the behavior is unspecified. This is because objects of type unsigned char are required to represent values using a notation that does not support a trap representation.

### Common Implementations

While the C standard may specify that use of a construct causes undefined behavior, developers may have expectations of behavior or be unaware of what the C Standard has to say. Implementation vendors face customer pressure to successfully translate existing code. For this reason diagnostic messages are not usually generated at translation time when a construct causing undefined behavior is encountered.

The following are some of the results commonly seen when executing constructs exhibiting undefined behavior:

- A signal is raised. For instance, SIGFPE on divide by zero, or SIGSEGV when dereferencing a pointer that does not refer to an object.
- The defined behavior of the processor occurs. For instance, two's complement modulo rules for signed integer overflow.
- The machine code generated as a result of a translation time decision is executed. For instance, `i = i++ ;` may have been translated to the machine code `LOAD i ; STORE i ; INC i ;` (instead of `INC i ; LOAD i ; STORE i ;`, or some other combination of instructions).

### Coding Guidelines

Developers are often surprised to learn that some construct, which they believed to have well-defined behavior, actually has undefined behavior. They often have clear ideas in their own heads of what the implementation behavior is in these cases and consider that to be the behavior mandated by the standard. This is an issue of developers' education and is outside the scope of these coding guidelines (although vendors of static analysis tools may consider it worthwhile issuing a diagnostic for uses of such constructs).

### Usage

Annex J.2 lists 190 undefined behaviors.

NOTE Possible undefined behavior ranges from ignoring the situation completely with unpredictable results, to behaving during translation or program execution in a documented manner characteristic of the environment (with or without the issuance of a diagnostic message), to terminating a translation or execution (with the issuance of a diagnostic message).

### Commentary

This is only a list of possible behaviors; it is not intended to be a complete list. Behaving in a documented manner, plus issuing a diagnostic, is often considered to be the ideal case.

### Common Implementations

The two most common ways of handling a construct, whose behavior is undefined, are to issue a diagnostic and to ignore it completely (the translator continuing to translate, or the execution environment delivering whatever result happens to occur). Some translators provide options that allow the developer to select the extent to which a translator will attempt to diagnose these constructs (e.g., the `-Wall` option of gcc). Very few implementations document any of their handling of undefined behaviors.

Some undefined behaviors often give consistent results, e.g., signed integer overflow, while in other cases the behavior is understood but the results are completely unpredictable. For instance, when accessing an object after its lifetime has ended, the common behavior is to access the storage previously assigned to that object, but the value held in that location is unpredictable.

Most diagnostics issued during program execution (most implementations issue a few during translation) are as a result of the program violating some host requirement in some way (for instance, a misaligned access to storage) and the host issuing a diagnostic prior to terminating program execution.

### Coding Guidelines

There are some undefined behaviors that give consistent results on many processors, for instance, the result of a signed integer overflow. Making use of such behavior is equivalent to making use of representation information, which is covered by a guideline recommendation.

48 EXAMPLE An example of undefined behavior is the behavior on integer overflow.

## 3.4.4

49 unspecified behavior

use of an unspecified value, or other behavior where this International Standard provides two or more possibilities and imposes no further requirements on which is chosen in any instance

### Commentary

The difference between unspecified (implementation-defined) and undefined is that the former applies to a correct program construct and correct data while the latter applies to an erroneous program construct or erroneous data. Are there any restrictions on possible translator behaviors? The following expresses the Committee's intent:

> This latitude does not extend as far as failing to translate the program.

The wording was changed by the response to DR #247.

### C90

> Behavior, for a correct program construct and correct data, for which this International Standard imposes no requirements.

The C99 wording more clearly describes the intended meaning of the term *unspecified behavior*, given the contexts in which it is used.

### C++

behavior, for a well-formed program construct and correct data, that depends on the implementation. The implementation is not required to document which behavior occurs. [Note: usually, the range of possible behaviors is delineated by this International Standard.]

This specification suggests that there exist possible unspecified behaviors that are not delineated by the standard, while the wording in the C Standard suggests that all possible unspecified behaviors are mentioned.

### Common Implementations

Because there is no requirement to document the behavior in these cases, and the frequent difficulty of being able to say anything specific, most vendors say nothing.

### Coding Guidelines

For implementation-defined behaviors, it is possible to read the documented behavior. For unspecified behaviors vendors do not usually document possible behaviors.

All nontrivial programs contain unspecified behavior; for instance, in the expression b+c, it is unspecified whether the object b is accessed before or after the object c. But, unless both objects are defined using the volatile qualifier, the order has no affect on a program's output.

A blanket guideline recommendation prohibiting the use of any construct whose behavior is unspecified would be counterproductive. If the behavior of a construct is unspecified, but the behavior of the program containing it is identical for all of the different possibilities, the usage should be regarded as acceptable. How possible, different unspecified behaviors might be enumerated and the effects these behaviors have on the output of a program is left to developers to deduce. This issue is also covered by a guideline recommendation discussed elsewhere.

### Example

In an optimizing compiler the order of evaluation of expressions is likely to depend on context: What registers are free to store intermediate values; What registers contain previously calculated values that can be reused in the current expression? Documenting the behavior would entail describing all of the flow analysis, expression tree structure, and code optimization algorithms. In theory the order of evaluation, for each expression, could be deduced from this information. However, it would be impractical to carry out.

```
1 #include <stdio.h>
2 static int glob_1, glob_2;
3 int main(void)
4 {
5 if ((glob_1++, (glob_1+glob_2)) == (glob_2++, (glob_1+glob_2)))
6 printf("We may print this\n");
7 else
8 printf("or we may print this\n");
9 }
```

### Usage

Annex J.1 lists 50 unspecified behaviors.

EXAMPLE An example of unspecified behavior is the order in which the arguments to a function are evaluated.

## 3.5 bit

unit of data storage in the execution environment large enough to hold an object that may have one of two values
