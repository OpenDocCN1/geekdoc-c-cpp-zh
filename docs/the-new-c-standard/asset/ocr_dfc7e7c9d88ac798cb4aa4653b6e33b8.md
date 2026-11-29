![](bbox=[0.15, 0.05, 0.95, 0.28])

Figure 1143.2: Number of integer-constants having a given value appearing as the right operand of the multiplicative operators. Based on the visible form of the .c files.

Table 1143.1: Percentage breakdown of errors in answers to multiplication problems. Figures are mean values for 60 adults tested on 2x2 to 9x9 from Campbell and Graham,[196] and 42 adults tested on (0 to 9)x9 from Harley.[533] For the Campbell and Graham data, the operand error and operation error are approximate due to incomplete data.

| | Campbell and Graham | Harley |
|---|---|---|
| Operand errors | 79.1 | 86.2 |
| Close operand errors | 76.8 | 76.74 |
| Frequent product errors | 24.2 | 23.26 |
| Table errors | 13.5 | 13.8 |
| Operation error | 1.7 | 13.72 |
| Error frequency | 7.65 | 6.3 |

For a discussion of multiplication of operands containing more than one digit see Dallaway.[314]

# Example

See annex G.5.1 EXAMPLE 1 and EXAMPLE 2 for an implementation of complex multiple and divide functions.

Table 1143.2: Common token pairs involving multiplicative operators (as a percentage of all occurrences of each token). Based on the visible form of the .c files. Note: a consequence of the method used to perform the counts is that occurrences of the sequence identifier * are over estimated (e.g., occurrences of a typedef name followed by a * are included in the counts).

| Token Sequence | % Occurrence of First Token | % Occurrence of Second Token | Token Sequence | % Occurrence of First Token | % Occurrence of Second Token |
|---|---|---|---|---|---|
| identifier * | 3.4 | 92.1 | / sizeof | 9.0 | 3.6 |
| identifier % | 0.0 | 57.7 | * identifier | 76.5 | 2.8 |
| identifier / | 0.1 | 54.3 | * ) | 14.4 | 2.0 |
| ) / | 0.3 | 33.9 | floating-constant / | 5.8 | 1.8 |
| ) % | 0.1 | 31.8 | / integer-constant | 53.5 | 0.5 |
| * floating-constant | 0.2 | 12.5 | % integer-constant | 44.8 | 0.1 |
| * sizeof | 1.6 | 11.2 | / identifier | 27.5 | 0.1 |
| integer-constant / | 0.1 | 8.5 | floating-constant * | 6.8 | 0.1 |
| . % | 0.0 | 6.5 | / | 7.9 | 0.1 |
| / floating-constant | 2.0 | 6.4 | % identifier | 47.6 | 0.0 |
| * + | 1.4 | 4.4 | | | |

# Constraints

Each of the operands shall have arithmetic type.