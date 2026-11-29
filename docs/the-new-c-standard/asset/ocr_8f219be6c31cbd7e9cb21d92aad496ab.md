Table 1348.1: Occurence of types used in declarations of objects (as a percentage of all types). Adapted from Englhorn[397] and this book's benchmark programs.

| Type | Embedded | Book's benchmarks |
| :--- | :--- | :--- |
| integer | 55.97 | 37.5 |
| float | 0.05 | 1.6 |
| pointer | 22.08 (data)/0.23 (code) | 48.2 |
| struct/union | 9.88 | 6.1 |
| array | 11.80 | 6.6 |

Table 1348.2: Occurence of types used to declare objects in block scope (as a percentage of all such declarations). Based on the translated form of this book's benchmark programs.

| Type | % | Type | % |
| :--- | :--- | :--- | :--- |
| int | 28.1 | long | 3.0 |
| struct * | 27.7 | union * | 2.9 |
| other-types | 10.5 | unsigned short | 2.3 |
| unsigned int | 5.8 | unsigned char | 2.0 |
| short | 4.9 | unsigned long | 1.8 |
| unsigned long | 4.8 | char [] | 1.5 |
| unsigned char * | 3.5 | unsigned char * | 1.3 |

Table 1348.3: Occurence of types used to declare objects with internal linkage (as a percentage of all such declarations). Based on the translated form of this book's benchmark programs.

| Type | % | Type | % |
| :--- | :--- | :--- | :--- |
| int | 20.9 | const char [] | 2.4 |
| other-types | 14.4 | unsigned int | 1.8 |
| struct | 13.0 | const struct | 1.8 |
| struct * | 8.2 | void (*) | 1.7 |
| struct char * const | 7.4 | const unsigned char [] | 1.6 |
| ( const char * const ) [] | 6.0 | unsigned int [] | 1.4 |
| unsigned char [] | 3.4 | int (*) | 1.4 |
| unsigned short [] | 3.3 | ( struct * ) [] | 1.3 |
| int [] | 2.9 | ( char * ) | 1.3 |
| char * | 2.8 | unsigned long | 1.2 |
| char [] | 2.7 | const short [] | 1.2 |

Table 1348.4: Occurence of types used to declare objects with external linkage (as a percentage of all such declarations). Based on the translated form of this book's benchmark programs.

| Type | % | Type | % |
| :--- | :--- | :--- | :--- |
| int | 22.8 | char * | 3.2 |
| const char [] | 15.4 | union * | 3.0 |
| other-types | 10.5 | float | 2.4 |
| struct * | 10.3 | extern | 1.4 |
| const * | 10.2 | char [] | 1.4 |
| const struct | 8.2 | unsigned int | 1.2 |
| void (*) | 4.6 | int [] | 1.2 |
| struct [] | 4.1 | | |

# Constraints