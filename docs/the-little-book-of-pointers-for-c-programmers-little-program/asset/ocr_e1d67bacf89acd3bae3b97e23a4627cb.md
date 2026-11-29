# 2 - Addresses and Arrays

The address of an array is the same as the address of the first item in that array. Why is this important? In order to understand that, you need to be sure that you understand what an array actually is.

In many programming languages, arrays are treated as high-level structures: lists of elements that can be accessed using an index. In C, that definition isn’t good enough. To use arrays safely, you have to understand how arrays are actually stored in computer memory. And that all begins with the address of the array.

# Arrays

The address of the array is the same as the address of the first element in the array because that is the address where the array begins. The name of the array – that is the name you give to the array identifier – is also the address of the array. To explain this, let’s look at how strings are used in C.

# Strings

C does not have a dedicated string data type. In C, a string is just an array of characters. For convenience, C treats the null character ‘\0’ as the string terminator. When you declare a string like this, C automatically adds a null character at the end:

```
char str1[] = "Hello world";
```

Let’s see if we can find where this string is stored in memory. Here’s my program:

```
#include <stdio.h>

int main(int argc, char **argv) {
    char str1[] = "Hello world";
    printf("%s %c %d %d\n", str1, str1[0], &str1, &str1[0], str1);
    return 0;
}
```