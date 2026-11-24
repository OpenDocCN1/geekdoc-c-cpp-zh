
argument, the array name is written with a pair of empty square brackets. The size of the array is not specified within the formal argument declaration.

## Program 7.2

The following program illustrates the passing of an array from the main to a function. This program is used to find the average of n floating point numbers.

```c
#include<stdio.h>
main()
{
int n, i;
float avg;
float list[100];
float average(int, float[]); /* function prototype */
printf("How many numbers:");
scanf("%d", &n);
printf(" Enter the numbers:");
for(i=1;i<=n;i++)
scanf("%f", &list[i]);
avg=average(n, list); /* Here list and n are actual arguments */
printf("Average=%f\n", avg);
}

float average(int a, float x[])
{
float avg;
float sum=0;
int i;
for(i=0;i<a;i++)
sum=sum+x[i]; /* find sum of all the numbers */
avg=sum/a; /* find average */
return avg;
}
```

## Self Assessment Questions

- 1. In C, an array subscript starts from __________
- 2. An array name is a pointer. (True/False)
- 3. Will there be a compilation error for the following program segment? (Yes/No)

```c
int a[5] = {1, 2, 3, 4, 5};
int b[5] = {5, 4, 3, 2, 1};
int c[5][5];
...
c=a+b;
...
```

## 7.3 Multidimensional Arrays

The C language allows arrays of any dimension to be defined. In this section, we will take a look at two-dimensional arrays. One of the most natural applications for a two-dimensional array arises in the case of a matrix. In C, the two-dimensional matrix can be declared as follows:

```c
int array[3][6];
```

Following is the way of declaring as well as initializing two-dimensional arrays.

```c
int array[3][6] = {
{4,5,6,7,8,9},
{1,5,6,8,2,4},
{0,4,4,3,1,1}
};
```

Such arrays are accessed like so:

```c
array[1][4]= -2;
if (array[2][1] > 0) {
printf( "Element [2][1] is %d", array[2][1]);
}
```

Remember that, like ordinary arrays, two-dimensional arrays are numbered from 0. Therefore, the array above has elements from array[0][0] to array[2][5].

## Program 7.3: Program to add two matrices

```c
#include <stdio.h>
main()
{
int a[5][5], b[5][5], c[5][5];
int i, j, m, n;
printf("Enter the order of the matrices:");
scanf("%d%d", &m, &n);
printf(" Enter the elements of A matrix:\n");
for(i=0;i<m;i++)
for(j=0;j<n;j++)
scanf("%d", &a[i][j]);
printf("Enter the elements of B matrix:\n");
for(i=0;i<m;i++)
for(j=0;j<n;j++)
scanf("%d", &b[i][j]);
/* Add the matrices */
for(i=0;i<m;i++)
for(j=0;j<n;j++)
c[i][j] = a[i][j] + b[i][j];
/* Print the sum */
printf("The sum of matrices:\n");
for(i=0;i<m;i++)
{
for(j=0;j<n;j++)
printf("%d\t", c[i][j]);
printf("\n");
}
}
```

Multidimensional arrays are processed in the same manner as one-dimensional arrays, on an element-by-element basis. However, some care is required when passing multidimensional arrays to a function. In particular, the formal argument declarations within the function definition must include explicit size specifications in all of the subscript positions except the first. These size specifications must be consistent with the corresponding size specifications in the calling program. The first subscript position may be written as an empty pair of square brackets, as with a one-dimensional array. The corresponding function prototypes must be written in the same manner. But while calling the function the array name may be passed as the actual argument as in the case of one-dimensional arrays. E.g:

```c
void process_array (int [][6]); /* function prototype */
void process_array (int array[][6])/*function definition */
{
...
}
```

## Self Assessment Questions

- 4. In a two-dimensional matrix, the first subscript in the declaration specifies number of __________.
- 5. A two-dimensional array is considered as an array of one-dimensional arrays. (True/False)

## 7.4 Strings

Strings in C are represented by arrays of characters. The end of the string is marked with a special character, the null character, which is simply the character with the value 0. (The null character has no relation except in name to the null pointer. In the ASCII character set, the null character is named NULL.) The null or string-terminating character is represented by another character escape sequence, \0.

Because C has no built-in facilities for manipulating entire arrays (copying them, comparing them, etc.), it also has very few built-in facilities for manipulating strings.

In fact, C's only truly built-in string-handling is that it allows us to use *string constants* (also called *string literals*) in our code. Whenever we write a string, enclosed in double quotes, C automatically creates an array of characters for us, containing that string, terminated by the \0 character. For example, we can declare and define an array of characters, and initialize it with a string constant:

```c
char string[] = "Hello, world!";
```

In this case, we can leave out the dimension of the array, since the compiler can compute it for us based on the size of the initializer (14, including the terminating \0). This is the only case where the compiler sizes a string array for us, however; in other cases, it will be necessary that *we* decide how big the arrays and other data structures we use to hold strings are.

To do anything else with strings, we must typically call functions. The C library contains a few basic string manipulation functions, and to learn more about strings, we'll be looking at how these functions might be implemented.

Since C never lets us assign entire arrays, we use the **strcpy** function to copy one string to another:

```c
#include <string.h>
char string1[] = "Hello, world!";
char string2[20];
strcpy(string2, string1);
```

The destination string is **strcpy**'s first argument, so that a call to **strcpy** mimics an assignment expression (with the destination on the left-hand side). Notice that we had to allocate string2 big enough to hold the string that would be copied to it. Also, at the top of any source file where we're using the standard library's string-handling functions (such as **strcpy**) we must include the line

```c
#include <string.h>
```

which contains external declarations for these functions.

Since C won't let us compare entire arrays, either, we must call a function to do that, too. The standard library's **strcmp** function compares two strings, and returns 0 if they are identical, or a negative number if the first string is alphabetically “less than” the second string, or a positive number if the first string is “greater.” (Roughly speaking, what it means for one string to be “less than” another is that it would come first in a dictionary or telephone book, although there are a few anomalies.) Here is an example:

```c
char string3[] = "this is";
char string4[] = "a test";
if (strcmp(string3, string4) == 0)
    printf("strings are equal\n");
else
    printf("strings are different\n");
```

This code fragment will print “strings are different”. Notice that **strcmp** does not return a Boolean, true/false, zero/nonzero answer, so it’s not a good idea to write something like

```c
if (strcmp(string3, string4))
```

...

because it will behave backwards from what you might reasonably expect. (Nevertheless, if you start reading other people's code, you're likely to come across conditionals like if(strcmp(a, b)) or even if(!strcmp(a, b)). The first does something if the strings are unequal; the second does something if they're equal. You can read these more easily if you pretend for a moment that **strcmp**'s name were **strdiff**, instead.)

Another standard library function is **strcat**, which concatenates strings. It does not concatenate two strings together and give you a third, new string; what it really does is append one string onto the end of another. (If it gave you a new string, it would have to allocate memory for it somewhere, and the standard library string functions generally never do that for you automatically.) Here's an example:

```c
char string5[20] = "Hello, ";
char string6[] = "world!";
printf("%s\n", string5);
strcat(string5, string6);
printf("%s\n", string5);
```

The first call to **printf** prints “Hello, ”, and the second one prints “Hello, world!”, indicating that the contents of string6 have been tacked on to the end of string5. Notice that we declared string5 with extra space, to make room for the appended characters.

If you have a string and you want to know its length (perhaps so that you can check whether it will fit in some other array you've allocated for it), you can call **strlen**, which returns the length of the string (i.e. the number of characters in it), not including the \0:

```c
char string7[] = "abc";
int len = strlen(string7);
printf("%d\n", len);
```

Finally, you can print strings out with **printf** using the %s format specifier, as we've been doing in these examples already (e.g. printf("%s\n", string5);).

Since a string is just an array of characters, all of the string-handling functions we've just seen can be written quite simply, using no techniques more complicated than the ones we already know. In fact, it's quite instructive to look at how these functions might be implemented. Here is a version of **strcpy**:

```c
mystrcpy(char dest[], char src[])
{
int i = 0;
```
