67. If specific implementation of C language uses 2 bytes for the storage of integer data type, then what is the minimum value that an integer variable can take?
a. –32767
b. –32768
c. 0
d. None of these

68. Which of the following format specifier is used for printing an integer value in octal format?
a. %x
b. %X
c. %o
d. %i

69. How many bytes are occupied by the string literal constant “yz” in the memory?
a. 1
b. 2
c. 3
d. 4

70. The variables and constants of which of the following type cannot be declared?
a. int**
b. int(*)[]
c. void
d. float

# Outputs and Explanations to Code Snippets

21. 72 58 114 14
Explanation:
All the outputs are desired in the decimal number system because of %d specifier. Now, 72 is a decimal number, 072 is an octal number equivalent to 58 in the decimal number system, 0x72 and 0X72 are hexadecimal numbers equivalent to 114 in the decimal number system. Hence, the output is 72 58 114 14.

22. 72 110 48
Explanation:
72 is to be printed in the decimal (%d specifier), the octal (%o specifier) and the hexadecimal number system (%x specifier). The octal equivalent of 72 is 110 and the hexadecimal equivalent of 72 is 48. Hence, the output is 72 110 48.

23. 72 58 114 14
Explanation:
%i specifier is used for integers. By default, it will output integer in the decimal number system as it is the most commonly used number system.

24. 00032, 32.32
Explanation:
In the given format string, width specifiers are used along with the format specifiers. Width specifier sets the minimum width for an output value.
%5d means output will be minimum 5 columns wide and will be right justified.
%-5d means output will be minimum 5 columns wide and will be left justified.
%05d means output will be minimum 5 columns wide, right justified, and the blank columns will be padded by zeros.

| 0 | 0 | 0 | 3 | 2 | , | %5d | | 3 | 2 | , | 3 | 2 | | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| %05d ('cw = 5, rj, padding of 0's) | | %5d ('cw = 5, rj) | | %-5d ('cw = 5, - . is used for lj) |