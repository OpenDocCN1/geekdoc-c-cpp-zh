A study by Feldman[423] found that the subjective difficulty of a concept (e.g., classifying colored polygons of various sizes) was directly proportional to its boolean complexity (i.e., the length of the shortest logically equivalent propositional formula).

Table 1248.2: Common token pairs involving &&, or || (as a percentage of all occurrences of each token). Based on the visible form of the .c files. Note: entries do not always sum to 100% because several token sequences that have very low percentages are not listed.

| Token Sequence | % Occurrence of First Token | % Occurrence of Second Token | Token Sequence | % Occurrence of First Token | % Occurrence of Second Token |
| :--- | :--- | :--- | :--- | :--- | :--- |
| identifier && | 0.4 | 48.5 | && defined | 0.9 | 6.2 |
| ) || | 0.9 | 42.7 | || ! | 11.3 | 6.0 |
| identifier || | 0.2 | 39.3 | character-constant || | 4.2 | 4.2 |
| ) && | 1.1 | 34.9 | character-constant && | 5.3 | 3.3 |
| || defined | 4.8 | 21.0 | && ( | 29.7 | 0.9 |
| integer-constant || | 0.3 | 12.4 | || ) | 29.7 | 0.6 |
| integer-constant && | 0.4 | 11.5 | && identifier | 53.9 | 0.5 |
| && ! | 13.5 | 11.3 | || identifier | 51.8 | 0.3 |

# Constraints

& & operand type

Each of the operands shall have scalar type.

# Commentary

The behavior is defined in terms of an implicit comparison against zero, an operation which is only defined for operands having a scalar type in C.

# C++

> 5.14p1 The operands are both implicitly converted to type bool (clause 4).

Boolean conversions (4.12) covers conversions for all of the scalar types and is equivalent to the C behavior.

# Other Languages

Languages that support boolean types usually require that the operands to their logical-AND operator have boolean type.

# Coding Guidelines

The discussion on the bitwise-AND operator is also applicable here, and the discussion on the comprehension of the controlling expression in an if statement is applicable to both operands.

Table 1249.1: Occurrence of logical operators having particular operand types (as a percentage of all occurrences of each operator; an _p_ prefix indicates a literal operand). Based on the translated form of this book's benchmark programs.

| Left Operand | Operator | Right Operand | % | Left Operand | Operator | Right Operand | % |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| int | || | int | 87.7 | _long | || | _long | 2.2 |
| int | && | int | 73.9 | int | && | ptr-to | 2.2 |
| other-types | && | other-types | 12.8 | int | && | char | 1.8 |
| other-types | || | other-types | 8.4 | int | || | _long | 1.7 |
| ptr-to | && | int | 4.5 | int | && | _int | 1.3 |
| char | && | int | 2.3 | ptr-to | && | ptr-to | 1.1 |

# Semantics