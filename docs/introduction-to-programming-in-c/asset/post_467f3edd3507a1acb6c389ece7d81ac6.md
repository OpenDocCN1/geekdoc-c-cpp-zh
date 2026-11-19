
through 57. The space character is in position 32, and the available punctuation through 47, 58 through 64, 91 through 96, and 123 through 126. Also, there are a number of internal “control” characters, some of which are called metacharacters. These “control” characters are represented by values in the range 0 through 31 and position 127.

The table below lists the ASCII character set for English texts and also includes the metacharacters with which we have become acquainted in the course of using the standard keyboard. A complete table of all ASCII characters, including all control characters, as well as accented characters for most European languages which use Roman-based fonts, can be found in most comprehensive C++ textbooks. The first table below is an incomplete enumeration of the full table. The second table enumerates the full ASCII character set of standard English-language characters in a 10-by-12 array.

### D.1 Incomplete Table of ASCII Collating Sequence for English characters

### Alphabetic Characters (Letters)

| Character | A | B | C | D | E | F | G | H | I | J | K | L | M |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Position in ASCII Collating Sequence | 65 | 66 | 67 | 68 | 69 | 70 | 71 | 72 | 73 | 74 | 75 | 76 | 77 |

| Character | N | O | P | Q | R | S | T | U | V | W | X | Y | Z |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Position in ASCII Collating Sequence | 78 | 79 | 80 | 81 | 82 | 83 | 84 | 85 | 86 | 87 | 88 | 89 | 90 |

| Character | a | b | c | d | e | f | g | h | i | j | k | l | m |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Position in ASCII Collating Sequence | 97 | 98 | 99 | 100 | 101 | 102 | 103 | 104 | 105 | 106 | 107 | 108 | 109 |

| Character | n | o | p | q | r | s | t | u | v | w | x | y | z |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Position in ASCII Collating Sequence | 110 | 111 | 112 | 113 | 114 | 115 | 116 | 117 | 118 | 119 | 120 | 121 | 122 |

### Numeric Digits

| Character | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| Position in ASCII Collating Sequence | 48 | 49 | 50 | 51 | 52 | 53 | 54 | 55 | 56 | 57 |

### Space and Punctuation

| Character | space | ! | " | # | $ | % | & | ' | ( | ) | * | + | , | - | . | / |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Position in ASCII Collating Sequence | 32 | 33 | 34 | 35 | 36 | 37 | 38 | 39 | 40 | 41 | 42 | 43 | 44 | 45 | 46 | 47 |

| Character | : | ; | < | = | > | ? | @ |
|---|---|---|---|---|---|---|---|
| Position in ASCII Collating Sequence | 58 | 59 | 60 | 61 | 62 | 63 | 64 |

| Character | [ | \ | ] | ^ | _ | ` |
|---|---|---|---|---|---|---|
| Position in ASCII Collating Sequence | 91 | 92 | 93 | 94 | 95 | 96 |

| Character | { | \| | } | ~ |
|---|---|---|---|---|
| Position in ASCII Collating Sequence | 123 | 124 | 125 | 126 |

### Common Keyboarding Metacharacters

| Character | nul (\0) | horizontal tab (\t) | newline (\n) |
|---|---|---|---|
| Position in ASCII Collating Sequence | 0 | 9 | 10 |

### D.2 Complete Table of the ASCII English-Language Character Set

The null character is in the zero position. The following 31 characters are metacharacters, which are commonly used for network transmissions and communications among hardware devices. Character 32 is the space character. The characters from 33 through 126 are a mix of punctuation, numeric digits, and uppercase and lowercase alphabetic letters. Character 127 is another metacharacter used for network transmissions. There is also an expanded ASCII character set, which covers alphabetic European characters with accent marks. This character set occupies the positions 128 through 255 in the ASCII collating sequence, but it is not covered in this table.

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | nul | soh | stx | etx | eot | enq | ack | bel | bs | ht |
| 1 | nl | vt | ff | cr | so | si | dle | dc1 | dc2 | dc3 |
| 2 | dc4 | nak | syn | etb | can | em | sub | esc | fs | gs |
| 3 | rs | us | sp | ! | " | # | $ | % | & | ' |
| 4 | ( | ) | * | + | , | - | . | / | 0 | 1 |
| 5 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | : | ; |
| 6 | < | = | > | ? | @ | A | B | C | D | E |
| 7 | F | G | H | I | J | K | L | M | N | O |
| 8 | P | Q | R | S | T | U | V | W | X | Y |
| 9 | Z | [ | \ | ] | ^ | _ | ` | a | b | c |
| 10 | d | e | f | g | h | i | j | k | l | m |
| 11 | n | o | p | q | r | s | t | u | v | w |
| 12 | x | y | z | { | \| | } | ~ | del | | |

## Appendix E

### Bitwise and Boolean Operators

There are six operators that have not been introduced in the main text because of their infrequent use. However, they are listed in Appendix A, “Operator Precedence and Associativity.” These operators are bitwise left-shift (<<), bitwise right-shift (>>), unary bitwise complement (~), bitwise Boolean AND (&), bitwise Boolean inclusive OR (|), and bitwise Boolean exclusive OR (^). The first two of these operators are readily recognizable from their usage as stream operators for inputs (>>) and outputs (<<). These two operators have been overloaded from their original meanings in the C language for usage with stream objects such as cin and cout. All six of these operators have original meanings that involve the manipulation of bits within or among defined variables of a program. All variable types may be used as operands for these operators. However, they are most frequently used with char and int fields. The student is recommended to more advanced C++ textbooks for full explanations of these operators.

The syntax of each operator will be listed below, with a brief explanation and a brief example of its usage in a C++ program.

### E.1 Operator ~ bitwise ones complement

**General format:** ~a, where a is a defined variable.

**Explanation:** The ~ operator produces the ones complement of a value. The complement process is carried from right to left through the bits of a field, including any sign bit. Any bits that are on are turned off, and any bits that are off are turned on.

**Example:**

```
int x = 1;
cout << "bitwise ones complement of " << x << " is " << ~x << endl;
bitwise ones complement of 1 is -2
```

**Note:** there is also a **bitwise twos complement**, for which there is no C++ operator. The twos complement is useful to provide an exact binary correspondence between the absolute value of a negative number and its corresponding positive number. To obtain the twos complement of a negative number, we add 1 to the one's complement. Thus, the bitwise twos complement of 1 is equal to -2 + 1, or -1.

### E.2 Operator << bitwise left-shift

**General format:** a << b, where a is a defined variable and b is a term which is either a defined int variable or an integer constant

**Explanation:** The << operator left-shifts the contents of the variable a by the number of bits specified by the term b.

**Example:**

In a char field initialized to contain the display character 4, a left-shift of one bit is applied, and the result is demonstrated to be the display character h. This occurs because the underlying numeric value of the character 4 in the ASCII collating sequence is 52. The left-shift of 1 moves the contents of the field one bit to the left and turns the rightmost bit off. The result is the integer 104, representing the 104th position in the ASCII collating sequence, which is the character h.

```
char a = '4', b;
b = a << 1;
cout << "bitwise left shift of " << a << " by one bit is " << b << endl;
bitwise left shift of 4 by one bit is h
```

### E.3 Operator >> bitwise right-shift

**General format:** a >> b, where a is a defined variable and b is a term that is either a defined int variable or an integer constant

**Explanation:** The >> operator right-shifts the contents of the variable a by the number of bits specified by the term b.

**Example:**

In a char field initialized to contain the display character j, a right-shift of one bit is applied, and the result is demonstrated to be the display character 5. This occurs because the underlying numeric value of the character j in the ASCII collating sequence is 106. The right-shift of 1 moves the contents of the field one bit to the right and turns the leftmost bit off. The result is the integer 53, representing the 53rd position in the ASCII collating sequence, which is the character 5.

```
char c = 'j', d;
d = c >> 1;
cout << "bitwise right shift of " << c << " by one is " << d << endl;
```
