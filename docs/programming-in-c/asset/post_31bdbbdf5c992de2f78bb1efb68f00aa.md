
## 2. Find out the output of each of the programs and then confirm your findings by executing the same.

- (c) There is no "main program" in C.
- (d) A called function can call another function.
- (e) If the return data type is not specified, it means it is void.
- (f) A function declaration should end with a semicolon.
- (g) A function declaration should end with a semicolon.
- (h) A function reference should end with a semicolon.
- (i) A function can pass only one argument.
- (j) An integer function can return any number of constants.
- (k) A function cannot return a string.
- (l) A function prototype is not mandatory
- (m) A functions body is part of the function declarator.
- (n) A function can call any number of functions.
- (o) Any number of functions can call a function.
- (p) A function declaration specifies "actual arguments".
- (q) Library functions used in C do not have function declarations.
- (r) A function has to contain a return statement.
- (s) On return from a function, the execution goes to the top of the called function.
- (t) A function returns to a specified "label" in the called function.
- (u) The function reference should use the names for arguments as specified in the function declaration.
- (v) The names of actual arguments and formal arguments should be the same.
- (w) The types of actual and formal arguments must match.
- (x) Constants of the same type as specified in the formal arguments can be passed.
- (y) In a functions body the data type of passed arguments should be specified again.
- (z) Function calls cannot be assigned to an expression.

```c
#include <stdio.h>
int main()
{
    float z=0.0;
    int y;
    int div(int x);
    for (y=0; y<=10; y++)
    {
        z=div(y+2);
        printf("result=%f\n", z);
    }
}
float div(int n)
{
    float b, c=2.0;
    b=n/c;
    return b;
}
```

```c
#include <stdio.h>
int main()
{
int a[5], b[5], y;
void print(int x[5], int y[5]);
for (y=0; y<4; y++)
{
scanf("%d%d", &a[y], &b[y]);
}
print(a,b);
}
void print(int a[5], int b[5])
{
int sum[5], j;
for (j=0; j<4; j++)
{
sum[j]=a[j]+b[j];
printf("%d\t", sum[j]);
}
}
```

```c
#include <stdio.h>
int main()
{
int a[5], y;
void print(int d);
for (y=0; y<4; y++)
{
scanf("%d", &a[y]);
printf("%d\t%d\n", a[y], &a[y]);
print(a[y]);
}
}
void print(int a)
{
int j;
printf("%d\t%d\n", a, &a);
}
```

```c
#include <stdio.h>
int main()
{
int a[7], b[7];
int i;
void print(int a[7], int b[7]);
for (i=0; i<6; i++)
{
printf("Enter a and b values\n");
scanf("%d%d", &a[i], &b[i]);
}
print (a,b);
}
void print(int a[7], int b[7])
{
    int sum[7], j;
    for (j=0; j<6; j++)
    {
        sum[j] = a[j]+b[j];
        printf("j=%d %d\n",j, sum[j]);
    }
    return;
}
```

```c
#include <stdio.h>
int main()
{
    int n;
    long int result;
    long int fun(int n);
    scanf("%d", &n);
    if (n<=0) printf ("invalid entry");
    else
    {
        result=fun(n);
        printf("result=%ld", result);
    }
}
long int fun(int n)
{
    int i;
    long int r=1;
    for (i=1; i<=n; i++)
        r*=i;
    return r;
}
```

```c
#include <stdio.h>
#include <math.h> /* to carry out complex mathematical
calculations */
float sine(float x, int n);
#define PI (22.0 / 7.0 )
int main()
{
    int x , n;
    float q;
    scanf("%d", &x);
    scanf("%d", &n);
    q = (x / 180.0) * PI;
    printf ("%f\n" , sine(q, n));
}
float sine(float x, int n)
{
    float term = x, sum = x ;
    int i , j = 3;
    for(i=0; i<n; i++, j+= 2)
    {
       term = ((-term) * x * x) / (j * (j-1)) ;
       sum += term ;
    }
    return (sum) ;
}
```

Hint: Find the algebraic series for finding sin x.

## 3. Write program for the following:

- (a) To pass the radius of a circle to a function and calculate the area and perimeter and print them in the called function.

- (b) To pass array of integer to a function along with an index to get back the element with the index and index +1.

## 4. Describe the following:

- (a) Function

- (b) Modular programming

- (c) Structured programming

- (d) Function prototype

- (e) Calling by value

- (f) Formal vs actual parameters

- (g) Return statement

- (h) A function calling multiple functions

- (i) A function called by multiple functions and number of times.

- (j) If func stands for a function name
  - (i) x = func(p);
  - (ii) float func(int x);
  - (iii) if (func(p)) ++;
  - (iv) if (func('d')==100) printf("None");
  - (v) if (a==b) func(b);

## CHAPTER 10 Strings

### Chapter Objectives

In this chapter we will learn the following:

- String–an array of characters
- Use of scanf() and printf() with strings
- gets and puts
- String copy
- Finding string length
- Library functions for string handling

We studied arrays in Chapter 8. We know that arrays are user-defined data types containing same data type such as integers or real numbers. We also discussed one-dimensional and multi-dimensional arrays. We know how to address each element. In C language, string is a special type of array. When a data item, constant or variable consists of array of characters, such arrays are known as strings. We will study more operations using strings in this chapter.

### STRING—AN ARRAY OF CHARACTERS

As we know char is a basic data type. A string is formed using an array of the basic data type char. We can define a string variable as well as string literal. String literals are words surrounded by double quotation marks. In reality, both of these string types are collections of characters stored contiguously, i.e., next to each other in the memory. The only difference is that we cannot modify string literals, whereas we can modify string variables. We can define a single character by enclosing it within single quotes as given below.

```c
char ch = 's';
```

The above declares a ch of type char and initializes with a character constant s.

A string is an array of characters, which means that it may contain zero to many characters. A string is enclosed within double quotes.

For instance,

```c
char st[1] = "s" ;
```

The variable st is a string since it is of type array of characters. It is initialized with constant s. When we initialize a string variable above a NULL character will be appended to the end of the string automatically by the system.

The following declaration and initialization create a string consisting of the word 'Seven'. To hold the null character at the end of the array, the size of the character array containing the string is one more than the number of characters in the word 'Seven'.

```c
char str1[6] = { 'S', 'e', 'v', 'e', 'n', '\0' } ;
```

We can write the same easily as given below:

```c
char str1[ ] = "Seven";
```

Following is the memory presentation of above defined string in C:

| S | e | v | e | n | \0 |
|---|---|---|---|---|---|

Actually, we do not place the null character at the end of a string constant. The C compiler automatically places the '\0' at the end of the string when it initializes the array. Note that the ASCII value of NULL, i.e., '\0' is zero, whereas the ASCII value of number zero is 48.

### USE OF scanf() AND printf() WITH STRINGS

One can use scanf() to receive strings from the screen. The code for using scanf for reading a name is given below:

```c
char name [25];
scanf("%s", str);
```

Strings can be declared as an array of characters as shown above. In the scanf function when we get the array of characters as a string, it is enough to indicate the name of the array without a subscript. In this case the identifier or the name of the string is str. When we get a string, there is no need for writing '&' before str in this case in the scanf argument list. We can indicate the name of the string variable itself. Let us now write a program to read a string with scanf() and write with printf().

The program is given below:

```c
/*Example E10x1
Reading and writing with formatted I/O functions*/
#include<stdio.h>
int main ()
{
char str [10];
printf ("Enter your name\n");
scanf ("%s", str);
```
