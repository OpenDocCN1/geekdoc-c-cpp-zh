
Consider the following 12-digit binary number and its octal and hexadecimal equivalents. See if you can determine how this relationship makes it convenient to abbreviate binary numbers in octal or hexadecimal. The answers follow the numbers.

| Binary number | Octal equivalent | Hexadecimal equivalent |
| :--- | :--- | :--- |
| 100011010001 | 4321 | 8D1 |

To see how the binary number converts easily to octal, simply break the 12-digit binary number into groups of three consecutive bits, starting from the right, and write those groups over the corresponding digits of the octal number as follows:

| 100 | 011 | 010 | 001 |
| :--- | :--- | :--- | :--- |
| 4 | 3 | 2 | 1 |

Note that the octal digit you’ve written under each group of three bits corresponds precisely to the octal equivalent of that 3-digit binary number, as shown in Fig. D.7. The same kind of relationship can be observed in converting from binary to hexadecimal. Break the 12-digit binary number into groups of four consecutive bits, starting from the right, and write those groups over the corresponding digits of the hexadecimal number as follows:

| 1000 | 1101 | 0001 |
| :--- | :--- | :--- |
| 8 | D | 1 |

Notice that the hexadecimal digit you wrote under each group of four bits corresponds precisely to the hexadecimal equivalent of that 4-digit binary number as shown in Fig. D.7.

## D.3 Converting Octal and Hexadecimal Numbers to Binary Numbers

In the previous section, we saw how to convert binary numbers to their octal and hexadecimal equivalents by forming groups of binary digits and simply rewriting them as their equivalent octal digit values or hexadecimal digit values. This process may be used in reverse to produce the binary equivalent of a given octal or hexadecimal number.

For example, the octal number 653 is converted to binary simply by writing the 6 as its 3-digit binary equivalent 110, the 5 as its 3-digit binary equivalent 101 and the 3 as its 3-digit binary equivalent 011 to form the 9-digit binary number 110101011.

The hexadecimal number FAD5 is converted to binary simply by writing the F as its 4-digit binary equivalent 1111, the A as its 4-digit binary equivalent 1010, the D as its 4-digit binary equivalent 1101 and the 5 as its 4-digit binary equivalent 0101 to form the 16-digit binary 1111101011010101.

## D.4 Converting from Binary, Octal or Hexadecimal to Decimal

We are accustomed to working in decimal, and therefore it is often convenient to convert a binary, octal, or hexadecimal number to decimal to get a sense of what the number is “really” worth. Our diagrams in Section D.1 express the positional values in decimal. To convert a number to decimal from another base, multiply the decimal equivalent of each digit by its positional value and sum these products. For example, the binary number 110101 is converted to decimal 53 as shown in Fig. D.8.

| Positional values: | 32 | 16 | 8 | 4 | 2 | 1 |
| Symbol values: | 1 | 1 | 0 | 1 | 0 | 1 |
| Products: | 1*32=32 | 1*16=16 | 0*8=0 | 1*4=4 | 0*2=0 | 1*1=1 |
| Sum: | = 32 + 16 + 0 + 4 + 0 + 1 = 53 |

Fig. D.8 | Converting a binary number to decimal.

To convert octal 7614 to decimal 3980, we use the same technique, this time using appropriate octal positional values, as shown in Fig. D.9.

| Positional values: | 512 | 64 | 8 | 1 |
| Symbol values: | 7 | 6 | 1 | 4 |
| Products: | 7*512=3584 | 6*64=384 | 1*8=8 | 4*1=4 |
| Sum: | = 3584 + 384 + 8 + 4 = 3980 |

Fig. D.9 | Converting an octal number to decimal.

To convert hexadecimal AD3B to decimal 44347, we use the same technique, this time using appropriate hexadecimal positional values, as shown in Fig. D.10.

| Positional values: | 4096 | 256 | 16 | 1 |
| Symbol values: | A | D | 3 | B |
| Products: | A*4096=40960 | D*256=3328 | 3*16=48 | B*1=11 |
| Sum: | = 40960 + 3328 + 48 + 11 = 44347 |

Fig. D.10 | Converting a hexadecimal number to decimal.

## D.5 Converting from Decimal to Binary, Octal or Hexadecimal

The conversions in Section D.4 follow naturally from the positional notation conventions. Converting from decimal to binary, octal, or hexadecimal also follows these conventions.

Suppose we wish to convert decimal 57 to binary. We begin by writing the positional values of the columns right to left until we reach a column whose positional value is greater than the decimal number. We do not need that column, so we discard it. Thus, we first write:

| Positional values: | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

Then we discard the column with positional value 64, leaving:

| Positional values: | 32 | 16 | 8 | 4 | 2 | 1 |
|---|---|---|---|---|---|---|

Next we work from the leftmost column to the right. We divide 32 into 57 and observe that there is one 32 in 57 with a remainder of 25, so we write 1 in the 32 column. We divide 16 into 25 and observe that there is one 16 in 25 with a remainder of 9 and write 1 in the 16 column. We divide 8 into 9 and observe that there is one 8 in 9 with a remainder of 1. The next two columns each produce quotients of 0 when their positional values are divided into 1, so we write 0s in the 4 and 2 columns. Finally, 1 into 1 is 1, so we write 1 in the 1 column. This yields:

| Positional values: | 32 | 16 | 8 | 4 | 2 | 1 |
|---|---|---|---|---|---|---|
| Symbol values: | 1 | 1 | 1 | 0 | 0 | 1 |

and thus decimal 57 is equivalent to binary 111001.

To convert decimal 103 to octal, we begin by writing the positional values of the columns until we reach a column whose positional value is greater than the decimal number. We do not need that column, so we discard it. Thus, we first write:

| Positional values: | 512 | 64 | 8 | 1 |
|---|---|---|---|---|

Then we discard the column with positional value 512, yielding:

| Positional values: | 64 | 8 | 1 |
|---|---|---|---|

Next we work from the leftmost column to the right. We divide 64 into 103 and observe that there is one 64 in 103 with a remainder of 39, so we write 1 in the 64 column. We divide 8 into 39 and observe that there are four 8s in 39 with a remainder of 7 and write 4 in the 8 column. Finally, we divide 1 into 7 and observe that there are seven 1s in 7 with no remainder, so we write 7 in the 1 column. This yields:

| Positional values: | 64 | 8 | 1 |
|---|---|---|---|
| Symbol values: | 1 | 4 | 7 |

and thus decimal 103 is equivalent to octal 147.

To convert decimal 375 to hexadecimal, we begin by writing the positional values of the columns until we reach a column whose positional value is greater than the decimal number. We do not need that column, so we discard it. Thus, we first write:

| Positional values: | 4096 | 256 | 16 | 1 |
|---|---|---|---|---|

Then we discard the column with positional value 4096, yielding:

| Positional values: | 256 | 16 | 1 |
|---|---|---|---|

Next we work from the leftmost column to the right. We divide 256 into 375 and observe that there is one 256 in 375 with a remainder of 119, so we write 1 in the 256 column. We divide 16 into 119 and observe that there are seven 16s in 119 with a remainder of 7 and write 7 in the 16 column. Finally, we divide 1 into 7 and observe that there are seven 1s in 7 with no remainder, so we write 7 in the 1 column. This yields:

| Positional values: | 256 | 16 | 1 |
|---|---|---|---|
| Symbol values: | 1 | 7 | 7 |

and thus decimal 375 is equivalent to hexadecimal 177.

## D.6 Negative Binary Numbers: Two's Complement Notation

The discussion so far in this appendix has focused on positive numbers. In this section, we explain how computers represent negative numbers using two's complement notation. First we explain how the two's complement of a binary number is formed, then we show why it represents the negative value of the given binary number.

Consider a machine with 32-bit integers. Suppose

```
int value = 13;
```

The 32-bit representation of value is

```
00000000 00000000 00000000 00001101
```

To form the negative of value we form its one's complement by applying C++'s bitwise complement operator (~):

```
onesComplementOfValue = ~value;
```

Internally, ~value is now value with each of its bits reversed—ones become zeros and zeros become ones, as follows:

```
value:
00000000 00000000 00000000 00001101
~value (i.e., value's one's complement):
11111111 11111111 11111111 11110010
```

To form the two's complement of value, we simply add 1 to value's one's complement. Thus

```
Two's complement of value:
11111111 11111111 11111111 11110011
```

Now if this is in fact equal to -13, we should be able to add it to binary 13 and obtain a result of 0. Let's try this:

```
00000000 00000000 00000000 00001101
+11111111 11111111 11111111 11110011
-----------------------------------
00000000 00000000 00000000 00000000
```

The carry bit coming out of the leftmost column is discarded and we indeed get 0 as a result. If we add the one's complement of a number to the number, the result will be all 1s. The key to getting a result of all zeros is that the two's complement is one more than the one's complement. The addition of 1 causes each column to add to 0 with a carry of 1. The carry keeps moving leftward until it is discarded from the leftmost bit, and thus the resulting number is all zeros.

Computers actually perform a subtraction, such as

```
x = a - value;
```

by adding the two's complement of value to a, as follows:

```
x = a + (-value + 1);
```
