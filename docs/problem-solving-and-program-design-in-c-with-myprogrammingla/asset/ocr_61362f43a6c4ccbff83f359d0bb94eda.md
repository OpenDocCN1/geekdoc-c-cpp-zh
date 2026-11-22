| Placeholder | Variable Type | Function Use |
|---|---|---|
| %c | char | printf/scanf |
| %d | int | printf/scanf |
| %f | double | printf |
| %lf | double | scanf |

# EXAMPLE 2.3

If letter_1, letter_2, and letter_3 are type char variables and age is type int, the printf call
printf("Hi %c%c%c - your age is %d\n",
       letter_1, letter_2, letter_3, age);
displays a line such as
Hi EBK - your age is 35
The placeholders %c%c%c indicate the display position of the letters (E, B, and K) stored in the three char variables, and the placeholder %d indicates the position of the value of age (35).

**Syntax Display for printf Function Call**

SYNTAX: printf( format string, print list );
       printf( format string );

EXAMPLES: printf("I am %d years old, and my gpa is %f\n",
           age, gpa);
           printf("Enter the object mass in grams > ");

INTERPRETATION: The printf function displays the value of its format string after substituting in left-to-right order the values of the expressions in the print list for their placeholders in the format string and after replacing escape sequences such as \n by their meanings.

cursor - a moving place marker that indicates the text position on the screen where information will be displayed.

**More About \n** The cursor is a moving place marker that indicates the next position on the screen where information will be displayed. When executing a printf function call, the cursor is advanced to the start of the next line on the screen if the \n escape sequence is encountered in the format string.
We often end a printf format string with a \n (newline escape sequence) so that the call to printf produces a completed line of output. If no characters are