
```c
printf( "%d\t", arr[i][j] );
printf( "\n" );
}
}
```

Note that the order of passing arguments to display( ) is important. Since rows and cols are being used in the definition of arr, they must be passed before passing the array. While defining the array in display( ), all but the first dimension must be mentioned. So if we want, we can merely define it as int arr[][ cols ] or even as int ( *arr )[ cols ].

## Callback Mechanism

Usually, we call library functions to do our mundane jobs. But sometimes the library functions call back our user-defined function. A good example of this is the qsort( ) library function. This is a generic sorting function which can sort integers, floats, longs or even objects of user-defined types. How can the same qsort( ) function deal with multiple standard data types and user-defined types. Well, the magic happens through function pointers.

Consider the calls to qsort( ) function shown below:

```c
int iarr[] = { 23, 43, 21, 55, 23, 67, 18, 29, 37, 87 };
float farr[] = { 1.2, 5.3, 21.5, 8.2, 9, 1.23, 6.7, 8.11 };
qsort( iarr, sizeof( iarr ), sizeof( int ), icmp );
qsort( farr, sizeof( farr ), sizeof( float ), fcmp );
```

First 3 parameters in calls to qsort( ) are simple to understand—base address of the array, number of elements in the array and number of bytes occupied by individual element of the array. These parameters help qsort( ) to work on different data types. The fourth parameter is pointer to a comparison function. Ultimately, while sorting qsort( ) will have to compare two quantities to decide whether one is less than the other. qsort( ) doesn't decide this. Instead it expects us to define this comparison function and pass its address to qsort( ). qsort( ) collects the address of the function in a function pointer and uses it to call the comparison function whenever it is time to compare two quantities.

With this background information about qsort( ), examine the program given below which sorts an array of integers and an array of floats using the same qsort() function. Note that we have to define two comparison functions—one that compares two ints and another that compares two floats.

```c
#include <stdio.h>
#include <stdlib.h>

int icmp ( const void * , const void * ) ;
int fcmp ( const void * , const void * ) ;

int main ( )
{
    int iarr [ ] = { 23, 43, 21, 55, 23, 67, 18, 29, 37, 87 } ;
    float farr [ ] = { 1.2, 5.3, 21, 5.8, 2.9, 1.23, 6.7, 8.11 } ;
    int i, sz ;
    sz = sizeof ( iarr ) / sizeof ( iarr [ 0 ] ) ;
    qsort ( iarr, sz, sizeof ( int ), icmp ) ;
    for ( i = 0 ; i < sz ; i++ )
        printf ( "%d ", iarr [ i ] ) ;
    printf ( "\n" ) ;
    sz = sizeof ( farr ) / sizeof ( farr [ 0 ] ) ;
    qsort ( farr, sz, sizeof ( float ), fcmp ) ;
    for ( i = 0 ; i < sz ; i++ )
        printf ( "%.2f ", farr [ i ] ) ;
    return 0 ;
}

int icmp ( const void *p, const void *q )
{
    const int *pint ;
    const int *qint ;
    pint = ( int * ) p ;
    qint = ( int * ) q ;
    if ( *pint > *qint )
        return 1 ;
    else if ( *pint < *qint )
        return -1 ;
    else
        return 0 ;
}

int fcmp ( const void *p, const void *q )
{
    const float *pfloat ;
    const float *qfloat ;
    pfloat = ( float * ) p ;
    qfloat = ( float * ) q ;
    if ( *pfloat > *qfloat )
        return 1 ;
    else if ( *pfloat < *qfloat )
        return -1 ;
    else
        return 0 ;
}
```

Here is the output of the program...

```
18 21 23 23 29 37 43 55 67 87
0.21 1.20 1.23 2.90 5.30 5.80 6.70 8.11
```

Now you can try your hand at defining a structure to represent a date and then using it to sort 10 dates in reverse chronological order using qsort( ) function.

## Some Interesting Limits

Did it ever occur to you as to how many maximum nested parentheses can be used in an expression or how many nested loops or function calls are we allowed to make? Well, we usually believe that there may not be an upper limit on these, because rarely are these limits tested in a practical program. However, in reality limits do exist. Following table shows some of these interesting limits.

| Item | Max limit |
| :--- | :--- |
| Nested ( ) in an expression | 63 |
| Nested blocks { } | 127 |
| Cases in a switch statement | 1023 |
| Parameters in one function definition | 127 |
| Arguments in one function call | 127 |
| * in pointer declaration | 12 |
| External variables/functions in 1 translation unit | 4095 |
| #defines in one preprocessing translation unit | 4095 |
| Parameters in one macro definition | 127 |
| Arguments in one macro invocation | 127 |
| Nested #include, #ifndef, #if | 63 |
| Characters in a string literal | 4095 |
| Bytes in an object | 65535 |
| Members in a single structure or union | 1023 |
| Levels of nested structure or union definitions | 63 |
| Enumeration constants in a single enumeration | 1023 |

Figure 24.1 Some interesting limits.

## Using C++ Functions from a C program

There are many successful products in the market which were initially developed in C. But as time elapsed and new languages like C++ came into existence, to take advantage of the new features of C++ some modules are developed in C++. However, either due to the size of C code or due to the time and cost involved in its conversion from C to C++ the older modules continue to exist as C code. If these modules are to make use of the new C++ modules, then there must be a way to do this. Let me show you with an example how this is done. Suppose a C++ module contains the following code:

```cpp
/* function.cpp */
#include <iostream>
#include <vector>
#include "function.h"
using namespace std ;
int fun ( int x, int y, int z )
{
cout << x << " " << y << " " << z << endl ;
vector<int> v ;
v.push_back ( x ) ;
v.push_back ( y ) ;
v.push_back ( z ) ;
return x * x ;
}

```

As you can notice, it defines a function **fun()** that uses C++ features like **cout** and **vector** and returns an **int**. This code is present in a '.CPP' file. If we wish to call **fun()** from C code we can do so as shown below.

```c
/* driver.c */
#include <stdio.h>
#include "function.h"
int main ( )
{
int num ;
num = fun ( 10, 20, 30 ) ;
printf ( "Returned value = %d\n", num ) ;
return 0 ;
}

```

Looks simple? Well, it works because of the connecting piece which declares the prototype of **fun()** in 'function.h' shown below. Note that this file is included in 'driver.c' as well as 'function.cpp'.

```c
/* function.h */
#ifdef __cplusplus
extern "C"
{
#endif
int fun ( int, int, int ) ;
#ifdef __cplusplus
}
#endif

```

The __cplusplus macro tests whether the program is being compiled by a C compiler or a C++ compiler. For C compiler __cplusplus would not stand defined, whereas for C++ compiler it would stand defined. So, in 'driver.c' the prototype would remain

```c
int fun ( int, int, int );
```

In 'function.cpp' the prototype becomes:

```c
extern "C" int fun ( int, int, int );
```

The {} are used in 'function.h' to apply extern "C" to a bunch of function prototypes, if present. By declaring the function as extern "C" we are telling the C++ compiler not to mangle the name of function fun( ). Mangling means giving a function a new name based on its current name and its parameters. By default, the C++ compiler mangles its current names. It does this to support a concept called function overloading in C++, where multiple functions may have same name. C compiler doesn't do name mangling since there is no concept of function overloading in C.

Now we need to compile 'driver.c' using C compiler and 'function.cpp' using C++ compiler. On compilation two object code files—'driver.obj' and 'function.obj' would get created. We then need to link these two files to produce an executable file. These steps are given below:

```
c:\mydir> cl /c driver.c
c:\mydir> cl /c function.cpp
c:\mydir> link driver.obj function.obj /OUT:"Final.exe"
```

cl is a Microsoft tool that comes with Visual Studio Community to compile the program at command-line. The /c option ensures that cl does compilation, creates object code and stops. Note that though we are using cl to compile both the programs, based on the extension '.c' or '.cpp', it suitably invokes the C or C++ compiler. While linking /OUT switch lets us name the exe file where the executable code would be stored. We have used the filename 'Final.exe'. On executing 'Final.exe' we get the following output:

```
c:\mydir>Final.exe
10 20 30
Returned value = 100
```
