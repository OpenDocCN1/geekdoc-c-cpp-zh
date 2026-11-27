# # CHAPTER 10
# Characters, C-Strings, and More About the string Class

| 10.1 Character Testing | 10.6 Focus on Software Engineering: Writing Your Own C-String-Handling Functions |
| 10.2 Character Case Conversion | 10.7 Move About the C++ string Class |
| 10.3 C-Strings | 10.8 Focus on Problem Solving and Program Design: A Case Study |
| 10.4 Library Functions for Working with C-Strings | |
| 10.5 C-String/Numeric Conversion Functions | |

# ## 10.1 Character Testing

**CONCEPT:** The C++ library provides several functions for testing characters. To use these functions you must include the cctype header file.

The C++ library provides several functions that allow you to test the value of a character. These functions test a single char argument and return either true or false.* For example, the following program segment uses the isupper function to determine whether the character passed as an argument is an uppercase letter. If it is, the function returns true. Otherwise, it returns false.

```
char letter = 'a';
if (isupper(letter))
    cout << "Letter is uppercase.\n";
else
    cout << "Letter is lowercase.\n";
```

* These functions actually return an int value. The return value is nonzero to indicate true, or zero to indicate false.