Character variables and constants are frequently used in relational and arithmetic expressions. To properly use characters in such situations, it is necessary for you to understand how they are handled by the C compiler.

Whenever a character constant or variable is used in an expression in C, it is automatically converted to, and subsequently treated as, an integer value.

In Chapter 5, “Making Decisions,” you saw how the expression

```
c >= 'a' && c <= 'z'
```

could be used to determine if the character variable c contained a lowercase letter. As mentioned there, such an expression could be used on systems that used an ASCII character representation because the lowercase letters are represented sequentially in ASCII, with no other characters in-between. The first part of the preceding expression, which compares the value of c against the value of the character constant 'a', is actually comparing the value of c against the internal representation of the character 'a'. In ASCII, the character 'a' has the value 97, the character 'b' has the value 98, and so on. Therefore, the expression c >= 'a' is TRUE (nonzero) for any lowercase character contained in c because it has a value that is greater than or equal to 97. However, because there are characters other than the lowercase letters whose ASCII values are greater than 97 (such as the open and close braces), the test must be bounded on the other end to ensure that the result of the expression is TRUE for lowercase characters only. For this reason, c is compared against the character 'z', which, in ASCII, has the value 122.

Because comparing the value of c against the characters 'a' and 'z' in the preceding expression actually compares c to the numerical representations of 'a' and 'z', the expression

```
c >= 97 && c <= 122
```

could be equivalently used to determine if c is a lowercase letter. The first expression is preferred, however, because it does not require the knowledge of the specific numerical values of the characters 'a' and 'z', and because its intentions are less obscure.

The printf() call

```
printf ("%i\n", c);
```

can be used to print out the value that is used to internally represent the character stored inside c. If your system uses ASCII, the statement

```
printf ("%i\n", 'a');
```

displays 97, for example.

Try to predict what the following two statements would produce: