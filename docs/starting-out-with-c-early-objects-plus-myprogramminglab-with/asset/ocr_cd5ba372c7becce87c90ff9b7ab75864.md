# The strcpy Function

Recall from Chapter 8 that one array cannot be assigned to another with the = operator. Each individual element must be assigned, usually inside a loop. The strcpy function, which you have already encountered in Chapter 3, can be used to copy one string to another. Here is an example of its use:

```
```cpp
const int SIZE = 20;
char name[SIZE];
strcpy(name, "Albert Einstein");
```
```

The strcpy function's arguments are both C-strings. The second C-string is copied to the address specified by the first C-string argument.

If anything is already stored in the location referenced by the first argument, it is overwritten, as shown in the following program segment:

```
```cpp
char string1[] = "Hello ";
cout << string1 << endl;
strcpy(string1, "World!");
cout << string1;
```
```

Here is the output:

```
```
Hello
World!
```
```

> **WARNING!** Being true to C++'s nature, strcpy performs no bounds checking. The array specified by the first argument will be overflowed if it isn't large enough to hold the string specified by the second argument.

# Comparing C-Strings

The assignment and relational operators work with the C++ string class because they have been overloaded to work with that class. However, just as the assignment operator cannot be used to assign to C-strings, the relational operators <, <=, >, >=, ==, and != cannot be used to compare C-strings. This is because when used with C-strings, these operators compare the addresses at which the C-strings are stored instead of comparing the actual sequence of characters that comprise the C-strings. Program 12-4 shows the incorrect result of trying to compare C-strings using the equality operator.

# Program 12-4

```
```cpp
1 // This program illustrates that you cannot compare
2 // C-strings with relational operators. Although it
3 // appears to test the strings for equality, that is
4 // not what happens.
5 #include <iostream>
6 using namespace std;
```
```