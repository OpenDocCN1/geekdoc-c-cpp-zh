
![](img/6ea6e31db55f4232776e312caa41a33e_1099_0.png)

Figure 1234.1: Number of *integer-constants* having a given value appearing as the right operand of the binary & operator. Based on the visible form of the .c files.

The operator applies only to integral or enumeration operands.

## Coding Guidelines

The binary & operator operates on the bit representation of its operands. As such, the guideline recommendation on making use of representation information is applicable. However, deviations are suggested for operands having a boolean or bit-set role.

Table 1235.1: Occurrence of bitwise operators having particular operand types (as a percentage of all occurrences of each operator, an _ prefix indicates a literal operand). Based on the translated form of this book's benchmark programs.

| Left Operand | Operator | Right Operand | % | Left Operand | Operator | Right Operand | % |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| int | & | _int | 27.1 | unsigned int | & | unsigned int | 4.0 |
| int | & | int | 24.3 | unsigned long | & | _int | 3.8 |
| _int | & | _int | 23.0 | unsigned int | & | unsigned long | 3.4 |
| unsigned int | & | unsigned int | 17.0 | unsigned int | & | int | 3.3 |
| other-types & other-types | & | other-types | 13.9 | unsigned int | ^ | int | 3.1 |
| int | & | int | 13.6 | unsigned long | & | int | 2.6 |
| _int | ^ | _int | 13.5 | long | & | long | 2.6 |
| unsigned long & unsigned long | & | unsigned long | 12.2 | unsigned char & int | & | int | 2.5 |
| unsigned int & int | & | int | 11.5 | unsigned long & int | & | int | 2.4 |
| unsigned char & int | & | int | 10.3 | unsigned long & unsigned long | & | unsigned long | 2.0 |
| int & int | & | int | 10.3 | unsigned int & int | & | int | 1.8 |
| other-types ^ other-types | ^ | other-types | 9.9 | unsigned short ^ unsigned short | ^ | unsigned short | 1.7 |
| int ^ int | ^ | int | 9.8 | unsigned int ^ unsigned char | ^ | unsigned char | 1.7 |
| unsigned int & int | & | int | 9.6 | unsigned short & unsigned short | & | unsigned short | 1.5 |
| other-types & other-types | & | other-types | 8.9 | unsigned short & int | & | int | 1.5 |
| unsigned short & int | & | int | 7.6 | int & int | & | int | 1.4 |
| int & int | & | int | 6.3 | int & unsigned char | & | unsigned char | 1.4 |
| unsigned int & int | & | int | 5.7 | unsigned short & int | & | int | 1.3 |
| long & long | & | long | 5.5 | unsigned int & unsigned short | & | unsigned short | 1.3 |
| unsigned int & unsigned int | & | unsigned int | 4.6 | long & int | & | int | 1.2 |
| unsigned char & unsigned char | & | unsigned char | 4.6 | int & _int | & | _int | 1.2 |
| unsigned char ^ _int | ^ | _int | 4.2 | int ^ unsigned short | ^ | unsigned short | 1.1 |

## Semantics

The usual arithmetic conversions are performed on the operands.

## Commentary

The rationale for performing these conversions is a general one that is not limited to the operands of the arithmetic operators.

## C++

The following conversion is presumably performed on the operands.

> The usual arithmetic conversions are performed:

## Common Implementations

If one of the operands is positive and has a type with lower rank than the other operand, it may be possible to make use of processor instructions that operate on narrower width values. (Converting the operand to the greater rank will cause it to be zero extended, which will cancel out any ones in the other operand.) Unless both operands are known to be positive, there tend to be few opportunities for optimizing occurrences of the & and | operators (because of the possibility that the result may be affected by an increase in value representation bits).

## Coding Guidelines

Unless both operands have the same type, which also has a rank at least equal to that of int, these conversions will increase the number of value representation bits in one or both operands. Given that the binary & operator is defined to work at bit level, developers have to invest additional effort in considering the effects of the usual arithmetic operators on the result of this operator.

A probabilistic argument could be used to argue that of all the bitwise operators the & operator has the lowest probability of causing a fault through an unexpected increase in the number of value representation bits. For instance, the probability of both operands having a negative value (needed for any additional bits to be set in the result) is lower than the probability of one operand having a negative value (needed for a bit to be set in the result of the ^ and | operators).

Unless the operands have a bit-set role, the guideline recommendation dealing with use of representation information is applicable here.

1237 The result of the binary & operator is the bitwise AND of the operands (that is, each bit in the result is set if and only if each of the corresponding bits in the converted operands is set).

## Commentary

This information is usually expressed in tabular form.

| | 0 | 1 |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 1 |

## Common Implementations

The Unisys A Series [1423] uses signed magnitude representation. If the operands have an unsigned type, the bit used to represent the sign in signed types, which is present in the object representation on this processor, does not take part in the binary & operation. If the operands have a signed type, the sign bit does take part in the bitwise-AND operation.

## Coding Guidelines

Although the result of the bitwise-AND operator is the common type derived from the usual arithmetic conversions, for the purpose of these guideline recommendations its role is the same as that of its operands.

1238 92) Two objects may be adjacent in memory because they are adjacent elements of a larger array or adjacent members of a structure with no padding between them, or because the implementation chose to place them so, even though they are unrelated.

- array 325
- contiguous
- allocated
- layout of
- objects 1326
- structure
- layout of
- members 1324
- later comparison
- unary & operator
- padding 1144
- storage 1326
- layout

## Commentary

By definition elements of an array are contiguous and the standard specifies the relative order of members and their possible padding. Some implementations treat objects defined by different declarations in the same way as the declaration of members in a structure definition. For instance, assigning the same relative offsets to objects local to a function definition as they would the equivalent member declarations in a structure type.

The issue of the layout of objects in storage is discussed elsewhere.

This footnote lists all the cases where objects may be adjacent in memory.

## C90

The C90 Standard did not discuss these object layout possibilities.

## C++

The C++ Standard does not make these observations.

## Other Languages

Most languages do not get involved in discussing this level of detail.

## Common Implementations

Most implementations aim to minimize the amount of padding between objects. In many cases objects defined in block scope are adjacent in memory to objects defined textually adjacent to them in the source code.

- pointer 360
- segmented
- architecture
- arithmetic 657
- standard

If prior invalid pointer operations (such as accesses outside array bounds) produced undefined behavior, subsequent comparisons also produce undefined behavior.

## Commentary

This describes a special case of undefined behavior. (It is called out because, in practice, it is more likely to occur for values having pointer types than values having integer types.) Once undefined behavior has occurred, any subsequent operation can also produce undefined behavior. The standard does not limit the scope of undefined behaviors to operations involving operands that cause the initial occurrence.

## Common Implementations

On many implementations the undefined behavior that occurs when additive operations, on values having an integer type, overflow is symmetrical. That is, an overflow in one direction can be undone by an overflow in the other direction (e.g., INT_MAX+2-2 produces the same result as INT_MAX+2-2). On implementations for processors using a segmented architecture this symmetrical behavior may not occur, for values having pointer types, because of internal details of how pointer arithmetic is handled on segment boundaries.

On some processors additive operations, on integer or pointer types, saturate. In this case the undefined behavior is not symmetrical.

## C90

The C90 Standard did not discuss this particular case of undefined behavior.

## 6.5.11 Bitwise exclusive OR operator

```
exclusive-OR-expression:
AND-expression
exclusive-OR-expression ^ AND-expression
```

## Commentary

The ^ operator can be replaced by a sequence of equivalent bitwise operators; for instance, x ^ y can be written (x & (~y)) | ((~x) & y). However, most processors contain a bitwise exclusive-OR instruction and thus this operator is included in C. Being able to represent a bitwise operator using an equivalent sequence of other operators is not necessarily an argument against that operator being included in C. It is
