subtracting '0' from '4'. Multiplying result by 10 produces 20, which is added to the value of intValue, producing 24 as the value stored in result.

The third time through the loop, intValue is equal to '5' - '0', or 5, which is added into the value of result multiplied by 10 (240). Thus, the value 245 is the value of result after the loop has been executed for the third time.

Upon encountering the terminating null character, the for loop is exited and the value of result, 245, is returned to the calling routine.

The strToInt() function could be improved in two ways. First, it doesn't handle negative numbers. Second, it doesn't let you know whether the string contained any valid digit characters at all. For example, strToInt("xxx") returns 0. These improvements are left as an exercise.

This discussion concludes this chapter on character strings. As you can see, C provides capabilities that enable character strings to be efficiently and easily manipulated. The library actually contains a wide variety of library functions for performing operations on strings. For example, it offers the function strlen() to calculate the length of a character string; strcmp() to compare two strings; strcat() to concatenate two strings; strcpy() to copy one string to another; atoi() to convert a string to an integer; and isupper(), islower(), isalpha(), and isdigit() to test whether a character is uppercase, lowercase, alphabetic, or a digit. A good exercise is to rewrite the examples from this chapter to make use of these routines. Consult Appendix B, “The Standard C Library,” which lists many of the functions available from the library.

# Exercises

+   1. Type in and run the 11 programs presented in this chapter. Compare the output produced by each program with the output presented after each program in the text.

+   2. Why could you have replaced the while statement of the equalStrings() function of Program 9.4 with the statement
+   Click here to view code image
+   while ( s1[i] == s2[i] && s1[i] != '\0' )
+   to achieve the same results?

+   3. The countWords() function from Programs 9.7 and 9.8 incorrectly counts a word that contains an apostrophe as two separate words. Modify this function to correctly handle this situation. Also, extend the function to count a sequence of positive or negative numbers, including any embedded commas and periods, as a single word.