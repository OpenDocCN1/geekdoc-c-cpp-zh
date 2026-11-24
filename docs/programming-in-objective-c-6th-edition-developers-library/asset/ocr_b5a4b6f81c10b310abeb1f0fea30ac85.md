```
Enter a single character:
&
It's a special character.
```

# Program 6.7 Output (Rerun)

```
Enter a single character:
8
It's a digit.
```

# Program 6.7 Output (Rerun)

```
Enter a single character:
B
It's an alphabetic character.
```

# Note

As shown in the program example, it's best to put a space before the %c in the scanf format string (as in " %c"). This causes scanf to "skip" over any so-called whitespace characters (for example, newlines, returns, tabs, line feeds) in the input. Omitting that space can cause scanf to read in a character that you don't expect. Although that might not be a problem in this example, it's good to keep this in mind when working on other examples in this chapter (including the exercises) whenever you want to read a single character.

The first test that is made after the character is read in determines whether the char variable c is an alphabetic character. This is done by testing whether the character is a lowercase letter or an uppercase letter. The former test is made by the following expression:

```
( c >= 'a' && c <= 'z' )
```

This expression is true if c is within the range of characters 'a' through 'z'; that is, if c is a lowercase letter. The latter test is made by this expression:

```
( c >= 'A' && c <= 'Z' )
```

This expression is true if c is within the range of characters 'A' through 'Z'; that is, if c is an uppercase letter. These tests work on computer systems that store characters inside the machine in a format known as ASCII.

If the variable c is an alphabetic character, the first if test succeeds and the message "It's an alphabetic character." is displayed. If the test fails, the else if clause is executed. This clause determines whether the character is a digit. Note that this test compares the character c against the characters '0' and '9' and not the integers 0 and 9. This is because a character was read in from the terminal, and the characters '0' to '9' are not the same as the numbers 0–9. In fact, in ASCII, the character '0' is actually represented internally as the number 48, the character '1' as the number 49, and so on.