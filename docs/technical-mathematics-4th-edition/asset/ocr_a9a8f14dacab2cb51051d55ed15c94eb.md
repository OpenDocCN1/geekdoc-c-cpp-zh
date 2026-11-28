# EXAMPLE 16.38

Convert the binary number 110 0101 1111.1100 1012, to its octal equivalent.

SOLUTION As before, we begin by rewriting this number in clusters of three digits. This time there are 11 digits to the left of the binary point and 7 digits to the right. Neither 11 nor 7 is a multiple of 3. For 11, the next largest multiple of 3 is 12, so we will first add one 0 to the left of the integer part of this binary number. For 7, the next largest multiple of 3 is 9, so we will add two 0s to the right of the number.

110 0101 1111.1100 1012 = 0110 0101 1111.1100 1010 0

Rewrite the number in three-digit clusters:
= 011 001 011 111.110 010 1002

Write the octal value of each three-digit cluster:
= 3 1 3 7 . 6 2 48

So, the binary number 110 0101 1111.1100 1012 has the octal equivalent of 3137.62488.

# ASCII: AN APPLICATION OF BINARY AND OCTAL NUMBERS

The words you are reading were typed on a computer. How did the computer know that pressing an A key should produce an image of an A on the computer screen? It all began in the 1870s when a Frenchman Jean-Maurice-Émile Baudot began developing a telegraph system that would print a message in ordinary alphabetic characters on a strip of paper. His method eventually evolved into the American Standard Code for Information Interchange, or ASCII. Computers can only understand numbers, so the ASCII code is a numerical representation of a character such as an “A” or a “?” or an action such as pressing the space key.

The original ASCII code used seven-bit words and consisted of 128 characters. As people required computers to understand additional characters, the code was expanded to eight-bit words and 256 characters. Some of the characters are shown in Table 16.7. Notice that starts with the 32nd character. The first 31 are nonprinting and not of interest to this discussion. We will also not consider those after first 128.

Here is a sentence written using octal code: 124 150 151 163 041 151 163 041 101 123 103 111 111 041 143 157 144 145 056 If you use Table 16.7 to translate this, you find that it is the sentence “This is ASCII code.” Notice that each octal number represents a single character. This same sentence is binary code is: 01010100 01101000 01101001 01110011 0100000 01101001 01110011 0100000 01110100 01101001 01110011 00100000 01000001 01010011 01000011 01001001 01000011 01000101 00101110 Here each byte represents one character. Fortunately, we seldom have to write our sentences in either binary or octal code and the computer does the work for us.