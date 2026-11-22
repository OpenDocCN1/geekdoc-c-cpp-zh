
So, let's dive in and unlock the full potential of C programming!

## 3.1 AN INTRODUCTION TO NUMERAL SYSTEMS

Numeral systems, also known as number systems, are methods of representing numbers that allow us to express quantities and perform computations. These systems have been instrumental to human civilizations for thousands of years, enabling scientific, economic, and technological advancements.

In the simplest terms, a numeral system is a way to express numbers using a consistent set of symbols. The exact symbols and how they are arranged vary from one system to another, but the underlying concept remains the same.

There are several types of numeral systems, each defined by its "base" or "radix" - the number of unique digits, including zero, used to represent numbers. Some commonly used numeral systems include:

- 1. Decimal (Base-10): This is the system most commonly used in everyday life. It employs ten symbols, from 0-9.
- 2. Binary (Base-2): This is the fundamental language of digital electronics and computer systems, using only two symbols: 0 and 1.
- 3. Octal (Base-8): This system uses eight symbols, from 0-7. While less common today, it was widely used in early computing systems.
- 4. Hexadecimal (Base-16): This system uses sixteen symbols: 0-9 and A-F. It is frequently used in computing and digital systems because it represents large binary numbers in a more human-readable format.

These numeral systems, while different in their representation, serve the same purpose: to express and manipulate quantities. Understanding the relationships and conversions between these systems is crucial for various scientific and computing domains. In the subsequent chapters, we will delve into each of these systems and their interconversion in detail, enabling you to interact with and understand the digital world more effectively.

### 3.1.1 CONVERTING BINARY FORMATS

Binary, as the term suggests, is a base-2 numeral system, commonly used in digital systems including computers, where only two types of symbols or digits are used: 0 and 1. In contrast, the decimal system that we typically use in everyday life is base-10, composed of ten digits (0-9).

In the realm of digital electronics and computing, the binary system is paramount. Each binary digit, also known as a "bit," represents the fundamental unit of data. A combination of these bits creates larger units, such as a byte (8 bits), kilobyte (1024 bytes), and so forth.

### Converting Decimal to Binary

To convert from decimal to binary, one can use the method of repeated division by 2. The process includes the following steps:

- 1. Divide the decimal number by 2.
- 2. Record the remainder.
- 3. Replace the original decimal number with the quotient from step 1.
- 4. Repeat the process until the quotient is 0.

The binary equivalent of the decimal number is the string of remainders read from bottom to top (i.e., in reverse order of generation).

### Example

Let's convert the decimal number 13 to binary:

- 1. 13 divided by 2 equals 6 remainder 1.
- 2. 6 divided by 2 equals 3 remainder 0.
- 3. 3 divided by 2 equals 1 remainder 1.
- 4. 1 divided by 2 equals 0 remainder 1.

Reading the remainders from the bottom up gives the binary representation of 13 as 1101.

### Converting Binary to Decimal

The process of converting from binary to decimal involves multiplying each binary digit by 2 raised to an appropriate power, then summing these products.

Here's the step-by-step process:

- 1. Identify the rightmost bit in the binary number. This is the least significant bit. The next bit to the left is two times more significant, and so on. Assign each bit a power of 2 starting from 0 for the rightmost bit and incrementing by 1 as you move left.
- 2. Multiply each binary digit by the corresponding power of 2.
- 3. Sum up all the values obtained from step 2. The result is the decimal equivalent of the binary number.

### Example

Let's convert the binary number 1011 to decimal:

- 1. Assign powers of 2 to each digit:
  1 (2^3), 0 (2^2), 1 (2^1), 1 (2^0).
- 2. Multiply each binary digit by the corresponding power of 2:
  1*2^3, 0*2^2, 1*2^1, 1*2^0 = 8, 0, 2, 1.
- 3. Sum up all the values obtained:
  8 + 0 + 2 + 1 = 11.

Therefore, the binary 1011 is equivalent to the decimal number 11.

In summary, understanding binary format and conversion between decimal and binary is fundamental to grasping how data is represented and manipulated within digital systems. These skills provide the foundation for more advanced concepts such as binary arithmetic, logical operations, and computer programming.

### 3.1.2 CONVERTING HEXADECIMAL FORMATS

The hexadecimal numeral system, often shortened to hex, is a base-16 system, meaning it uses sixteen distinct symbols. It includes the digits 0-9 to represent values zero to nine, and the letters A-F (or alternatively a-f) to represent values ten to fifteen. Hexadecimal is particularly useful in computing and digital systems because it's a human-friendly representation of binary-coded values.

### Converting Decimal to Hexadecimal

The process of converting decimal numbers to hexadecimal is similar to the method used for binary conversion. Instead of dividing by 2, we divide by 16. Here are the steps:

- 1. Divide the decimal number by 16.
- 2. Record the remainder in hexadecimal (i.e., if the remainder is 10-15, write down A-F).
- 3. Replace the original decimal number with the quotient.
- 4. Repeat the process until the quotient is 0.

The hexadecimal equivalent of the decimal number is the sequence of remainders read from bottom to top.

### Example

Let's convert the decimal number 255 to hexadecimal:
- 1. 255 divided by 16 equals 15 remainder 15.
- 2. 15 divided by 16 equals 0 remainder 15.

Writing down the remainders in hexadecimal (15 is F), from bottom to top, gives us FF. So, 255 in decimal is FF in hexadecimal.

### Converting Hexadecimal to Decimal

Converting a hexadecimal number to decimal involves a similar method to that used in binary-to-decimal conversion. The process is as follows:

- 1. Identify the rightmost digit in the hexadecimal number. This is the least significant digit. The next digit to the left is sixteen times more significant, and so forth. Assign each digit a power of 16, starting from 0 for the rightmost digit and incrementing by 1 as you move left.
- 2. Multiply each hexadecimal digit (converted to decimal) by the corresponding power of 16.
- 3. Sum up all the values obtained from step 2. The result is the decimal equivalent of the hexadecimal number.

### Example

Let's convert the hexadecimal number AF to decimal:

- 1. Assign powers of 16 to each digit:
  A (16^1), F (16^0).
- 2. Convert A and F to decimal and multiply by the corresponding powers of 16:
  A = 10, F = 15.
  10*16^1, 15*16^0 = 160, 15.
- 3. Sum up all the values obtained:
  160 + 15 = 175.

Therefore, the hexadecimal AF is equivalent to the decimal number 175.

Understanding hexadecimal format and the conversion process between decimal and hexadecimal is key to mastering data representation in digital systems. It is used extensively in various fields of computer science and digital electronics, such as in coding, addressing, identifying, and color representation.

## 3.2 BIT MANIPULATION TECHNIQUES

Bit manipulation involves the construction and modification of data at the level of individual bits. It's a powerful technique that can lead to more efficient code, especially in systems programming and embedded systems.

### Bitwise Operators

Bitwise operators perform operations on the binary representations of integers. Here are the bitwise operators in C:

- Bitwise AND (`&`):

Bitwise AND (`&`) in C (or any other language) operates on the binary representations of integers. It compares each bit of the first operand to the corresponding bit of the second operand. If both bits are 1, the corresponding result bit is set to 1. Otherwise, the result bit is set to 0.

Here is the truth table for the bitwise AND operation:

| Operand 1 (Bit A) | Operand 2 (Bit B) | A `&` B (Result) |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

For instance, if you were to perform a bitwise AND operation on two integers 12 and 13:

```
int a = 12; // In binary: 1100
int b = 13; // In binary: 1101
int result = a & b; // Result: 1100 (in binary), which is 12 in decimal.
```

In this case, the bitwise AND operation would compare the binary bits from `a` and `b` and give the result. The operation is performed on each corresponding pair of bits, and the result is a binary number that represents the decimal number 12, as demonstrated above.

- Bitwise OR (`|`):
