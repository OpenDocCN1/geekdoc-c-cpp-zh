

There is no shortage of horror stories about programs that took twenty times to 'debug' as they did to 'write'. Many a time programs have to be rewritten all over again because the bugs present in them could not be located. So how do we chase the bugs away? No sure-shot way for that. I thought if I make a list of more common programming mistakes, it might be of help. They are not arranged in any particular order. But I think, surely a great help!

## Bug 1

Omitting the ampersand before the variables used in scanf(). For example,

```
int choice ;
scanf ( "%d", choice ) ;
scanf ( " %d", &choice ) ;
```

Here, the & before the variable choice is missing. Another common mistake with scanf() is to give blanks either just before the format string or immediately after the format string as in the second scanf() above. Note that this is not a mistake, but till you don't understand scanf() thoroughly, this is going to cause trouble. Safety is in eliminating the blanks.

## Bug 2

Using the operator = instead of the operator ==. For example, the following while loop becomes an infinite loop since every time, instead of checking the value of i against 10, it assigns the value 10 to i. As 10 is a non-zero value the condition will always be treated as true, forming an infinite loop.

```
int i = 10 ;
while ( i = 10 )
{
	printf ( "got to get out" ) ;
	i++ ;
}
```

## Bug 3

Ending a loop with a semicolon. Observe the following program:

```
int j = 1 ;
while ( j <= 100 ) ;
{
    printf( "\nUpdate or perish" ) ;
    j++;
}
```

Here, inadvertently, we have fallen in an infinite loop. Cause is the semicolon after while. This semicolon is treated as a null statement by the compiler as shown below.

```
while ( j <= 100 )
    ;
```

This is an infinite loop since the null statement keeps getting executed indefinitely as j never gets incremented.

## Bug 4

Omitting the break statement at the end of a case in a switch statement. Remember that, if a break is not included at the end of a case, then execution will continue into the next case.

```
int ch = 1 ;
switch ( ch )
{
    case 1 :
        printf( "\nGoodbye" ) ;
    case 2 :
        printf( "\nLieutenant" ) ;
}
```

Here, since there is no break after printf() in case 1, the control runs into case 2 and executes the second printf() as well. However, this sometimes turns out to be a blessing in disguise. Especially, when we want same set of statements to get executed for multiple cases.

## Bug 5

Using continue in a switch. It is a common error to believe that the way the keyword break is used with loops and a switch; similarly, the keyword continue can also be used with them. Remember that continue works only with loops, never with a switch.

## Bug 6

A mismatch in the number, type and order of actual and formal arguments. Consider the following call:

```
yr = romanise ( year, 1000, 'm' );
```

Here, three arguments are being passed to romanise( ) in the order int, int and char. When romanise( ) receives these arguments into formal arguments, they must be received in the same order. A careless mismatch might give strange results.

## Bug 7

Omitting provisions for returning a non-integer value from a function. If we make the following function call,

```
area = area_circle ( 1.5 );
```

then, while defining area_circle( ) function later in the program, care should be taken to make it capable of returning a floating-point value. Note that unless otherwise mentioned, the compiler would assume that this function returns a value of the type int.

## Bug 8

Inserting a semicolon at the end of a macro definition. This might create a problem as shown below.

```
# define UPPER 25 ;
```

would lead to a syntax error if used in an expression, such as:

```
if ( counter == UPPER )
```

This is because on preprocessing, the if statement would take the form

```
if ( counter == 25 ; )
```

## Bug 9

Omitting parentheses around a macro expansion. Consider the following macro:

```
# define SQR(x) x * x
```

If we use this macro as,

```
int a;
a = 25 / SQR(5);
```

we expect the value of a to be 1, whereas it turns out to be 25. This is because, on preprocessing, the statement takes the form

```
a = 25 / 5 * 5;
```

## Bug 10

Leaving a blank space between the macro template and the macro expansion.

```
# define ABS (a) (a < 0 ? -a : a)
```

Here, the space between ABS and (a) makes the preprocessor believe that you want to expand ABS into (a), which is certainly not what you want.

## Bug 11

Using an expression that has side effects in a macro. Consider the following macro:

```
# define SUM (a) (a + a)
int w, b = 5;
w = SUM(b++);
```

On preprocessing, the macro would be expanded to,

```
w = (b++) * (b++);
```

Thus, contrary to expectation, b will get incremented twice.

## Bug 12

Confusing a character constant and a character string. In the statements

```
ch = 'z'; dh = "z";
```

a single character is assigned to ch, whereas a pointer to the character string "z" is assigned to dh.

Note that their declarations should be,

```
char ch; char *dh;
```

## Bug 13

Forgetting the bounds of an array.

```
int num[ 50 ], i ;
for ( i = 1 ; i <= 50 ; ++i )
    num[ i ] = i * i ;
```

Here, array num has no such element as num[ 50 ], since array counting begins with 0 and not 1. Compiler would not give a warning if our program exceeds the bounds. If not taken care of, in extreme cases, the above code might even hang the computer.

## Bug 14

Forgetting to reserve an extra location in a string for the null terminator. Remember each string ends with a '\0', therefore its dimension should be declared big enough to hold the normal characters as well as the '\0'. For example, dimension of the array word [ ] should be 9, if a string "Jamboree" is to be stored in it.

## Bug 15

Confusing the precedence of various operators.

```
char ch ;
FILE *fp ;
fp = fopen ( "text.c", "r" ) ;
while ( ch = fgetc ( fp ) != EOF )
    putch ( ch ) ;
fclose ( fp ) ;
```

Here, the value returned by fgetc( ) will be first compared with EOF, since != has a higher priority than =. As a result, the value that is assigned to ch will be the true/false result of the test–1 if the value returned by getc( ) is not equal to EOF, and 0 otherwise. The correct form of the above while would be,

```
while ( ( ch = getc ( fp ) ) != EOF )
    putch ( ch ) ;
```

## Bug 16

Confusing the operator -> with the operator . while referring to a structure element. On the left of . operator a structure variable should occur, whereas, on the left of -> operator a pointer to a structure should occur. Following example demonstrates this:

```
struct emp
{
    char name[ 35 ] ;
    int age ;
} ;
struct emp e = { "Dubhash", 40 } ;
struct emp *p ;
printf ( "%d", e.age ) ;
p = &e ;
printf ( "%d", p->age ) ;
```

## Bug 17

Exceeding the range of integers and chars. Consider the following code snippet:

```
char ch ;
for ( ch = 0 ; ch <= 255 ; ch++ )
    printf ( "%c %d", ch, ch ) ;
```

This is an indefinite loop. Reason is, ch has been declared as a char and its valid range is -128 to +127. So, when ch tries to become 128 (through ch++), the range is exceeded. As a result, the -128, gets assigned to ch. So, the condition is satisfied and the control remains within the loop.

## Bug 18

Forgetting to parenthesize to enforce precedence. Consider the following code snippet:

```
char ch ;
FILE *fs ;
fs = fopen ( "Trial.txt", "r" ) ;
while ( ( ch = getc ( fs ) ) == EOF )
    printf ( "%c", ch ) ;
```

If we did not parenthesize the expression ch = getc ( fs ) then character returned by getc( ) would first be compared with EOF and the result of the comparison (0 or 1) would be stored in ch. By parenthesizing the expression we are ensuring that the character returned by getc( ) is first assigned to ch and then contents of ch are compared with EOF.

## Bug 19

Forgetting to check whether the file opened for writing has been opened successfully. Consider the following code snippet:

```
FILE *ft ;
ft = fopen ( "Trial.txt", "w" ) ;
if ( ft == NULL )
    printf ( "\nUnable to open file" ) ;
```

If the file that we are opening for writing does not exist, a new file gets created. But this attempt to create a new file may fail for several reasons like, insufficient space, inadequate file permissions, etc. So, it is a good idea to always check whether a file is opened successfully, even if it is being opened for writing.

