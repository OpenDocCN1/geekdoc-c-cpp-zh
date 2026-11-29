# Table 985.1: Occurrence of postfix operators having particular operand types (as a percentage of all occurrences of each operator, with [ denoting array subscripting). Based on the translated form of this book's benchmark programs.

| Operator | Type | % | Operator | Type | % |
|---|---|---|---|---|---|
| v++ | int | 54.0 | [ | unsigned char | 5.1 |
| v-- | int | 52.5 | [ | other-types | 4.7 |
| [ | * | 38.0 | [ | int | 4.1 |
| v++ | long | 25.7 | v++ | unsigned long | 3.1 |
| * | * | 15.9 | v-- | unsigned short | 2.7 |
| [ | struct | 14.5 | v-- | unsigned char | 2.6 |
| v++ | unsigned int | 13.3 | [ | const char | 2.4 |
| [ | float | 12.0 | [ | unsigned long | 1.2 |
| v-- | unsigned int | 11.5 | v++ | long | 1.1 |
| [ | union | 10.2 | [ | unsigned int | 1.1 |
| v-- | * | 7.1 | v++ | unsigned short | 1.0 |
| [ | char | 6.8 | v++ | unsigned char | 1.0 |
| v-- | unsigned long | 6.1 | v-- | short | 1.0 |

# Table 985.2: Common token pairs involving ->, ., ->*, +, or -- (as a percentage of all occurrences of each token). Based on the visible form of the .c files.

| Token Sequence | % Occurrence of First Token | % Occurrence of Second Token | Token Sequence | % Occurrence of First Token | % Occurrence of Second Token |
|---|---|---|---|---|---|
| identifier -> | 9.8 | 97.5 | v++ ) | 41.4 | 1.4 |
| identifier v++ | 0.9 | 96.9 | v++ ; | 39.9 | 1.4 |
| identifier v-- | 0.1 | 96.1 | v++ ] | 4.6 | 1.3 |
| identifier . | 3.6 | 89.8 | v++ == | 7.6 | 0.7 |
| 1 | 20.3 | 15.4 | v-- ; | 58.4 | 0.3 |
| -> identifier | 100.0 | 10.1 | v-- ) | 29.1 | 0.1 |
| . identifier | 100.0 | 4.2 | | | |

77) Thus, an undeclared identifier is a violation of the syntax.

# Commentary

This fact was not explicitly pointed out in the C90 Standard, which led some people to believe that the behavior was undefined. The response to DR #163 specified the order in which requirements, given in the standard, needed to be read (to deduce the intended behavior).

# C++

The C++ Standard does not explicitly point out this consequence.

# Other Languages

Some languages regard a reference to an undeclared identifier as a violation of the language semantics that is required to be diagnosed by an implementation.

# Common Implementations

Most implementations treat undeclared identifiers as primary expressions. It is during the subsequent semantic processing where the diagnostic associated with this violation is generated. The diagnostic often points out that the identifier has not been declared rather than saying anything about syntax.

# 6.5.2.1 Array subscripting

# Constraints

One of the expressions shall have type “pointer to object type”, the other expression shall have integer type, and the result has type “type”.