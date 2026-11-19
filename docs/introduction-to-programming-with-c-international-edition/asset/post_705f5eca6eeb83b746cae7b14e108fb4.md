
| Operator | Type | Associativity |
| :--- | :--- | :--- |
| + | addition | left to right |
| - | subtraction | |
| << | output or bitwise left shift | left to right |
| >> | input or bitwise right shift | |
| < | less than | left to right |
| <= | less than or equal to | |
| > | greater than | |
| >= | greater than or equal to | |
| == | equal | left to right |
| != | not equal | |
| & | bitwise AND | left to right |
| ^ | bitwise exclusive OR | left to right |
| \| | bitwise inclusive OR | left to right |
| && | Boolean AND | left to right |
| \|\| | Boolean OR | left to right |
| ?: | ternary operator | right to left |
| = | assignment | right to left |
| += | addition assignment | |
| -= | subtraction assignment | |
| *= | multiplication assignment | |
| /= | division assignment | |
| %= | modulus assignment | |
| &= | bitwise AND assignment | |
| ^= | bitwise exclusive OR assignment | |
| \|= | bitwise inclusive OR assignment | |
| <<= | bitwise left-shift assignment | |
| >>= | bitwise right-shift assignment | |

## Number Systems

### D.1 Introduction

Computers use binary numbers internally, because computers are made naturally to store and process 0s and 1s. The binary number system has two digits, 0 and 1. A number or character is stored as a sequence of 0s and 1s. Each 0 or 1 is called a bit (binary digit).

In our daily life we use decimal numbers. When we write a number such as 20 in a program, it is assumed to be a decimal number. Internally, computer software is used to convert decimal numbers into binary numbers, and vice versa.

We write computer programs using decimal numbers. However, to deal with an operating system, we need to reach down to the “machine level” by using binary numbers. Binary numbers tend to be very long and cumbersome. Often hexadecimal numbers are used to abbreviate them, with each hexadecimal digit representing four binary digits. The hexadecimal number system has 16 digits: 0-9 and A-F. The letters A, B, C, D, E, and F correspond to the decimal numbers 10, 11, 12, 13, 14, and 15.

The digits in the decimal number system are 0, 1, 2, 3, 4, 5, 6, 7, 8, and 9. A decimal number is represented by a sequence of one or more of these digits. The value that each digit represents depends on its position, which denotes an integral power of 10. For example, the digits 7, 4, 2, and 3 in decimal number 7423 represent 7000, 400, 20, and 3, respectively, as shown below:

```
[7 4 2 3] = 7 x 10^3 + 4 x 10^2 + 2 x 10^1 + 3 x 10^0
10^3 10^2 10^1 10^0 = 7000 + 400 + 20 + 3 = 7423
```

The decimal number system has ten digits, and the position values are integral powers of 10. We say that 10 is the base or radix of the decimal number system. Similarly, since the binary number system has two digits, its base is 2, and since the hex number system has 16 digits, its base is 16.

If 1101 is a binary number, the digits 1, 1, 0, and 1 represent 1 x 2^3, 1 x 2^2, 0 x 2^1, and 1 x 2^0, respectively:

```
[1 1 0 1] = 1 x 2^3 + 1 x 2^2 + 0 x 2^1 + 1 x 2^0
2^3 2^2 2^1 2^0 = 8 + 4 + 0 + 1 = 13
```

If 7423 is a hex number, the digits 7, 4, 2, and 3 represent 7 x 16^3, 4 x 16^2, 2 x 16^1, and 3 x 16^0, respectively:

```
[7 4 2 3] = 7 x 16^3 + 4 x 16^2 + 2 x 16^1 + 3 x 16^0
16^3 16^2 16^1 16^0 = 28672 + 1024 + 32 + 3 = 29731
```

### D.2 Conversions Between Binary and Decimal Numbers

binary to decimal

Given a binary number \(b_n b_{n-1} b_{n-2} ... b_2 b_1 b_0\), the equivalent decimal value is

\(b_n \times 2^n + b_{n-1} \times 2^{n-1} + b_{n-2} \times 2^{n-2} + ... + b_2 \times 2^2 + b_1 \times 2^1 + b_0 \times 2^0\)

Here are some examples of converting binary numbers to decimals:

| Binary | Conversion Formula | Decimal |
| :--- | :--- | :--- |
| 10 | \(1 \times 2^1 + 0 \times 2^0\) | 2 |
| 1000 | \(1 \times 2^3 + 0 \times 2^2 + 0 \times 2^1 + 0 \times 2^0\) | 8 |
| 10101011 | \(1 \times 2^7 + 0 \times 2^6 + 1 \times 2^5 + 0 \times 2^4 + 1 \times 2^3 + 0 \times 2^2 + 1 \times 2^1 + 1 \times 2^0\) | 171 |

decimal to binary

To convert a decimal number \(d\) to a binary number is to find the bits \(b_n b_{n-1} ... b_2 b_1 b_0\) such that

\(d = b_n \times 2^n + b_{n-1} \times 2^{n-1} + b_{n-2} \times 2^{n-2} + ... + b_2 \times 2^2 + b_1 \times 2^1 + b_0 \times 2^0\)

These bits can be found by successively dividing \(d\) by 2 until the quotient is 0. The remainders are \(b_0, b_1, b_2, ..., b_{n-2}, b_{n-1}\), and \(b_n\).

For example, the decimal number 123 is 1111011 in binary. The conversion is done as follows:

![](img/a3e51f581794c1a71fc8822a36605679_684_0.png)

Tip

The Windows Calculator, as shown in Figure D.1 is a useful tool for performing number conversions. To run it, search for Calculator from the Start button and launch Calculator, then under View select Scientific.

![](img/a3e51f581794c1a71fc8822a36605679_684_1.png)

FIGURE D.1 You can perform number conversions using the Windows Calculator.

### D.3 Conversions Between Hexadecimal and Decimal Numbers

Given a hexadecimal number \(h_nh_{n-1}h_{n-2}\dots h_2h_1h_0\), the equivalent decimal value is

\(h_n \times 16^n + h_{n-1} \times 16^{n-1} + h_{n-2} \times 16^{n-2} + \dots + h_2 \times 16^2 + h_1 \times 16^1 + h_0 \times 16^0\)

Here are some examples of converting hexadecimal numbers to decimals:

| Hexadecimal | Conversion Formula | Decimal |
|---|---|---|
| 7F | \(7 \times 16^1 + 15 \times 16^0\) | 127 |
| FFFF | \(15 \times 16^3 + 15 \times 16^2 + 15 \times 16^1 + 15 \times 16^0\) | 65535 |
| 431 | \(4 \times 16^2 + 3 \times 16^1 + 1 \times 16^0\) | 1073 |

To convert a decimal number \(d\) to a hexadecimal number is to find the hexadecimal digits \(h_nh_{n-1}h_{n-2}\dots h_2h_1h_0\) such that

\(d = h_n \times 16^n + h_{n-1} \times 16^{n-1} + h_{n-2} \times 16^{n-2} + \dots + h_2 \times 16^2 + h_1 \times 16^1 + h_0 \times 16^0\)

These numbers can be found by successively dividing \(d\) by 16 until the quotient is 0. The remainders are \(h_0, h_1, h_2, \dots, h_{n-2}, h_{n-1}\), and \(h_n\).

For example, the decimal number 123 is 7B in hexadecimal. The conversion is done as follows:

![](img/a3e51f581794c1a71fc8822a36605679_685_0.png)

### D.4 Conversions Between Binary and Hexadecimal Numbers

To convert a hexadecimal to a binary number, simply convert each digit in the hexadecimal number into a four-digit binary number, using Table D.1.

For example, the hexadecimal number 7B is 1111011, where 7 is 111 in binary, and B is 1011 in binary.

To convert a binary number to a hexadecimal, convert every four binary digits from right to left in the binary number into a hexadecimal number.

For example, the binary number 111001101 is 38D, since 1101 is D, 1000 is 8, and 11 is 3, as shown below.

![](img/a3e51f581794c1a71fc8822a36605679_685_1.png)

| Hexadecimal | Binary | Decimal |
|---|---|---|
| 0 | 0000 | 0 |
| 1 | 0001 | 1 |
| 2 | 0010 | 2 |
| 3 | 0011 | 3 |
| 4 | 0100 | 4 |
| 5 | 0101 | 5 |
| 6 | 0110 | 6 |
| 7 | 0111 | 7 |
| 8 | 1000 | 8 |
| 9 | 1001 | 9 |
| A | 1010 | 10 |
| B | 1011 | 11 |
| C | 1100 | 12 |
| D | 1101 | 13 |
| E | 1110 | 14 |
| F | 1111 | 15 |

Note Octal numbers are also useful. The octal number system has eight digits, 0 to 7. A decimal number 8 is represented in the octal system as 10.

Here are some good online resources for practicing number conversions:

- http://forums.cisco.com/CertCom/game/binary_game_page.htm
- http://people.sinclair.edu/nickreder/Flash/binDec.htm
- http://people.sinclair.edu/nickreder/Flash/binHex.htm

### D.1 Convert the following decimal numbers into hexadecimal and binary numbers:

- 100; 4340; 2000

### D.2 Convert the following binary numbers into hexadecimal and decimal numbers:

- 1000011001; 1000000000; 100111

### D.3 Convert the following hexadecimal numbers into binary and decimal numbers:

- FEFA9; 93; 2000

## Bitwise Operations

To write programs at the machine-level, often you need to deal with binary numbers directly and perform operations at the bit-level. C++ provides the bitwise operators and shift operators defined in the following table.

| Operator | Name | Example | Description |
| :--- | :--- | :--- | :--- |
| & | bitwise AND | 10101110 & 10010010 yields 10000010 | The AND of two corresponding bits yields 1 if both bits are 1. |
| \| | Bitwise inclusive OR | 10101110 \| 10010010 yields 10111110 | The OR of two corresponding bits yields 1 if either bit is 1. |
| ^ | Bitwise exclusive OR | 10101110 ^ 10010010 yields 00111100 | The XOR of two corresponding bits yields 1 only if two bits are different. |
| ~ | One's complement | ~10101110 yields 01010001 | The operator toggles each bit from 0 to 1 and from 1 to 0. |
| << | Left shift | 10101110 << 2 yields 10111000 | Shift bits in the first operand left by the number of the bits specified in the second operand, filling with 0s on the right. |
| >> | Right shift for unsigned integer | 1010111010101110 >> 4 yields 0000101010111010 | Shift bit in the first operand right by the number of the bits specified in the second operand, filling with zeros on the left. |
| >> | Right shift for signed integer | | The behavior depends on the platform. Therefore, you should avoid right shift signed integers. |

All the bitwise operators can form bitwise assignment operators such as &=, |=, <<=, and >>=.
