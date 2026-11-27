will usually yield a result of false. This is because most compilers do not check to see if a string literal has been encountered before, and will store the two strings at different memory addresses. The compiler will then compare the two different addresses, giving a value of false for the result.

# The strcmp Function

To properly compare C-strings, you should use the library function strcmp. This function takes two C-strings as parameters and returns an integer that indicates how the two strings compare to each other in its prototype.

```
int strcmp(const char *, const char *);
```

indicates that the function takes two C-strings as parameters (recall that char * is the type of C-string) and returns an integer result. The value of the result is set according to the following conditions:

+   - The result is zero if the two strings are equal
+   - on a character by character basis
+   - The result is negative if string1 comes before string2 in alphabetical order
+   - The result is positive if string1 comes after string2 in alphabetical order

Here is an example of the use of strcmp to determine if two strings are equal:

```
if (strcmp(string1, string2) == 0)
    cout << "The strings are equal";
else
    cout << "The strings are not equal";
```

Program 12.5, which incorrectly tested two C-strings with a relational operator, can be correctly rewritten with the strcmp function, as shown in Program 12.6.