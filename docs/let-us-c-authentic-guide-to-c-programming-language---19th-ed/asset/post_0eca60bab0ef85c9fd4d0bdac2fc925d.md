
- int *p[4]; - p is an array of 4 integer pointers. Size of p = 16 bytes

- int (*p)[4]; - p is a pointer to an array of 4 integers. Size of p = 4 bytes

- Typical applications of 2-D arrays:
  All matrix and determinant operations

- Applications of 2-D arrays in games:
  Chess, Ludo, Snakes and Ladders, Brainvita, most other board games

- 3-D array is a collection of several 2-D arrays

- Size of a 3-D array is sum of sizes of all its elements

- Following expressions are referring to the element in the 1st row, 3rd column of the 2nd 2-D array:

```c
a[2][1][3]
*(a[2][1] + 3)
*(*(a[2] + 1) + 3)
*(*(*(a + 2) + 1) + 3)
```

- For a 3-D array:

a, *a, **a, will give address
***a will give the integer at a[0][0][0]

## 15 Strings

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_270_0.png)

> "Puppeting on strings..."

The way an integer array is a collection of several integers, a character array is a collection of several characters. Well, almost. The 0 that is present at the end of a character array makes it different. What is the importance of this 0, why it matters and what convenience it provides? Well, this chapter has all these answers and more...

## Contents

- What are Strings
- More about Strings
- Pointers and Strings
- Standard Library String Functions
  - strlen()
  - strcpy()
  - strcat()
  - strcmp()
- Programs
- Exercises
- KanNotes

In the last chapter, we learn how to define arrays of various sizes and dimensions, how to initialize them, how to pass them to a function, etc. With this knowledge under our belt, we are ready to handle strings, which are, simply put, a special kind of array.

## What are Strings?

The way a group of integers can be stored in an integer array, similarly a group of characters can be stored in a character array. A string is a 1-D array of characters terminated by a '\0'. For example,

```c
char name[] = { 'H', 'A', 'E', 'S', 'L', 'E', 'R', '\0' };
```

'\0' is called null character. Note that '\0' and '0' are not same. ASCII value of '\0' is 0, whereas ASCII value of '0' is 48. Figure 15.1 shows the way a string is stored in memory. Note that the elements of the string are stored in contiguous memory locations.

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_272_0.png)

Figure 15.1 String in memory.

The terminating null ('\0') is important, because it is the only way the functions that work with a string can know where the string ends. In fact, a string not terminated by a '\0' is not really a string, but merely a collection of characters.

C concedes the fact that you would use strings very often and hence provides a shortcut for initializing strings. For example, the string used above can also be initialized as,

```c
char name[] = "HAESLER";
```

Note that, in this declaration, '\0' is not necessary. C inserts the null character automatically.

## More about Strings

We can use the '\0' present at the end of a string to our advantage while accessing its elements as shown below:

```c
/* Program to demonstrate printing of a string */
#include <stdio.h>
int main()
{
    char name[] = "Klinsman";
    int i = 0;
    while (name[i] != '\0')
    {
        printf("%c", name[i]);
        i++;
    }
    printf("\n");
    return 0;
}
```

And here is the output...

Klinsman

No big deal. We have initialized a string and then printed its elements in a while loop. But instead of changing i from 0 to 7 in the while loop, we printed characters in the string till we did not encounter '\0'.

Here is another version of the same program; this one uses a pointer to access the array elements.

```c
#include <stdio.h>
int main()
{
    char name[] = "Klinsman";
    char *ptr;
    ptr = name; /* store base address of string */
    while (*ptr != '\0')
    {
        printf("%c", *ptr);
        ptr++;
    }
    printf("\n");
    return 0;
}
```

As with an integer array, by mentioning the name of the array, we get the base address (address of the zeroth element) of the array. This base address is stored in the variable `ptr`. Once the base address is obtained in `ptr`, `*ptr` would yield the value at this address, which gets printed promptly through,

```c
printf("%c", *ptr);
```

Then, `ptr` is incremented to point to the next character in the string. This derives from two facts—array elements are stored in contiguous memory locations and on incrementing a pointer, it points to the immediately next location of its type. This process is carried out until `ptr` points to the last character in the string, that is, '\0'.

In fact, the character array elements can be accessed exactly in the same way as the elements of an integer array. Thus, all the following expressions refer to the same element:

```c
name[i]
*(name + i)
*(i + name)
i[name]
```

Even though there are so many ways (as shown above) to refer to the elements of a character array, rarely is any one of them used. This is because `printf()` function has got a sweet and simple way of doing it, as shown below. Note that `printf()` doesn't print the '\0'.

```c
char name[] = "Klinsman";
printf("%s", name);
```

The %s used in `printf()` is a format specifier for printing a string. The same specification can be used to receive a string from the keyboard, as shown below.

```c
char name[25];
printf("Enter your name ");
scanf("%s", name);
```

While entering the string using `scanf()`, we must be cautious about two things:

- (a) The length of the string should not exceed the dimension of the character array. This is because the C compiler doesn't perform bounds checking on arrays. Hence, if you carelessly exceed the bounds, there is a danger of overwriting something important.

- (b) **scanf()** is not capable of receiving multi-word strings. Therefore, if we receive names such as ‘Debashish Roy’ in a string only ‘Debashish’ would get stored in it.

If we are prepared to take the trouble, we can make **scanf()** accept multi-word strings by writing it in this manner:

```c
char name[25];
printf("Enter your full name ");
scanf(" %[^\n]s", name);
```

Here, **[^\n]** indicates that **scanf()** will keep receiving characters into **name[]** until **\n** is encountered. Though workable, this is not the best of the ways to call a function. You would agree.

The way to get around this limitation is by using the function **gets()**. The usage of functions **gets()** and its counterpart **puts()** is shown below.

```c
#include <stdio.h>
int main()
{
    char name[25];
    printf("Enter your full name. ");
    gets(name);
    puts("Hello");
    puts(name);
    return 0;
}
```

And here is the output...

```
Enter your full name: Debashish Roy
Hello!
Debashish Roy
```

The program and the output are self-explanatory except for the fact that, **puts()** can display only one string at a time (hence the use of two **puts()** in the program above). Also, on displaying a string, unlike **printf()**, **puts()** places the cursor on the next line. Though **gets()** is capable of receiving only one string at a time, the plus point with gets() is that it can receive a multi-word string. However, there is a pitfall in using gets(). This is discussed in Chapter 18, along with a solution to overcome it.

## Pointers and Strings

Suppose we wish to store “Hello”. We may either store it in a string or we may ask the C compiler to store it at some location in memory and assign the address of the string to a char pointer. This is shown below.

```c
char str1[] = "Hello", str2[20] = "Hi";
char *p = "Hello", *s = "Hi";
```

There is a subtle difference in usage of these two forms.

Here str1 acts as a constant pointer to a string, whereas, p acts as a pointer to a constant string. As a result, observe which operations are permitted on them, and which are not:

```c
str1 = "Adieu";        /* error, constant pointer cannot change */
str1[2] = '2';         /* error, constant pointer cannot change */
str1++;                /* error, constant pointer cannot change */
*str1 = 'Z';           /* works, because string is not constant */
p = "Adieu";           /* works, because pointer is not constant */
p = s;                 /* works, because pointer is not constant */
p++;                   /* works, because pointer is not constant */
*p = 'M';              /* error, because string is constant */
```

The keyword const can also be used in context of variables of type int, float, etc. as shown below:

```c
const float pi = 3.14;
```

## Standard Library String Functions

With every C compiler, a large set of useful string handling library functions are provided. Figure 15.2 lists the more commonly used string functions along with their purpose.
