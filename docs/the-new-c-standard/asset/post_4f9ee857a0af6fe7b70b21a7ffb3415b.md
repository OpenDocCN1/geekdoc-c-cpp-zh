
Translator vendors targeting modern processors face an additional problem. Successful processors often contain a range of different implementations, creating a processor family, (e.g., the Intel Pentium series). These different processor implementations usually have different performance characteristics, and in the case of the switch statement different levels of sophistication in branch prediction. How does a translator make the decision on whether to use a jump table or if statements when the optimal code varies between different implementations of a particular processor?

A study by Uh and Whalley[14239] compared (see Table 1753.1) the performance of a series of if statements and the equivalent jump table implementation. For three of the processors it was worth using a jump table when there were more than two if statements were likely to be executed. In the case of the ULTRASPARC-1 the figure was more than eight if statements executed (this was put down to the lack hardware support for branch prediction of indirect jumps).

Table 1753.1: Performance comparison (in seconds) of some implementation techniques for a series of if statements (contained in a loop that iterated 10,000,000 times) using (1) linear search (LS), or (2) indirect jump (IJ), for a variety of processors in the SPARC family; br is the average number of branches per loop. [459]

| Processor Implementation | 2.5br LS | 4.5br LS | 8.5br LS | 2.5br IJ | 4.5br IJ | 8.5br IJ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| SPARCSTATION-IPC | 3.82 | 5.53 | 8.89 | 2.61 | 2.71 | 2.76 |
| SPARCSTATION-5 | 1.03 | 1.65 | 2.74 | 0.63 | 0.76 | 0.76 |
| SPARCSTATION-20 | 0.93 | 1.60 | 2.65 | 0.67 | 0.93 | 0.94 |
| ULTRASPARC-1 | 0.50 | 1.16 | 1.56 | 1.50 | 1.51 | 1.51 |

A case or default label is accessible only within the closest enclosing switch statement.

## Commentary

This requirement needs to be explicitly stated because there is no syntactic association between case labels and their controlling switch statement.

## Coding Guidelines

The issue most likely to be associated with a nested switch statement is source layout (because the amount of indentation used is often greater than in nested if statements). However, nested switch statements are relatively uncommon. For this reason the issue of the comprehension effort needed for this form of nested construct is not discussed.

The integer promotions are performed on the controlling expression.

## Commentary

The rationale for performing the integer promotions is the same as that for the operands within expressions.

## Common Implementations

When the controlling expression is denoted by an object having a character type the possible range of values is known to fit in a byte. Even relatively simple optimizers often check for, and make use of, this special case.

The constant expression in each case label is converted to the promoted type of the controlling expression.

## Commentary

Prior to this conversion the type of the constant expression associated with each case label is derived from the form of the literals and result type of the operators it contains. The relationship between the value of a case label and a controlling expression is not the same as that between the operands of an equality operator. The conversion may cause the rank of the case label value to be reduced. If the types of both expressions are unsigned it is possible for the case label value to change (e.g., a modulo reduction). Like all integer conversions undefined behavior may occur for some values and types.

## Other Languages

Many languages have a single integer type, so there is no conversion to perform for **case** label values. Strongly typed languages usually require that the type of the **case** label value be compatible with the type of the controlling expression, there is not usually any implicit conversions. Enumerated constants are often defined to be separate types, that are not compatible with any integer type.

## Coding Guidelines

This C sentence deals with the relationship between individual **case** label values and the controlling expression. The following points deal with the relationship between different **case** label values within a given **switch** statement:

- Mixing **case** labels whose values are represented using both character constants and integer constants is making use of representation information (in this context the macro EOF might be interpreted in its symbolic form of representing an end-of-file character, rather than an integer constant). There does not appear to be a worthwhile benefit in having a deviation that permits the use of the integer constant 0 rather than the character constant '\0', on the grounds of improved reader recognition performance. The character constant '\0' is the most commonly occurring character recognition (10% of all character constants in the visible form of the .c files, even if it only represents 1% of all constant tokens denoting the value 0).
- Mixing **case** labels whose values are represented using both enumeration constants and some other form of constant representation (e.g., an integer constant) is making use of the underlying representation of the enumerated constants. The same is also true if enumerated constants from different enumerations types are mixed.
- Mixing integer constants represented using decimal, hexadecimal, or octal lexical forms. The issue of visually mixing integer constants having different lexical forms is discussed elsewhere.

Floating-point literals are very rarely seen in **case** labels. The guideline recommendation dealing with exact comparison of floating-point values is applicable to this usage.

## Example

```
#include <limits.h>

enum {red, green, blue};

extern int glob;

void f(unsigned char ch)
{
    switch (ch)
    {
        case 'a':  glob++;
                   break;

        case green: glob+=2;
                    break;

        case (int)7.0: glob--;
                       break;

        case 99: glob = 9;
                 break;

        case ULONG_MAX: glob %= 3;
                        break;
    }
}
```

1875 form of representation

1241 equality operators have no floating-point operands

If a converted value matches that of the promoted controlling expression, control jumps to the statement following the matched case label.

## Commentary

A case label can appear on any statement in the switch body.

```
switch (x)
    default : if (prim(x))
    case 2: case 3: case 5: case 7:
    process_prime(x);
    else
    case 4: case 6: case 8: case 10:
    process_composite(x);
```

Duff's Device. There can be more practical uses for this functionality.

## Coding Guidelines

Experience suggests that developers treat the case label value as being the result of evaluating the expression appearing in the source (i.e., that no conversion, driven by the type of the controlling expression, takes place). A conversion that causes a change of value is very suspicious. However, no instances of such an event occur in the Usage.c files or have been experienced by your author. Given this apparent rarity no guideline recommendation is made here.

Otherwise, if there is a default label, control jumps to the labeled statement.

## Commentary

A switch statement may be thought of as a series of if statements with the default label representing the final else arm (although other case labels may label the same statement as a default label).

## Common Implementations

Having a default label may not alter the execution time performance of the generated machine code. All of the tests necessary to determine that the default label should be jumped to are the same as those necessary to determine that no part of the switch should be executed (if there is no default label).

If no converted case constant expression matches and there is no default label, no part of the switch body is executed.

## Commentary

This behavior is the same as that of a series of nested if statements. If all of their controlling expressions are false and there is no final else arm, none of the statement bodies is executed.

## Other Languages

Some languages require that there exist a case label value, or default, that matches the value of the controlling expression. If there is no such matching value the behavior may be undefined (e.g., Pascal specifies it is a dynamic-violation) or even defined to raise an exception (e.g., Ada).

## Coding Guidelines

default label. The coding guideline issue of always having a default label is discussed elsewhere.

## Implementation limits

As discussed in 5.2.4.1, the implementation may limit the number of case values in a switch statement.

## Commentary

This observation ought really to be a Further reference subclause.
