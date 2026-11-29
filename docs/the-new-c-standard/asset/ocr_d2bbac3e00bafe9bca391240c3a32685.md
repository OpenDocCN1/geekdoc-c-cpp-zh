# Table 1364.1: Common token pairs involving a storage-class. Based on the visible form of the .c files (the keyword auto occurred 14 times).

| Token Sequence | % Occurrence of First Token | % Occurrence of Second Token | Token Sequence | % Occurrence of First Token | % Occurrence of Second Token |
|---|---|---|---|---|---|
| static void | 33.7 | 32.7 | extern int | 32.1 | 1.7 |
| static int | 28.2 | 15.1 | register struct | 19.1 | 1.4 |
| typedef union | 3.2 | 11.0 | typedef struct | 62.4 | 1.2 |
| static char | 1.5 | 10.0 | register int | 20.0 | 1.2 |
| static volatile | 0.9 | 8.6 | register char | 10.2 | 1.2 |
| typedef enum | 10.8 | 8.2 | register unsigned | 6.1 | 0.9 |
| static signed | 0.0 | 6.5 | extern char | 7.4 | 0.9 |
| static unsigned | 3.8 | 5.5 | extern struct | 6.9 | 0.5 |
| extern double | 1.3 | 5.5 | static identifier | 21.0 | 0.3 |
| static char | 4.1 | 5.1 | typedef unsigned | 6.2 | 0.2 |
| static struct | 6.4 | 4.8 | typedef identifier | 7.9 | 0.0 |
| register enum | 1.6 | 4.6 | register identifier | 35.9 | 0.0 |
| extern void | 21.5 | 2.1 | extern identifier | 23.7 | 0.0 |

# Table 1364.2: Common token pairs involving a storage-class. Based on the visible form of the .h files (the keyword auto occurred 6 times).

| Token Sequence | % Occurrence of First Token | % Occurrence of Second Token | Token Sequence | % Occurrence of First Token | % Occurrence of Second Token |
|---|---|---|---|---|---|
| typedef union | 12.4 | 67.1 | typedef unsigned | 6.6 | 3.1 |
| typedef enum | 6.2 | 37.2 | extern unsigned | 2.9 | 2.8 |
| typedef signed | 0.5 | 28.6 | static void | 10.3 | 2.2 |
| extern volatile | 23.8 | 28.0 | static signed | 4.0 | 1.6 |
| extern volatile | 0.3 | 17.9 | static int | 7.0 | 1.2 |
| typedef struct | 46.3 | 16.6 | extern identifier | 32.2 | 0.9 |
| extern int | 23.2 | 15.2 | register long | 16.0 | 0.8 |
| extern float | 0.3 | 9.8 | register unsigned | 24.8 | 0.6 |
| register signed | 2.6 | 8.2 | static identifier | 70.3 | 0.5 |
| static const | 6.4 | 5.0 | register int | 18.4 | 0.3 |
| extern struct | 3.8 | 4.8 | typedef identifier | 16.7 | 0.2 |
| extern struct | 4.3 | 3.3 | register identifier | 18.4 | 0.0 |

# Constraints

At most, one storage-class specifier may be given in the declaration specifiers in a declaration.[100]

# Commentary

The storage-class specifier can be used in a declaration to specify two attributes: the storage duration, and linkage. There is only one context where the appearance of a storage-class specifier in a declaration can affect the storage duration of the object being declared. An object declared in block scope has automatic storage duration unless either of the keywords extern or static appear in its declaration. In which case it has static storage duration. The presence of the storage-class specifiers typedef, extern, and static may be the default linkage given to an identifier, because of where it is declared in the source, to be changed.

![](bbox=[0.02, 0.72, 0.06, 0.82])

# C++

While the C++ Standard (7.1.1p1) contains the same requirement, it does not include typedef in the list of storage-class specifiers. There is no wording in the C++ limiting the number of instances of the typedef decl-specifier in a declaration.

Source developed using a C++ translator may contain more than one occurrence of the typedef decl-specifier in a declaration.