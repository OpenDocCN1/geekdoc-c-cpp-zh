
## Other Bases

It is not a coincidence that we use base 10; after all, our species has 10 fingers. One can imagine a different base, however. Using the rules found in base 10, here's how you can describe base 8:

- 1. The digits used in base 8 are 0–7.
- 2. The columns are powers of 8: 1s, 8s, 64s, and so on.
- 3. With n columns, you can represent 0 to 8^n–1.

To distinguish numbers written in each base, write the base as a subscript next to the number. The number fifteen in base 10 would be written as 15₁₀ and read as “one, five, base ten.”

Therefore, to represent the number 15₁₀ in base 8, you would write 17₈. This read “one, seven, base eight.” Note that it can also be read “fifteen,” because that is the number it continues to represent.

Why 17? The 1 means 1 eight, and the 7 means 7 ones. One eight plus seven ones equals fifteen. Consider fifteen asterisks:

```
*******
*******
```

The natural tendency is to make two groups, a group of ten asterisks and another of five. This would be represented in decimal as 15 (1 ten and 5 ones). You can also group the asterisks as follows:

```
******** *******
```

That is, eight asterisks and seven. That would be represented in base eight as 17₈. That is, 1 eight and 7 ones.

## Around the Bases

You can represent the number fifteen in base 10 as 15, or 15₁₀, in base 9 as 16₉, in base 8 as 17₈, in base 7 as 21₇. Why 21₇? In base 7, there is no numeral 8. To represent fifteen, you need two 7s and one 1.

How do you generalize the process? To convert a base 10 number to base 7, think about the columns: In base 7, they are ones, sevens, forty-nines, three-hundred forty-three, and so on. Why these columns? They represent 7³, 7², 7¹, 7⁰, and so forth. Create a table for yourself:

| 4 | 3 | 2 | 1 |
|---|---|---|---|
| 7³ | 7² | 7¹ | 7⁰ |
| 343 | 49 | 7 | 1 |

> One of the rules of mathematics is that any value raised to the zero power has a result of one. 7⁰ = 1, 10⁰ = 1, 217,549,343⁰ = 1.

The first row represents the column number. The second row represents the power of 7. The third row represents the decimal value of each number in that row.

To convert from a decimal value to base 7, here is the procedure: Examine the number and decide which column to use first. If the number is 200, for example, you know that column 4 (343) is 0, and you don't have to worry about it.

To find out how many 49s there are, divide 200 by 49. The answer is 4, so put 4 in column 3 and examine the remainder: 4. There are no 7s in 4, so put a 0 in the sevens column. There are 4 ones in 4, so put a 4 in the 1s column. The answer is 404₇.

To convert the number 968₁₀ to base 6:

| 5 | 4 | 3 | 2 | 1 |
|---|---|---|---|---|
| 6⁵ | 6⁴ | 6³ | 6² | 6¹ |
| 1296 | 216 | 36 | 6 | 1 |

There are no 1296s in 968, so column 5 has 0. Dividing 968 by 216 yields 4 with a remainder of 104. Column 4 is 4. Dividing 104 by 36 yields 2 with a remainder of 32. Column 3 is 2. Dividing 32 by 6 yields 5 with a remainder of 2. The answer, therefore, is 4252₆.

| 5 | 4 | 3 | 2 | 1 |
|---|---|---|---|---|
| 6⁵ | 6⁴ | 6³ | 6² | 6⁰ |
| 1296 | 216 | 36 | 6 | 1 |
| 0 | 4 | 2 | 5 | 2 |

There is a shortcut when converting from one base to another base (such as 6) to base 10. You can multiply:

```
4 * 216 = 864
2 * 36 = 72
5 * 6 = 30
2 * 1 = 2
968
```

## Binary

Base 2 is the ultimate extension of this idea. There are only two digits: 0 and 1. The columns are as follows:

| Col: | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
| Power: | 2^7 | 2^6 | 2^5 | 2^4 | 2^3 | 2^2 | 2^1 | 2^0 |
| Value: | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

To convert the number 88₁₀ to base 2, you follow the same procedure. There are no 128s, so the column 8 is 0.

There is one 64 in 88, so column 7 is 1, and 24 is the remainder. There are no 32s in 24, so column 6 is 0.

There is one 16 in 24, so column 5 is 1. The remainder is 8. There is one 8 in 8, and so column 4 is 1. There is no remainder, so the rest of the columns are 0:

0 1 0 1 1 0 0 0

To test this answer, convert it back:

```
1 * 64 = 64
0 * 32 = 0
1 * 16 = 16
1 * 8 = 8
0 * 4 = 0
0 * 2 = 0
0 * 1 = 0
88
```

## Why Base 2?

The power of base 2 is that it corresponds cleanly to what a computer needs to represent. Computers do not know anything at all about letters, numerals, instructions, or programs. At their core, they are just circuitry, and at a given juncture, there either is a lot of power or there is very little.

To keep the logic clean, engineers do not treat this as a relative scale (a little power, some power, more power, or lots of power), but rather as a binary scale (enough power or not enough power). This is simplified to “yes” or “no.” Yes or no can be represented as 1 or 0. By convention, 1 means true or yes, but that is just a convention; it could just as easily have meant false or no.

After you make this great leap of intuition, the power of binary becomes clear: With 1s and 0s, you can represent the fundamental truth of every circuit. (There is power or there isn’t.) All a computer ever knows is, “Is it on, or is it off?” On equals 1, off equals 0.

## Bits, Bytes, and Nybblies

After the decision is made to represent truth and falsehood with 1s and 0s, binary digits (or bits) become very important. Because early computers could send 8 bits at a time, it was natural to start writing code using 8-bit numbers (called bytes).

Half a byte (4 bits) is called a nybble! You may also see this spelled as nibble.

With 8 binary digits, you can represent up to 256 different values. Why? Examine the columns: If all 8 bits are set (1), the value is 255. If none is set (all the bits are clear or zero), the value is 0. 0–255 is 256 possible states.

## What’s a KB?

It turns out that 2^10 (1,024) is roughly equal to 10^3 (1,000). This coincidence was too good to miss, so computer scientists started referring to 2^10 bytes as 1KB or 1 kilobyte, based on the scientific prefix of kilo for thousand.

Similarly, 1,024 * 1,024 (1,048,576) is close enough to one million to receive the designation 1MB or 1 megabyte, and 1,024 megabytes is called 1 gigabyte (giga implies thousand-million or billion).

## Binary Numbers

Computers use patterns of 1s and 0s to encode everything they do. Machine instructions are encoded as a series of 1s and 0s and interpreted by the fundamental circuitry. Arbitrary sets of 1s and 0s can be translated back into numbers by computer scientists, but it would be a mistake to think that these numbers have intrinsic meaning.

For example, the Intel x86 chip set interprets the bit pattern 1001 0101 as an instruction. You certainly can translate this into decimal (149), but that number has no special meaning.

Sometimes the numbers are instructions, sometimes they are values, and sometimes they are codes. One important standardized code set is ASCII. In ASCII, every letter and punctuation is given a seven-digit binary representation. For example, the lower-case letter a is represented by 0110 0001. This is not a number, although you can translate it to the number 97₁₀ (64 + 32 + 1). It is in this sense that people say that the letter a is represented by 97₁₀ in ASCII; but the truth is that the binary representation of 97₁₀, 01100001, is the encoding of the letter a, and the decimal value 97 is a human convenience.

## Hexadecimal

Because binary numbers are difficult to read, a simpler way to represent the same values is sought. Translating from binary to base 10 involves a fair bit of manipulation of numbers; but it turns out that translating from base 2 to base 16 is simple, because there is a very good shortcut.

To understand this, you must first understand base 16, which is known as hexadecimal. In base 16, there are 16 numerals: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, and F. The last six are arbitrary; the letters A-F were chosen because they are easy to represent on a keyboard. The columns in hexadecimal are as follows:

| 4 | 3 | 2 | 1 |
|---|---|---|---|
| 16³ | 16² | 16¹ | 16⁰ |
| 4096 | 256 | 16 | 1 |

To translate from hexadecimal to decimal, you can multiply. Thus, the number F8C₁₆ represents the following:

```
F * 256 = 15 * 256 = 3840
8 * 16 = 128
C * 1 = 12 * 1 = 12
3980
```

Translating the number FC₁₆ to binary is best done by translating first to base 10, and then to binary:

```
F * 16 = 15 * 16 = 240
C * 1 = 12 * 1 = 12
252
```
