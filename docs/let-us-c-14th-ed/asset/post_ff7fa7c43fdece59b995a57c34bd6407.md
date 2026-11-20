
Following three examples show places where a **#define** directive is popularly used by C programmers.

A **#define** directive is many a time used to define operators as shown below.

```c
# include <stdio.h>
# define AND &&
# define OR ||
int main()
{
int f = 1, x = 4, y = 90 ;
if ( ( f < 5 ) AND ( x <= 20 OR y <= 45 ) )
printf ( "Your PC will always work fine...\n" ) ;
else
printf ( "In front of the maintenance man\n" ) ;
return 0 ;
}
```

A **#define** directive could be used even to replace a condition, as shown below.

```c
# include <stdio.h>
# define AND &&
# define ARANGE ( a > 25 AND a < 50 )
int main()
{
int a = 30 ;
if ( ARANGE )
printf ( "within range\n" ) ;
else
printf ( "out of range\n" ) ;
return 0 ;
}
```

A **#define** directive could be used to replace even an entire C statement. This is shown below.

```c
# include <stdio.h>
# define FOUND printf ( "The Yankee Doodle Virus\n" ) ;
int main()
{
    char signature ;
    if ( signature == 'Y' )
        FOUND
    else
        printf( "Safe... as yet !\n" ) ;
    return 0 ;
}
```

## Macros with Arguments

The macros that we have used so far are called simple macros. Macros can have arguments, just as functions can. Here is an example that illustrates this fact.

```c
# include <stdio.h>
# define AREA(x) ( 3.14 * x * x )
int main()
{
    float r1 = 6.25, r2 = 2.5, a ;
    a = AREA ( r1 ) ;
    printf ( "Area of circle = %f\n", a ) ;
    a = AREA ( r2 ) ;
    printf ( "Area of circle = %f\n", a ) ;
    return 0 ;
}
```

Here's the output of the program...

```
Area of circle = 122.656250
Area of circle = 19.625000
```

In this program, wherever the preprocessor finds the phrase AREA(x) it expands it into the statement ( 3.14 * x * x ). However, that's not all that it does. The x in the macro template AREA(x) is an argument that matches the x in the macro expansion ( 3.14 * x * x ). The statement AREA(r1) in the program causes the variable r1 to be substituted for x. Thus the statement AREA(r1) is equivalent to:

```
( 3.14 * r1 * r1 )
```

After the above source code has passed through the preprocessor, what the compiler gets to work on will be this:

```c
# include <stdio.h>
int main( )
{
    float r1 = 6.25, r2 = 2.5, a ;
    a = 3.14 * r1 * r1 ;
    printf( "Area of circle = %f\n", a ) ;
    a = 3.14 * r2 * r2 ;
    printf( "Area of circle = %f\n", a ) ;
    return 0 ;
}
```

Here is another example of macros with arguments:

```c
# include <stdio.h>
# define ISDIGIT(y) ( y >= 48 && y <= 57 )
int main( )
{
    char ch ;
    printf( "Enter any digit " ) ;
    scanf( "%c", &ch ) ;
    if ( ISDIGIT( ch ) )
        printf( "You entered a digit\n" ) ;
    else
        printf( "Illegal input\n" ) ;
    return 0 ;
}
```

Here are some important points to remember while writing macros with arguments:

- (a) Be careful not to leave a blank between the macro template and its argument while defining the macro. For example, there should be no blank between **AREA** and **(x)** in the definition, #define AREA(x) ( 3.14 * x * x )

If we were to write **AREA (x)** instead of **AREA(x)**, the **(x)** would become a part of macro expansion, which we certainly don't want. What would happen is, the template would be expanded to

```
( r1 ) ( 3.14 * r1 * r1 )
```

which won't run. Not at all what we wanted.

- (b) The entire macro expansion should be enclosed within parentheses. Here is an example of what would happen if we fail to enclose the macro expansion within parentheses.

```c
# include <stdio.h>
# define SQUARE(n) n * n
int main()
{
int j ;
j = 64 / SQUARE ( 4 ) ;
printf ( "j = %d\n", j ) ;
return 0 ;
}
```

The output of the above program would be:

```
j = 64
```

whereas, what we expected was j = 4.

What went wrong? The macro was expanded into

```
j = 64 / 4 * 4 ;
```

which yielded 64.

- (c) Macros can be split into multiple lines, with a '\' (backslash) present at the end of each line. Following program shows how we can define and use multiple line macros.

```c
# include <stdio.h>
#include <windows.h>
void gotoxy ( short int col, short int row ) ;

# define HLINE for ( i = 0; i < 79; i++ ) \
                 printf ( "%c", 196 ) ;

# define VLINE( X, Y ) { \
                 gotoxy ( X, Y ); \
                 printf ( "%c", 179 ) ; \
               }

int main()
{
    int i, y;

    /* system() will work in Visual Studio. In Turbo C / C++ use
       clrscr() */
    system ( "cls" ) ;

    /* position cursor in row x and column y. Use this function in
       Visual Studio. If you are using Turbo C / C++ use standard
       library function gotoxy() declared in file conio.h */
    gotoxy ( 1, 12 ) ;

    HLINE

    for ( y = 1; y < 25; y++ )
        VLINE ( 39, y );

    return 0 ;
}

void gotoxy ( short int col, short int row )
{
    HANDLE hStdout = GetStdHandle ( STD_OUTPUT_HANDLE ) ;
    COORD position = { col, row } ;
    SetConsoleCursorPosition ( hStdout, position ) ;
}
```

This program draws a vertical and a horizontal line in the center of the screen.

- (d) If for any reason, you are unable to debug a macro, then you should view the expanded code of the program to see how the macros are getting expanded. If your source code is present in the file PR1.C then the expanded source code would be stored in PR1.I. You need to generate this file at the command prompt by saying:

```
cpp pr1.c
```

Here CPP stands for C PreProcessor. It generates the expanded source code and stores it in a file called PR1.I. You can now open this file and see the expanded source code. Note that the file PR1.I gets generated in C:\TC\BIN directory. The procedure for generating expanded source code for compilers other than Turbo C/C++ might be a little different.

## Macros versus Functions

In the above example, a macro was used to calculate the area of the circle. As we know, even a function can be written to calculate the area of the circle. Though macro calls are 'like' function calls, they are not really the same things. Then what is the difference between the two?

In a macro call, the preprocessor replaces the macro template with its macro expansion, in a stupid, unthinking, literal way. As against this, in a function call the control is passed to a function along with certain arguments, some calculations are performed in the function and a useful value is returned back from the function.

This brings us to a question: when is it best to use macros with arguments and when is it better to use a function? Usually macros make the program run faster but increase the program size, whereas functions make the program smaller and compact.

If we use a macro hundred times in a program, the macro expansion goes into our source code at hundred different places, thus increasing the program size. On the other hand, if a function is used, then even if it is called from hundred different places in the program, it would take the same amount of space in the program.

But passing arguments to a function and getting back the returned value does take time and would therefore slow down the program. This gets avoided with macros since they have already been expanded and placed in the source code before compilation. Thus the trade-off is between memory space and time.

Moral of the story is–if the macro is simple and sweet like in our examples, it makes nice shorthand and avoids the overheads associated with function calls. On the other hand, if we have a fairly large macro and it is used fairly often, perhaps we ought to replace it with a function.

If memory space in the machine in which the program is being executed is less (like a mobile phone or a tablet), then it may make sense to use functions instead of macros. By doing so, the program may run slower, but will need less memory space.

## File Inclusion

The second preprocessor directive we'll explore in this chapter is file inclusion. This directive causes one file to be included in another. The preprocessor command for file inclusion looks like this:

```
# include "filename"
```

and it simply causes the entire contents of **filename** to be inserted into the source code at that point in the program. Of course, this presumes that the file being included exists. When and why this feature is used? It can be used in two cases:

- (a) If we have a very very large program, the code is best divided into several different files, each containing a set of related functions. It is a good programming practice to keep different sections of a large program separate. These files are **#included** at the beginning of main program file.

- (b) There are some functions and some macro definitions that we need almost in all programs that we write. These commonly needed functions and macro definitions can be stored in a file, and that file can be included in every program we write, which would add all the statements in this file to our program as if we have typed them in.

- (c) When creating our own library of functions which we wish to distribute to others. In this situation the functions are defined in a ".c" file and their corresponding prototype declarations and macros are declared in a ".h" file. While distributing the definitions are compiled into a library file (in machine language) and then the library file and the ".h" file. This way the function definitions in the ".c" file remain with you and are not exposed to users of these functions.
