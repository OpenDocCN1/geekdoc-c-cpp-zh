Both operands of an equality operator may have an enumeration type or be an enumeration constant, provided it is the same enumerated type or a member of the same enumerated type.

Table 1214.1: Occurrence of equality operators having particular operand types (as a percentage of all occurrences of each operator). Based on the translated form of this book's benchmark programs.

| Left Operand | Operator | Right Operand | % | Left Operand | Operator | Right Operand | % |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| ptr-to | == | ptr-to | 28.5 | char | == | _int | 3.9 |
| int | == | _int | 21.1 | ptr-to | == | _int | 3.5 |
| int | == | _int | 15.8 | unsigned long | == | unsigned long | 2.5 |
| ptr-to | == | ptr-to | 15.3 | unsigned long | == | _int | 2.2 |
| other-types | == | other-types | 12.7 | unsigned short | == | _int | 2.0 |
| other-types | == | other-types | 12.6 | int | == | _int | 2.0 |
| unsigned char | == | other-types | 9.5 | unsigned short | == | unsigned short | 1.9 |
| enum | == | _int | 9.1 | unsigned int | == | unsigned int | 1.9 |
| int:16 | == | _int | 8.2 | ptr-to | == | _int | 1.8 |
| int | == | int | 6.5 | unsigned short | == | _int | 1.7 |
| int | == | _int | 6.5 | unsigned long | == | unsigned long | 1.7 |
| char | == | _int | 5.5 | unsigned long | == | _int | 1.6 |
| unsigned char | == | _int | 4.8 | unsigned long | == | long | 1.3 |
| enum | == | _int | 4.8 | unsigned char | == | unsigned char | 1.3 |
| unsigned int | == | _int | 4.4 | unsigned int | == | unsigned int | 1.1 |
| unsigned int | == | _int | 4.0 | unsigned int | == | unsigned int | 1.1 |

+   1215 — both operands are pointers to qualified or unqualified versions of compatible types;

# Commentary

The rationale for supporting pointers to qualified or unqualified type is the same as for pointer subtraction and relational operators. Differences in the qualification of pointed-to types is guaranteed not to affect the equality status of two pointer values.

The operands may have a pointer to function type.

# C++

The discussion on the relational operators is applicable here.

# Other Languages

Languages containing a pointer data type allow values having such types to be compared for equality and inequality.

# Common Implementations

Because the operands need not refer to the same objects, it is necessary to compare all the information represented in a pointer value (e.g., segment and offset in a segmented architecture). The constraint that both pointers point to compatible types ensures that, in those cases where different representations are used for pointers to different types, an implementation does not have to concern itself with implicitly converting one representation to another.

In implementations that use a flat address space an equality operator is usually implemented using one of the unsigned integer comparison machine instructions.