Assigning a value to a C-string variable is not as simple as it is for other kinds of variables. The following is illegal:

```
```cpp
char a_string[10];
a_string = "Hello";    <-- Illegal!
```
```

Although you can use the equal sign to assign a value to a C-string variable when the variable is declared, you cannot do it anywhere else in your program. Technically, a use of the equal sign in a declaration, as in

```
```cpp
char happy_string[7] = "DoBeDo";
```
```

is an initialization, not an assignment. If you want to assign a value to a C-string variable, you must do something else.

There is a number of different ways to assign a value to a C-string variable. The easiest way is to use the predefined function strcpy as shown:

```
```cpp
strcpy(a_string, "Hello");
```
```

This will set the value of a_string equal to "Hello". Unfortunately, this version of the function strcpy does not check to make sure the copying does not exceed the size of the string variable that is the first argument.

Many, but not all, versions of C++ also have a safer version of strcpy. This safer version is spelled strcpy (with an n). The function strncpy takes a third argument that gives the maximum number of characters to copy. For example:

```
```cpp
char another_string[10];
strncpy(another_string, a_string_variable, 9);
```
```

With this strncpy function, at most nine characters (leaving room for '\0') will be copied from the C-string array a_string_variable, no matter how long the string in a_string_variable may be.

You also cannot use the operator == in an expression to test whether two C strings are the same. (Things are actually much worse than that. You can use == with C strings, but it does not test for the C strings being equal. So if you use == to test two C strings for equality, you are likely to get incorrect results, but no error message!) To test whether two C strings are the same, you can use the predefined function strcmp. For example:

```
```cpp
if (strcmp(c_string1, c_string2))
    cout << "The strings are NOT the same.";
else
    cout << "The strings are the same.";
```
```

Note that the function strcmp works differently than you might guess. The comparison is true if the strings do not match. The function strcmp compares the characters in the C-string arguments a character at a time. If at any point the numeric encoding of the character from c_string1 is less than the numeric encoding of the corresponding character from c_string2, the testing stops,