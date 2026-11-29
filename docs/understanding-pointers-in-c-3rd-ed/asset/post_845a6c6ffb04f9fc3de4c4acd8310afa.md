
The program begins with a call to `fflush()` to clear the keyboard buffer. The `disp_key_buffer()` function is used to print the buffer contents and the head and tail pointer values.

## Infix to Postfix

When higher level programming languages came into existence one of the major hurdles faced by the computer scientists was to generate machine language instructions that would properly evaluate any arithmetic expression. To convert a complex assignment statement such as:

```
X = A / B + C * D - F * G / Q
```

into a correct instruction sequence was a formidable task. That it is no longer considered so formidable is a tribute to the elegant and simple solutions that the computer scientists came out with. As of today, this conversion is considered to be one of the minor aspects of compiler writing.

To fix the order of evaluation of an expression each language assigns to each operator a priority. Even after assigning priorities how can a compiler accept an expression and produce correct code? For this the expression is reworked into a form called ‘postfix’ notation. If e is an expression with operators and operands, the conventional way of writing e is called infix, because the operators come in between the operands. (Unary operators precede their operand.) The postfix form of an expression calls for each operator to appear after its operands. For example, the postfix form of the infix expression A * B / C is A B * C /.

If we study the postfix form we see that the multiplication comes immediately after its two operands A and B. Now imagine that A * B is computed and stored in T. Then we have the division operator (/), coming immediately after its two operands T and C.

Notice three features of the postfix expression:

- The operands maintain the same order as in the equivalent infix expression.
- Parentheses are not needed to designate the expression unambiguously.
- While evaluating the postfix expression the priority of the operators is no longer relevant.

Given below is a program that converts an infix expression into its postfix form.

```c
/* Program 86 */
#define MAX 1000

void push ( char *stk, int *sp, char item );
char pop ( char *stk, int *sp );

main()
{
    static char target[MAX], stack[MAX];
    char *t, str[MAX], *s, n1, n2, item, nn ;
    int p1, p2, i, top = -1 ;

    printf ( "\nEnter the infix expression: " ) ;
    gets ( str ) ;

    s = str ;
    t = target ;

    while ( *s )
    {
        if ( *s == ' ' || *s == '\t' )
        {
            s++ ;
            continue ;
        }

        if ( isdigit ( *s ) || isalpha ( *s ) )
        {
            while ( isdigit ( *s ) || isalpha ( *s ) )
            {
                *t = *s ;
                t++ ;
                s++ ;
            }
        }

        if ( *s == '(' )
        {
            push ( stack, &top, *s ) ;
            s++ ;
        }

        if ( *s == ')' )
        {
            n1 = pop ( stack, &top ) ;
            while ( n1 != '(' )
            {
                *t = n1 ;
                t++ ;
                n1 = pop ( stack, &top ) ;
            }
            s++ ;
        }

        if ( *s == '+' || *s == '-' || *s == '*' || *s == '/' || *s == '%' )
        {
            if ( top == -1 )
                push ( stack, &top, *s ) ;
            else
            {
                n1 = pop ( stack, &top ) ;
                while ( priority ( n1 ) >= priority ( *s ) )
                {
                    *t = n1 ;
                    t++ ;
                    n1 = pop ( stack, &top ) ;
                }
                push ( stack, &top, n1 ) ;
                push ( stack, &top, *s ) ;
            }
            s++ ;
        }
    }

    while ( top != -1 )
    {
        n1 = pop ( stack, &top ) ;
        *t = n1 ;
        t++ ;
    }
    *t = '\0' ;
    t = target ;
    while ( *t )
    {
        printf ( "%c", *t ) ;
        t++ ;
    }
}

/* checks the priority of the operators */
int priority ( char ele )
{
    int pri ;
    char a, b, c ;
    if ( ele == '*' || ele == '/' || ele == '%' )
        pri = 2 ;
    else
    {
        if ( ele == '+' || ele == '-' )
            pri = 1 ;
        else
            pri = 0 ;
    }
    return pri ;
}

void push ( char *stk, int *sp, char item )
{
    if ( *sp == MAX )
        printf ( "\nStack is full" ) ;
    else
    {
        *sp = *sp + 1 ;
        stk[ *sp ] = item ;
    }
}

char pop ( char *stk, int *sp )
{
    int item ;
    if ( *sp == -1 )
    {
        printf ( "\nStack is empty" ) ;
        return ( -1 ) ;
    }
    else
    {
        item = stk[ *sp ] ;
        *sp = *sp - 1 ;
        return ( item ) ;
    }
}
```

## Evaluation of Postfix Expression

In the last section we saw a program that could translate an infix expression to the postfix form. The virtue of postfix notation is that it enables easy evaluation of expressions. To begin with, the need for parentheses is eliminated. Secondly, the priority of the operators is no longer relevant. The expression can be evaluated by making a left to right scan, stacking operands, and evaluating operators using as operands the correct numbers from the stack and finally placing the result onto the stack. This evaluation process is much simpler than attempting a direct evaluation of infix notation. The following program implements the postfix expression evaluation algorithm.

```c
/* Program 87 */
#define MAX 25

void push ( int *, int *, int ) ;
int pop ( int *, int * ) ;

main( )
{
    char str[MAX], *s ;
    int n1, n2, n3, nn ;
    int stack[MAX], top = -1 ;

    clrscr( ) ;
    printf ( "\nEnter the postfix expression to be evaluated: " ) ;
    gets ( str ) ;

    s = str ;
    while ( *s )
    {
        /* skip whitespace, if any */
        if ( *s == ' ' || *s == '\t' )
        {
            s++ ;
            continue ;
        }

        /* if digit is encountered */
        if ( *s >= 48 && *s <= 57 )
        {
            nn = *s - '0' ;
            push ( stack, &top, nn ) ;
        }

        else
        {
            /* if operator is encountered */
            n1 = pop ( stack, &top ) ;
            n2 = pop ( stack, &top ) ;
            switch ( *s )
            {
                case '+':
                    n3 = n2 + n1 ;
                    break ;
                case '-':
                    n3 = n2 - n1 ;
                    break ;
                case '/':
                    n3 = n2 / n1 ;
                    break ;
                case "*":
                    n3 = n2 * n1 ;
                    break ;
                case '%':
                    n3 = n2 % n1 ;
                    break ;
                default :
                    printf ( "Unknown operator" ) ;
                    exit ( 1 ) ;
            }
            push ( stack, &top, n3 ) ;
        }

        s++ ;
    }
    printf ( "\nResult is : %d", pop ( stack, &top ) );
}

void push ( int *stk, int *sp, int item )
{
    if ( *sp == MAX )
        printf ( "\nStack is full" ) ;
    else
    {
        *sp = *sp + 1 ;
        stk[ *sp ] = item ;
    }
}

int pop ( int *stk, int *sp )
{
    int item ;
    if ( *sp == -1 )
    {
        printf ( "\nStack is empty" ) ;
        return ( -1 ) ;
    }
    else
    {
        item = stk[ *sp ] ;
        *sp = *sp - 1 ;
        return ( item ) ;
    }
}
```

## Locating Duplicate Filenames

When the hard disk is new the files and directories are properly organized. As the hard disk grows old, some laxity sets in and one tends to create files with duplicate names in different directories. We can write a program to locate these duplicate filenames. Here it is...

```c
/* Program 88 */
/* program to find files with duplicate names using binary search tree */
/* */
#include <dos.h>
#include <dir.h>
#include <string.h>
#include "alloc.h"

struct btreenode
{
    struct btreenode *leftchild ;
    char data[13] ; /* file name */
    char *loc ; /* location of filename */
    struct btreenode *rightchild ;
} *bt = NULL ;

void distree( void ) ;

main()
{
    char current_dir[32] ;

    clrscr() ;
    getcwd ( current_dir, 32 ) ;
    chdir ( "\\" ) ;
    distree() ;
    chdir ( current_dir ) ;
}

void distree()
{
    struct ffblk file ;
    int flag ;
    char loc[80] ;

    getcwd ( loc, 80 ) ;
    flag = findfirst ( "*.*", &file, FA_NORMAL | FA_RDONLY | FA_HIDDEN |
            FA_SYSTEM | FA_LABEL | FA_DIREC | FA_ARCH ) ;
    while ( flag == 0 )
    {
        if ( file.ff_name[0] != '.' )
        {
            if ( file.ff_attrib == FA_DIREC && file.ff_fsize == 0 )
            {
                chdir ( file.ff_name ) ;
                distree() ;
                chdir ( loc ) ;
            }
            else
                insert ( &bt, loc, file.ff_name ) ;
            flag = findnext ( &file ) ;
        }
    }
}

/* inserts a new node in a binary search tree */
/* int insert ( struct btreenode **sr, char *l, char *f) */
{
    char *p ;
    int flag ;

    if ( *sr == NULL )
    {
        *sr = ( char * ) malloc ( sizeof ( struct btreenode ) ) ;

        if ( *sr == NULL )
        {
            printf ( "out of memory" ) ;
            exit ( 1 ) ;
        }

        ( *sr ) -> leftchild = NULL ;
        ( *sr ) -> rightchild = NULL ;
    }
}
```

