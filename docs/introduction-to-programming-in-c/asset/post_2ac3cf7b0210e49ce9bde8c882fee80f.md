
## Student Exercises

- 1. Write a program to demonstrate the different results that can be obtained from evaluating each of these four expressions: 2*++i, 2*(i+j), 2+i*j and (2+i)*j, using different values of the integer variables i and j.

- 2. Write another program to demonstrate the different results that can be obtained from evaluating each of these four expressions: ++i * ++j, i++ * j++, i++ * ++j, and i++ * j++, using different values of the integer variables i and j.

- 3. Write another program to demonstrate the different results that can be obtained from evaluating each of these four expressions: ++i + ++j, i++ + j++, i++ + ++j, and i++ + j++, using different values of the integer variables i and j.

## Chapter 9

## Defining and Using Functions

Functions are individual programmed units in which specific algorithms are defined as units of programmed code. On the one hand, we can call functions, as defined in the system libraries. Otherwise, we can write our own functions, which our programs can then call. This chapter discusses several aspects of functions in three general areas. First, we will discuss those functions that are already programmed for the C++ software, and which are resident in the C++ system libraries. We will discuss how to access and call some of the system library functions. Second, we will discuss how to write our own C++ functions and how to call them from other functions. This area includes additional features, such as overloaded functions, functions with optional parameters, and template functions. Third, we will discuss recursive functions, which are functions that call themselves either directly or indirectly. When a recursive function calls itself, we might suspect that the calling process could go on indefinitely. However, all recursive functions are required to have a “base case,” which determines whether or not the function terminates its execution and retraces its way through its multiple levels of calls.

### 9.1 Using Calls to Functions in the C++ Libraries

Many programmed declarations and procedures are used so frequently that they are written into functions, and those functions are compiled into libraries that can be accessed by other programs. We have already used several of these libraries, such as iostream, iomanip, and cstdlib. In this section, we will look briefly at several of the other libraries that have been established for C++. The first library is cstring, which contains many declarations and procedures that implement the string capabilities discussed in Chapter 6, “Character Data—Variable Types Char and Char*.” After that, we will consider other libraries, such as climits, cstdint, and cmath.

This section also looks at obsolete libraries of the .h type. One of these libraries, stdio.h, has been grandfathered into C++ from the C language. Others, such as iostream.h and iomanip.h, are the C++ precursors to the iostream and iomanip libraries. There are some serious compatibility issues, between the older and newer libraries, and these issues will be discussed below.

### 9.1.1 Calls to Functions in the <cstring> Library

One of the original and most useful libraries that was defined for the C language, the <string.h> library has been propagated into the C++ language as the <cstring> library. This library contains a number of useful functions that can be called in order to process existing strings. All of the functions available in this library can be found in the language standard for C++. Usages of several of these functions, namely, strlen(), strcmp(), strcpy(), strcat() and strncpy(), are illustrated below using character arrays as containers for null-terminated strings.

The function strlen() finds the length of a null-terminated string, i.e., the count of the number of characters in the string, not including the null-terminator character. The function strcmp() compares two strings and returns an integer value that is zero if the two strings are equal and nonzero if they are not. The function strcpy() copies an entire string from one container to another. The function strcat() removes the null-terminator from a string and appends another null-terminated string to it. The function strncpy() copies a specified number of characters to a receiving area and places a null-terminator following the last one. If the receiving area is not of sufficient length, strcpy(), strcat(), and strncpy() will overwrite data areas and areas of program code that are placed subsequent to the end of the receiving area. So in situations where this risk exists, the programmer should make a call in advance to strlen() to find and test the lengths of input strings to these operations. If the call to strlen() reveals that the target string does not contain sufficient memory, the program should use the new operator to allocate new Heap memory in which to construct a new string.

The following example uses strlen() to find the length of a string, given the pointer to the string as its input parameter. An integer value is returned, giving the length in bytes of the string, not including its null-terminator.

```
#include <iostream>
using namespace std;
#include <cstring>
int main() { int len;
char a[10] = "abcde";
len = strlen(a);
cout << "String a contains " << len << " characters." << endl;
return 0;
}
```

In this example, the displayed result will be

String a contains 5 characters.

You will observe that the total length of the array is ten characters. However, the initialization of the array as specified in the quoted literal is only five characters in length. When the compiler completes this initialization, the five characters are moved into the first five positions of the array, and a null-terminator character is moved into the sixth position. The remaining positions are not filled.

The following example uses **strcmp()** to compare two strings. The input parameters to the function call are the pointers to the two strings to be compared. The strings will be compared character-by-character until a pair of unlike characters is found or until both strings are exhausted. The return (or output) value from the function is an integer, which can be tested against zero. The strings are identical if the value returned is zero. Otherwise, the strings are not identical.

```
#include <iostream>
using namespace std;
#include <cstring>
int main() {
    char a[] = "abcde ";
    char b[] = "bcde ";
    if (!strcmp(a+1, b))
        cout << "Strings are equal ";
    else
        cout << "Strings are not equal ";
    cout << endl;
    return 0;
}
```

In this example, the displayed result will be

Strings are equal

This is because the comparison starts at the second position of the string a and the first position of the string b. A visual comparison shows that the string bcde is being compared in both operands.

In the following example, the function **strcpy()** will be used to make a copy of a string into an array. The input parameters to the function call are the pointer to the output string, followed by the pointer to the input string. The **strcpy()** function is of type **pointer to** char, but the sample program below will ignore the return value. Note that the address variable b is the subject of the << operator, which is to its left in the output statement of the small program below. You will observe that when a constant or variable providing a pointer to a string is provided as the subject of the << operator, such as << b below, the << operator displays at the user's terminal the string being pointed to.

```
#include <iostream>
using namespace std;
#include <cstring>
int main ( )
{
    char a[] = "abcde";
    char b[10];
    strcpy(b, a);
    cout << "String b contains " << b << endl;
    return 0;
}
```

In this example, the displayed result will be

String b contains abcde

In the following example, the function strcat() will be used to append a copy of a string to another string in an array container. The input parameters to the function call are the pointer to the output string, followed by the pointer to the input string. Note that the array character array a has sufficient elements declared to contain the entire concatenated string, including its null-terminator. This function is also of type pointer to char, but the sample program below will ignore the return value.

```
#include <iostream>
using namespace std;
#include <cstring>
int main ( )
{
    char a[10] = "abcde";
    char b[] = "fghi";
    strcat(a, b);
```
