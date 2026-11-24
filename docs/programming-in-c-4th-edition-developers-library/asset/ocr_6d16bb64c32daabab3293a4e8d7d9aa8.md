character string. In the escape character '\nnn', nnn is a one- to three-digit octal number. In the escape character '\xnn', nn is a hexadecimal number. These numbers represent the internal code of the character. This enables characters that might not be directly available from the keyboard to be coded into a character string. For example, to include an ASCII escape character, which has the value octal 33, you could include the sequence \033 or \x1b inside your string.

The null character '\0' is a special case of the escape character sequence described in the preceding paragraph. It represents the character that has a value of 0. In fact, because the value of the null character is 0, this knowledge is frequently used by programmers in tests and loops dealing with variable-length character strings. For example, the loop to count the length of a character string in the function stringLength() from Program 9.2 can also be equivalently coded as follows:

```
while ( string[count] )
++count;
```

The value of string[count] is nonzero until the null character is reached, at which point the while loop is exited.

It should once again be pointed out that these escape characters are only considered a single character inside a string. So, the character string "\033\"Hello\"\n" actually consists of nine characters (not counting the terminating null): the character '\033', the double quotation character '"', the five characters in the word Hello, the double quotation character once again, and the newline character. Try passing the preceding character string to the stringLength() function to verify that nine is indeed the number of characters in the string (again, excluding the terminating null).

A universal character name is formed by the characters \u followed by four hexadecimal numbers or the characters \U followed by eight hexadecimal numbers. It is used for specifying characters from extended character sets; that is, character sets that require more than the standard eight bits for internal representation. The universal character name escape sequence can be used to form identifier names from extended character sets, as well as to specify 16-bit and 32-bit characters inside wide character string and character string constants. For more information, refer to Appendix A.

# More on Constant Strings

If you place a backslash character at the very end of the line and follow it immediately by a carriage return, it tells the C compiler to ignore the end of the line. This line continuation technique is used primarily for continuing long constant character strings onto the next line and, as you see in Chapter 12, “The Preprocessor,” for continuing a macro definition onto the next line.