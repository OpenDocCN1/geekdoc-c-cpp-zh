```
Enter a hex digit: B [Enter]
The decimal value for hex digit B is 11
```

```
Enter a hex digit: 8 [Enter]
The decimal value for hex digit 8 is 8
```

```
Enter a hex digit: T [Enter]
T is an invalid input
```

The program reads a hex digit as a character from the console (line 9) and obtains the upper-case letter for the character (line 11). If the character is between 'A' and 'F' (line 12), the corresponding decimal value is hexDigit - 'A' + 10 (line 14). Note that hexDigit - 'A' is 0 if hexDigit is 'A', hexDigit - 'A' is 1 if hexDigit is 'B', and so on. When two characters perform a numerical operation, the characters' ASCII codes are used in the computation.

The program invokes the isdigit(hexDigit) function to check if hexDigit is between '0' and '9' (line 18). If so, the corresponding decimal digit is the same as hexDigit (lines 20-21).

If hexDigit is not between 'A' and 'F' nor a digit character, the program displays an error message (line 25).

+   - 4.15 Which line in the code tests if the character is between '0' and '9'?
+   - 4.16 If the input is f, what is the value displayed?

# 4.8 The string Type

> A string is a sequence of characters.

The char type represents only one character. To represent a string of characters, use the data type called string. For example, the following code declares that message to be a string with the value Programming is fun.

```
string message = "Programming is fun";
```

The string type is not a primitive type. It is known as an object type. Here message represents a string object with contents Programming is fun.

Objects are defined using classes. string is a predefined class in the <string> header file. An object is also known as an instance of a class. Objects and classes will be thoroughly discussed in Chapter 9. For now, you need to know only how to create a string object, and how to use the simple functions in the string class, as shown in Table 4.7.

| Function | Description |
| :--- | :--- |
| length() | Returns the number of characters in this string. |
| size() | Same as length(). |
| at(index) | Returns the character at the specified index from this string. |