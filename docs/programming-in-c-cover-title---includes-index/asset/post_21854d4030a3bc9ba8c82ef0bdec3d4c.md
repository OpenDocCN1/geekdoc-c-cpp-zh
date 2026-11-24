
42. C is a/an

- a. Assembly-level language
- b. Machine-level language
- c. High-level language
- d. None of these

43. C is a

- a. General-purpose language
- b. Case-sensitive language
- c. Procedural language
- d. All of these

44. Which of the following cannot be the first character of the identifier?

- a. A digit
- b. A letter
- c. An underscore
- d. None of these

45. Which of the following cannot be used as an identifier?

- a. Variable name
- b. Constant name
- c. Function name
- d. Keyword

46. Which of the following is not a basic data type?

- a. char
- b. float
- c. long
- d. double

47. Which of the following is not a type modifier?

- a. long
- b. unsigned
- c. signed
- d. double

48. Which of the following is a type qualifier?

- a. const
- b. signed
- c. long
- d. short

49. Which of the following is used to make an identifier a constant?

- a. const
- b. signed
- c. volatile
- d. None of these

50. Which of the following have both l-value and r-value?

- a. Variables
- b. Constants
- c. Both variables and constants
- d. None of these

51. Which of the following is not a C keyword?

- a. typedef
- b. enum
- c. volatile
- d. type

52. Qualified constant can be

- a. Initialized with a value
- b. Assigned a value
- c. Both initialized and assigned
- d. Neither initialized nor assigned

53. Which of the following is not a valid literal constant?

- a. 'A'
- b. L234
- c. "ABC"
- d. None of these

54. Which of the following is not a valid floating point literal constant?

- a. +32e-5
- b. 4.1e8
- c. -2.8e23
- d. +325.34

55. By default, any real constant in C is treated as

- a. A float
- b. A double
- c. A long double
- d. Depends upon the memory model

56. Which of the following is not a valid escape sequence?

- a. \r
- b. \a
- c. \v
- d. \m

57. Escape sequence begins with

- a. /
- b. \
- c. %
- d. -

58. Single-line comment is terminated by

- a. //
- b. End of line
- c. */
- d. None of these

59. The maximum number of characters in a character literal constant can be

- a. 0
- b. 1
- c. 2
- d. Any number

60. Which of the following character is not a printable character?

- a. New line character
- b. Backslash character
- c. Quotation mark
- d. All of these

61. Attributes that characterize variables in C language are

- a. Its name and location in the memory
- b. Its value and its type
- c. Its storage class
- d. All of these

62. In the assignment statement x*=1; the meaning of the occurrence of the variable x to the left of the assignment symbol is its

- a. Location (l-value)
- b. Value (r-value)
- c. Type
- d. None of these

63. Which one is an example of derived data type?

- a. Array type
- b. Pointer type
- c. Function type
- d. All of these.

64. In C language, which method is used for determining the type equivalence?

- a. Structural equivalence
- b. Name equivalence
- c. Both of these
- d. None of these

65. In the assignment statement x*=1; the meaning of the occurrence of the variable x to the right of the assignment symbol is its:

- a. Location (l-value)
- b. Value (r-value)
- c. Type
- d. None of these

66. If specific implementation of C language uses 2 bytes for the storage of integer data type, what is the maximum value that an integer variable can take?

- a. 32767
- b. 32768
- c. -32768
- d. 65535

67. If specific implementation of C language uses 2 bytes for the storage of integer data type, then what is the minimum value that an integer variable can take?

- a. –32767
- b. –32768
- c. 0
- d. None of these

68. Which of the following format specifier is used for printing an integer value in octal format?

- a. %x
- b. %X
- c. %o
- d. %i

69. How many bytes are occupied by the string literal constant “yz” in the memory?

- a. 1
- b. 2
- c. 3
- d. 4

70. The variables and constants of which of the following type cannot be declared?

- a. int**
- b. int(*)[]
- c. void
- d. float

## Outputs and Explanations to Code Snippets

### 21. 72 58 114 14

Explanation:
All the outputs are desired in the decimal number system because of %d specifier. Now, 72 is a decimal number, 072 is an octal number equivalent to 58 in the decimal number system, 0x72 and 0X72 are hexadecimal numbers equivalent to 114 in the decimal number system. Hence, the output is 72 58 114 14.

### 22. 72 110 48

Explanation:
72 is to be printed in the decimal (%d specifier), the octal (%o specifier) and the hexadecimal number system (%x specifier). The octal equivalent of 72 is 110 and the hexadecimal equivalent of 72 is 48. Hence, the output is 72 110 48.

### 23. 72 58 114 14

Explanation:
%i specifier is used for integers. By default, it will output integer in the decimal number system as it is the most commonly used number system.

### 24. 00032, 32, 32

Explanation:
In the given format string, width specifiers are used along with the format specifiers. Width specifier sets the minimum width for an output value.
%5d means output will be minimum 5 columns wide and will be right justified.
%-5d means output will be minimum 5 columns wide and will be left justified.
%05d means output will be minimum 5 columns wide, right justified, and the blank columns will be padded by zeros.

| %05d ('cw = 5, rj, padding of 0's) | %5d ('cw = 5, rj) | %-5d ('cw = 5, - . is used for lj) |
|------------------------------------|-------------------|------------------------------------|
| 00032 | 32 | 32 |

*'cw is column width, rj is right justified and lj is left justified. Hence, the output is 00032, 32, 32.

### 25. 45.600, 45.600, 00045.600, 45.600, 45, 46

Explanation:
In the given format string, width specifiers and precision specifiers are used along with the format specifiers. Precision specification always begins with a period to separate it from the preceding width specifier. %6.3f means output is 6 columns wide. 3 is the number of digits after decimal. It is shown as

```
4 5 . 6 0 0
```

%06.3f means output is 6 columns wide. 3 is the number of digits after decimal. 0 means blank spaces are to be padded by zeros. It is shown as

```
4 5 . 6 0 0
```

%09.3f means output is 9 columns wide. 3 is the number of digits after decimal. 0 means blanks spaces are to be padded by zeros. By default, the output is right justified. It is shown as

```
0 0 0 4 5 . 6 0 0
```

%-09.3f means output is 9 columns wide. 3 is the number of digits after decimal. Since – is used, the output will be left justified. Here the output shows blank spaces, and padding by zeros has not been done because only 3 digits can be printed after the decimal. It is shown as

```
4 5 . 6 0 0
```

%6.0f means output is 6 columns wide. 0 is the number of digits after the decimal. Rounding off will take place and 45.64 will be rounded to 46. The output will be

```
4 6
```

%6.0f means output is 6 columns wide. 0 is the number of digits after the decimal. Rounding off will take place and 45.8 will be rounded to 46. It is shown as

```
4 6
```

### 26. -32768 0

Explanation:
Since the assigned values exceed the maximum value of integer type and unsigned integer type, the values wrap around to the other side of the range. Hence, the outputs are -32768 (minimum value of signed integer) and 0 (minimum value of unsigned integer).

### 27. -128 0

Explanation:
Since the assigned values exceed the maximum value of character type and unsigned character type, the values wrap around to the other side of the range. Hence, the outputs are -128 (minimum value of signed character) and 0 (minimum value of unsigned character).

### 28. +INF -INF

Explanation:
Range wraps around only in case of integral data type. Wrap around does not occur in case of float and double data types. In case of float and double data types, if the value falls outside the range +INF or -INF is the output.

> +INF refers to +Infinity and -INF refers to -Infinity.

### 29. 65 A

Explanation:
Integers and characters together form integral data type and are not separated internally. If characters are printed using %d specifier, it gives the ASCII equivalent of the character. Hence, the output is 65. ASCII code of 'A' is 65. If %c specifier is used, it prints the character, i.e. 'A'.

### 30. char occupies 1 byte
int occupies 2 bytes
float occupies 4 bytes

Explanation:
sizeof operator outputs the size of the given data type.

### 31. bytes occupied by 7=1
bytes occupied by 7=2
bytes occupied by 7.0=8

Explanation:
sizeof operator can also take constant as input and returns the number of bytes required by the data type of that constant as output. 7.0 is a real floating number and will be treated as double type. Hence, sizeof(7.0) gives 8.

### 32. 1

Explanation:
'\n' is a character, more specifically a new line character. Hence, sizeof operator returns 1, i.e. the size of a character.

### 33. Garbage

Explanation:
Since format specifiers %d and %c are not linked to any value, they will output garbage. This is only applicable for %d and %c specifiers. If %d specifier is not linked, it leads to abnormal program termination.

### 34. 2 2 2 2 4
8 4

Explanation:
032, 0x32, 32 all are integers in different number systems. 32U is an unsigned integer. Hence, their size is 2. 32L is a long integer of size 4. 32.4 is a real floating-type number and is treated as a double of size 8. 32.4f and 32.4F are float and their size is 4. Hence, the output.
