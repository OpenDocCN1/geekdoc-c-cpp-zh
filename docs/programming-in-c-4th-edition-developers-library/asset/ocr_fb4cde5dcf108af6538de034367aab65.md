```
Enter a single character:
8
It's a digit.
```

# Program 5.7 Output (Second Rerun)

Click here to view code image

```
Enter a single character:
B
It's an alphabetic character.
```

The first test that is made after the character is read in determines whether the char variable c is an alphabetic character. This is done by testing if the character is either a lowercase letter or an uppercase letter. The former test is made by the expression

```
( c >= 'a' && c <= 'z' )
```

which is TRUE if c is within the range of characters 'a' through 'z'; that is, if c is a lowercase letter. The latter test is made by the expression

```
( c >= 'A' && c <= 'Z' )
```

which is TRUE if c is within the range of characters 'A' through 'Z'; that is, if c is an uppercase letter. These tests work on all computer systems that store characters inside the machine in a format known as ASCII format.1

1. It's better to use routines in the standard library called islower() and isupper() and avoid the internal representation issue entirely. To do that, you need to include the line #include <ctype.h> in your program. However, we've put this here for illustrative purposes only.

If the variable c is an alphabetic character, the first if test succeeds and the message It's an alphabetic character. is displayed. If the test fails, the else if clause is executed. This clause determines if the character is a digit. Note that this test compares the character c against the characters '0' and '9' and not the integers 0 and 9. This is because a character was read in from the terminal, and the characters '0' to '9' are not the same as the numbers 0–9. In fact, on a computer system that uses the ASCII format mentioned previously, the character '0' is actually represented internally as the number 48, the character '1' as the number 49, and so on.

If c is a digit character, the phrase It's a digit. is displayed. Otherwise, if c is not alphabetic and is not a digit, the final else clause is executed and displays the phrase “It's a special character.” Execution of the program is then complete.

You should note that even though scanf() is used here to read just a single