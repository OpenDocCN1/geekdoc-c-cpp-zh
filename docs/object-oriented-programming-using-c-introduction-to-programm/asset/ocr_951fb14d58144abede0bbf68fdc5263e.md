![](bbox=[0.186, 0.106, 0.933, 0.206])

Figure 14-37 Output of Driver2.cpp program

# USING A MASK TO CONVERT LETTERS FROM LOWERCASE TO UPPERCASE

Working with masks can provide some useful insights to how data items are stored on your computer. For example, in both the ASCII and Unicode systems, every lowercase letter is represented by a number that is exactly 32 higher than its uppercase version. There are only 26 letters in the English alphabet, so why are the upper- and lowercase alphabets 32 digits apart? As you continue to study computers, you will find that numbers that are powers of 2 (2, 4, 8, 16, 32, 64, and so on) play a part in many scenarios. Because upper- and lowercase letters are 32 apart, it means they are only one bit's value apart—the bit that is six positions from the right in a binary number.

For example, Figure 14-38 shows how the letter 'a' is represented in computer memory. Its binary value is 97, so its binary representation is 01100001. When you use the bitwise & operator, if you use the value for which every bit is on except position 32 (in other words, decimal value 223), then the result is that all bits that were on remain on and all bits that were off remain off, except for the bit in the 32 column. That bit is turned off by the mask, making the result 32 smaller than the original.

| Value of position: | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|---|---|---|---|---|---|---|---|---|
| Character 'a': | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 |
| & | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |

Figure 14-38 Converting 'a' to 'A' using a bitwise AND operator

In the next steps, you will prove that this mask works.

+   1. Open a new file in your editor, and enter the short program in Figure 14-39. The program prompts the user for a lowercase letter, applies the mask that converts the character to uppercase (in the shaded statement), and outputs the uppercase equivalent.