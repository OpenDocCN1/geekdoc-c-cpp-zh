```
total = 0
While the roman number string is not empty
  If the first character has a larger value than the second, or the string has length 1
    Add value[first character] to total.
    Remove the character.
  Else
    Add value[second character] - value[first character] to total.
    Remove both characters.
```

P5.23 In Exercise P3.23 you were asked to write a program to convert a number to its representation in Roman numerals. At the time, you did not know how to eliminate duplicate code, and as a consequence the resulting program was rather long. Rewrite that program by implementing and using the following function:

![](bbox=[0.76, 0.23, 0.92, 0.32])

```
string roman_digit(int n, string one, string five, string ten)
```

That function translates one digit, using the strings specified for the one, five, and ten values. You would call the function as follows:

```
roman_ones = roman_digit(n % 10, "I", "V", "X");
n = n / 10;
roman_tens = roman_digit(n % 10, "X", "L", "C");
...
```

P5.24 Postal bar codes. For faster sorting of letters, the United States Postal Service encourages companies that send large volumes of mail to use a bar code denoting the zip code (see Figure 9).

```
*************************** ECRLOT ** CO57

CODE C677RITS2
JOHN DOE
1005 FRANKLIN BLVD
SUNNYVALE CA 95014 - 5143       CO57

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
```

Figure 9 A Postal Bar Code

The encoding scheme for a five-digit zip code is shown in Figure 10. There are full-height frame bars on each side. The five encoded digits are followed by a check digit, which is computed as follows: Add up all digits, and choose the check digit to make the sum a multiple of 10. For example, the zip code 95014 has a sum of 19, so the check digit is 1 to make the sum equal to 20.

![](bbox=[0.4, 0.8, 0.7, 0.89])

Figure 10 Encoding for Five-Digit Bar Codes