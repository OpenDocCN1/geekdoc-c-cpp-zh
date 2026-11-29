![](bbox=[0.15, 0.05, 0.85, 0.25])

Figure 940.3: Number of expressions containing a given number of all of these kinds of operators. The set of unary operators are the unary-operators plus the prefix/postfix forms of ++ and --. The set of arithmetic operators are the binary operators *, /, %, +, -, and the unary operators + and -. Based on the visible form of the .c files.

# Usage

A study by Bodík, Gupta, and Soffa[130] found that 13.9% of the expressions in SPEC95 were partially redundant, that is, their evaluation is not necessary under some conditions. See Table 1713.1 for information on occurrences of full expressions, and Table 770.2 for visual spacing between binary operators and their operands.

Table 940.2: Occurrence of a token on a physical line (as a percentage of all occurrences of that token and as a percentage of all lines). / * new-line / * denotes a comment containing one or more new-line characters, while / * ... * / denotes that form of comment on a single line. Based on the visible form of the .c files.

| Token | % First Token on Line | % Occurrence of Token | Token | % First Token on Line | % Occurrence of Token |
| :--- | :--- | :--- | :--- | :--- | :--- |
| default | 0.2 | 99.9 | volatile | 0.0 | 50.0 |
| # | 5.0 | 99.9 | int | 1.8 | 47.0 |
| typedef | 0.1 | 99.8 | unsigned | 0.7 | 46.8 |
| static | 2.1 | 99.8 | struct | 1.1 | 38.9 |
| for | 0.8 | 99.7 | const | 0.1 | 35.5 |
| extern | 0.2 | 99.6 | char | 0.5 | 30.5 |
| switch | 0.3 | 99.4 | void | 0.6 | 28.7 |
| case | 1.6 | 97.8 | * | 0.5 | 28.7 |
| \ new-line \ | 13.7 | 97.7 | ++ | 0.0 | 27.8 |
| register | 0.2 | 95.0 | signed | 0.0 | 27.2 |
| return | 3.3 | 94.5 | && | 0.3 | 21.2 |
| goto | 0.4 | 94.1 | identifier | 31.1 | 20.8 |
| if | 6.9 | 93.6 | || | 0.2 | 18.4 |
| break | 1.2 | 91.8 | -- | 0.0 | 17.9 |
| continue | 0.2 | 91.3 | short | 0.0 | 16.0 |
| } | 8.3 | 88.3 | error | 0.0 | 15.6 |
| do | 0.1 | 87.3 | string-literal | 0.6 | 12.4 |
| while | 0.4 | 85.2 | sizeof | 0.1 | 11.3 |
| enum | 0.1 | 73.7 | long | 0.1 | 10.1 |
| \ | 0.6 | 70.8 | integer-constant | 2.2 | 6.6 |
| else | 1.1 | 70.2 | ? | 0.0 | 5.6 |
| union | 0.0 | 63.3 | &v | 0.1 | 5.2 |
| \ v ... \ | 5.4 | 62.6 | ~v | 0.1 | 5.0 |
| { | 5.1 | 54.9 | ?: | 0.0 | 5.0 |
| float | 0.0 | 54.0 | i | 0.0 | 4.2 |
| double | 0.0 | 53.6 | floating-constant | 0.0 | 4.1 |