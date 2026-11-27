
After this code executes, the name array will be created with 8 elements, initialized with the characters 'J', 'a', 'v', 'a', ' ', 'm', 'i', 'l', 'n', 'e', 'e', and '\0'.

C-string input can be performed by the cin object. For example, the following code allows the user to enter a string (with no whitespace characters) into the name array:

```
const int SIZE = 21;
char name[SIZE];
cin >> name;
```

Recall from Chapter 7 that an array name with no brackets and no subscript is converted into the beginning address of the array. In the previous statement, name indicates the address in memory where the string is to be stored. Of course, cin has no way of knowing that name has 21 elements. If the user enters a string of 30 characters, cin will write past the end of the array. This can be prevented by using cin's getline member function. Assume the following array has been defined in a program:

```
const int SIZE = 80;
char line[SIZE];
```

The following statement uses cin's getline member function to get a line of input (including whitespace characters) and store it in the line array:

```
cin.getline(line, SIZE);
```

The first argument tells getline where to store the string input. This statement indicates the starting address of the line array as the storage location for the string. The second argument indicates the maximum length of the string, including the null terminator. In this example, the SIZE constant is equal to 80, so cin will read 79 characters, or until the user presses the [Enter] key, whichever comes first. cin will automatically append the null terminator to the end of the string.

Once a string is stored in an array, it can be processed using standard subscript notation. For example, Program 10-5 displays a string stored in an array. It uses a loop to display each character in the array until the null terminator is encountered.

### Program 10-5

```
// This program displays a string stored in a char array.
#include <iostream>
using namespace std;

int main()
{
   const int SIZE = 80; // Array size
   char line[SIZE]; // To hold a line of input
   int count = 0; // Loop counter variable
   
   // Get a line of input.
   cout << "Enter a sentence of no more than "
        << "(" << SIZE - 1) << " characters: \n";
   cin.getline(line, SIZE);
```

### Program 10-5 (continued)

```
16 // Display the input one character at a time.
17 cout << "The sentence you entered is: \n";
18 while (line[count] != '\0')
19 {
20 cout << line[count];
21 count++;
22 }
23 return 0;
24 }
```

### Program Output with Example Input Shown in Bold

Enter a sentence of no more than 79 characters:
C++ is challenging but fun! [Enter]
The sentence you entered is:
C++ is challenging but fun!

## 10.4 Library Functions for Working with C-Strings

CONCEPT: The C++ library has numerous functions for handling C-strings. These functions perform various tests and manipulations, and require that the cstring header file be included.

### The strlen Function

Because C-strings are stored in arrays, working with them is quite different than working with string objects. Fortunately, the C++ library provides many functions for manipulating and testing C-strings. These functions all require the cstring header file to be included, as shown here:

```
#include <cstring>
```

For instance, the following code segment uses the strlen function to determine the length of the string stored in the name array:

```
char name[] = "Thomas Edison";
int length;
length = strlen(name);
```

The strlen function accepts a pointer to a C-string as its argument. It returns the length of the string, which is the number of characters up to, but not including, the null terminator. As a result, the variable length will have the number 13 stored in it. The length of a string isn't to be confused with the size of the array holding it. Remember, the only information being passed to strlen is the beginning address of a C-string. It doesn't know where the array ends, so it looks for the null terminator to indicate the end of the string.

When using a C-string handling function, you must pass one or more C-strings as arguments. This means passing the address of the C-string, which may be accomplished by using any of the following as arguments:

- The name of the array holding the C-string
- A pointer variable that holds the address of the C-string
- A literal string

Anytime a literal string is used as an argument to a function, the address of the literal string is passed. Here is an example of the strlen function being used with such an argument:

```
length = strlen("Thomas Edison");
```

### The strcat Function

The strcat function accepts two pointers to C-strings as its arguments. The function concatenates, or appends one string to another. The following code shows an example of its use:

```
const int SIZE = 13;
char string1[SIZE] = "Hello ";
char string2[] = "World!";

cout << string1 << endl;
cout << string2 << endl;
strcat(string1, string2);
cout << string1 << endl;
```

These statements will cause the following output:

Hello
World!
Hello World!

The strcat function copies the contents of string2 to the end of string1. In this example, string1 contains the string "Hello " before the call to strcat. After the call, it contains the string "Hello World!". Figure 10-2 shows the contents of both arrays before and after the function call.

### Figure 10-2

![](img/cb50af9c16179642c9b2f83307a76847_580_0.png)

Notice the last character in string1 (before the null terminator) is a space. The strcat function doesn't insert a space, so it's the programmer's responsibility to make sure one is already there, if needed. It's also the programmer's responsibility to make sure the array holding string1 is large enough to hold string1 plus string2 plus a null terminator.

Here is a program segment that uses the sizeof operator to test an array's size before strcat is called:

```
if (sizeof(str1) >= (strlen(string1) + strlen(string2) + 1))
    strcpy(str1, string2);
else
    cout << "String1 is not large enough for both strings.\n";
```

> WARNING! If the array holding the first string isn't large enough to hold both strings, strcpy will overflow the boundaries of the array.

### The strcpy Function

Recall from Chapter 7 that one array cannot be assigned to another with the = operator. Each individual element must be assigned, usually inside a loop. The strcpy function can be used to copy one string to another. Here is an example of its use:

```
const int SIZE = 13;
char name[SIZE];
strcpy(name, "Albert Einstein");
```

The strcpy function's two arguments are C-string addresses. The contents of the second argument are copied to the memory location specified by the first argument, including the null terminator. (The first argument usually references an array.) In this example, the strcpy function will copy the string "Albert Einstein" to the name array.

If anything is already stored in the location referenced by the first argument, it is overwritten, as shown in the following program segment:

```
const int SIZE = 10;
char string1[SIZE] = "Hello", string2[SIZE] = "World!";
cout << string1 << endl;
cout << string2 << endl;
strcpy(string1, string2);
cout << string1 << endl;
cout << string2 << endl;
```

Here is the output:

```
Hello
World!
World!
World!
```

> WARNING! Being true to C++'s nature, strcpy performs no bounds checking. The array specified by the first argument will be overflowed if it isn't large enough to hold the string specified by the second argument.

### The strncat and strncpy Functions

Because the strcat and strcpy functions can potentially overwrite the bounds of an array, they make it possible to write unsafe code. As an alternative, you should use strncat and strncpy whenever possible.

The strncat function works like strcat, except it takes a third argument specifying the maximum number of characters from the second string to append to the first. Here is an example call to strncat:

```
strncat(string1, string2, 10);
```

When this statement executes, strncat will append no more than 10 characters from string2 to string1. The following code shows an example of calculating the maximum number of characters that can be appended to an array:

```
1 int maxChars;
2 const int SIZE_1 = 17;
3 const int SIZE_2 = 18;
4
5 char string1[SIZE_1] = "Welcome ";
6 char string2[SIZE_2] = "to North Carolina";
7
8 cout << string1 << endl;
9 cout << string2 << endl;
10 maxChars = sizeof(string1) - (strlen(string1) + 1);
11 strncat(string1, string2, maxChars);
12 cout << string1 << endl;
```

The statement in line 10 calculates the number of empty elements in string1. It does this by subtracting the length of the string stored in the array plus 1 for the null terminator. This will cause the following output:

```
Welcome
to North Carolina
Welcome to North
```

The strncpy function allows you to copy a specified number of characters from a string to a destination. Calling strncpy is similar to calling strcpy, except you pass a third argument specifying the maximum number of characters to copy from the second string to the first. Here is an example call to strncpy:

```
strncpy(string1, string2, 5);
```

When this statement executes, strncpy will copy no more than five characters from string2 to string1. However, if the specified number of characters is less than or equal to the length of string2, a null terminator is not appended to string1. If the specified number of characters is greater than the length of string2, then string1 is padded with null terminators, up to the specified number of characters. The following code shows an example using the strncpy function.

```
1 int maxChars;
2 const int SIZE = 11;
3
4 char string1[SIZE];
5 char string2[] = "I love C++ programming!";
6
```
