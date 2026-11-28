
## Pointers to char

As we have seen, C-strings can be represented as string literals or as arrays of characters. Both of these methods allocate an array and then use the address of the array as a pointer to char to actually represent the string. The difference between the two is that in the first case, the array used to store the string is allocated implicitly by the compiler, whereas in the second, the array is explicitly allocated by the programmer.

The third method of representing a C-string uses a pointer to char to point to a C-string whose storage has already been allocated by one of the other two methods. Here are some examples of using C-strings in this way:

```cpp
char name[] = "John Q. Public";
char *p;
p = name;        // Point to an existing C-string
cout << p << endl; // Print
p = "Jane Doe";   // Point to another C-string
cout << p << endl; // Print
```

A major advantage in using a pointer variable to represent a C-string is the ability to make the pointer point to different C-strings.

Another way to use a pointer to a char as a C-string is to define the pointer and then set it to point to dynamically allocated storage returned by the new operator. This is illustrated in Program 12-3.

### Program 12-3

```cpp
// This program illustrates dynamic allocation
// of storage for C-strings.
#include <iostream>
using namespace std;

int main()
{
   const int NAME_LENGTH = 50; // Maximum length
   char *pname;                // Address of array

   // Allocate the array
   pname = new char[NAME_LENGTH];

   // Read a string
   cout << "Enter your name: ";
   cin.getline(pname, NAME_LENGTH);

   // Display the string
   cout << "Hello " << pname;
   return 0;
}
```

### Program Output with Example Input Shown in Bold

Enter your name: **George**[Enter]
Hello George

A common mistake when using pointers to char as C-strings is using the pointer when it does not point to a properly allocated C-string. For example, the code

```cpp
char *pname;
cout << "Enter your name: ";
cin >> pname;
```

is erroneous because the program tries to read a string into the memory location pointed to by pname, when pname has not been properly initialized.

## 12.2 Library Functions for Working with C-Strings

CONCEPT: The C++ library provides many functions for working with C-strings.

The C++ library provides many functions that can be used to work with C-strings. There are functions for determining the length of a string, for concatenating two strings, for comparing two strings, and for searching for the occurrence of one string within another. You must include the cstring header file to use these functions.

### The strlen Function

The strlen function is passed a C-string as its argument and returns the length of the string. This is the number of characters up to, but not including, the null terminator. For example, in the code segment

```cpp
char str[] = "Hello";
int length = strlen(str);
```

the variable length will have the number 5 stored in it.

The length of a string should not be confused with the size of the array holding it. Remember, the only information passed to strlen is the beginning of the C-string. It doesn't know where the array ends, so it looks for the null terminator to indicate the end of the string.

### Passing C-String Arguments

Because C-strings are pointers to char, C-string handling functions take parameters that are arrays of char, or equivalently, pointers to char. The C-string can be passed to the function in any one of the three forms that a C-string can take:

- A string literal
- The name of an array that stores the C-string
- A pointer variable holding the address of the C-string

### The strcat Function

Another example of a C-string handling function is strcat. The strcat function takes two strings as parameters and concatenates them, returning a single string that consists of all the characters of the first string followed by the characters of the second string. Here is an example of its use:

```cpp
const int SIZE = 13;
char string1[SIZE] = "Hello ";
char string2[] = "World!";
cout << string1 << endl;
cout << string2 << endl;
strcat(string1, string2);
cout << string1 << endl;
```

These statements will produce the following output:

```
Hello
World!
Hello World!
```

The strcat function copies the contents of string2 to the end of string1. In this example, string1 contains the string “Hello ” before the call to strcat. After the call, it contains the string “Hello World!”. Figure 12-2 shows the contents of both arrays before and after the function call.

### Figure 12-2

Before the call to strcat (string1, string2) :

string1

| H | e | l | l | o |   | \0 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|---|---|---|---|

string2

| W | o | r | l | d | ! | \0 |
|---|---|---|---|---|---|---|

After the call to strcat (string1, string2) :

string1

| H | e | l | l | o |   | W | o | r | l | d | ! | \0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|

string2

| W | o | r | l | d | ! | \0 |
|---|---|---|---|---|---|---|

Notice the last character in string1 (before the null terminator) is a space. The strcat function doesn’t insert a space, so it’s the programmer’s responsibility to make sure one is already there, if needed. It’s also the programmer’s responsibility to make sure the array holding string1 is large enough to hold string1 plus string2 plus a null terminator. Here is a program segment that uses the sizeof operator to test an array’s size before strcat is called:

```cpp
if (sizeof(string1) >= (strlen(string1) + strlen(string2) + 1))
    strcat(string1, string2);
else
    cout << "String1 is not large enough for both strings.\n";
```

> **WARNING!** If the array holding the first string isn’t large enough to hold both strings, strcat will overflow the boundaries of the array.

### The strcpy Function

Recall from Chapter 8 that one array cannot be assigned to another with the = operator. Each individual element must be assigned, usually inside a loop. The strcpy function, which you have already encountered in Chapter 3, can be used to copy one string to another. Here is an example of its use:

```cpp
const int SIZE = 20;
char name[SIZE];
strcpy(name, "Albert Einstein");
```

The strcpy function's arguments are both C-strings. The second C-string is copied to the address specified by the first C-string argument.

If anything is already stored in the location referenced by the first argument, it is overwritten, as shown in the following program segment:

```cpp
char string1[] = "Hello ";
cout << string1 << endl;
strcpy(string1, "World!");
cout << string1;
```

Here is the output:

```
Hello
World!
```

> WARNING! Being true to C++'s nature, strcpy performs no bounds checking. The array specified by the first argument will be overflowed if it isn't large enough to hold the string specified by the second argument.

### Comparing C-Strings

The assignment and relational operators work with the C++ string class because they have been overloaded to work with that class. However, just as the assignment operator cannot be used to assign to C-strings, the relational operators <=, <, >, >=, !=, and == cannot be used to compare C-strings. This is because when used with C-strings, these operators compare the addresses at which the C-strings are stored instead of comparing the actual sequence of characters that comprise the C-strings. Program 12-4 shows the incorrect result of trying to compare C-strings using the equality operator.

### Program 12-4

```cpp
1 // This program illustrates that you cannot compare
2 // C-strings with relational operators. Although it
3 // appears to test the strings for equality, that is
4 // not what happens.
5 #include <iostream>
6 using namespace std;
7
int main()
{
    // Two arrays for holding two strings
    const int LENGTH = 40;
    char firstString[LENGTH], secondString[LENGTH];
    // Read two strings
    cout << "Enter a string: ";
    cin.getline(firstString, LENGTH);
    cout << "Enter another string: ";
    cin.getline(secondString, LENGTH);
    // Attempt to compare the two strings using ==
    if (firstString == secondString)
        cout << "You entered the same string twice.\n";
    else
        cout << "The strings are not the same.\n";
    return 0;
}
```

**Program Output with Example Input Shown in Bold**
Enter a string: **Alfonso[Enter]**
Enter another string: **Alfonso[Enter]**
The strings are not the same.

Although two identical strings may be entered, Program 12-4 will always report that they are not equal. This is because the expression

firstString == secondString

used in the if statement compares the memory addresses of the two arrays instead of comparing the strings of characters stored at those addresses. Because these addresses are different, the comparison yields a result of false. In fact, in C++, even the comparison

"abc" == "abc"

will usually yield a result of false. This is because most compilers do not check to see if a string literal has been encountered before and will store the two strings at different memory addresses. The compiler will then compare the two different addresses, giving a value of false for the result.

### The strcmp Function

To properly compare C-strings, you should use the library function strcmp. This function takes two C-strings as parameters and returns an integer that indicates how the two strings compare to each other. Its prototype,

```cpp
int strcmp(char *string1, char *string2);
```
