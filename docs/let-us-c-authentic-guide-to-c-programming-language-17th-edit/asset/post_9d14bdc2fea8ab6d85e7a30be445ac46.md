
case 3 :
    printf ( "You always lose the gold prize\n" ) ;
    break ;
default :
    printf ( "Of course provided you win a prize\n" ) ;
}
return 0 ;
}

(c) # include <stdio.h>
int main()
{
    int i = 3 ;
    switch ( i )
    {
    case 0 :
        printf ( "Customers are dicey\n" ) ;
    case 1 + 0 :
        printf ( "Markets are pricey\n" ) ;
    case 4 / 2 :
        printf ( "Investors are moody\n" ) ;
    case 8 % 5 :
        printf ( "At least employees are good\n" ) ;
    }
    return 0 ;
}

(d) # include <stdio.h>
int main()
{
    int k ;
    float j = 2.0 ;
    switch ( k = j + 1 )
    {
    case 3 :
        printf ( "Trapped\n" ) ;
        break ;
default :
        printf ( "Caught!\n" ) ;
    }
    return 0 ;
}

```c
# include <stdio.h>
int main( )
{
    int ch = 'a' + 'b' ;
    switch ( ch )
    {
        case 'a' :
        case 'b' :
            printf ( "You entered b\n" ) ;
        case 'A' :
            printf ( "a as in ashar\n" ) ;
        case 'b' + 'a' :
            printf ( "You entered a and b\n" ) ;
    }
    return 0 ;
}
```

## [B] Point out the errors, if any, in the following programs:

```c
# include <stdio.h>
int main( )
{
    int suite = 1 ;
    switch ( suite ) ;
    {
        case 0 ;
            printf ( "Club\n" ) ;
        case 1 ;
            printf ( "Diamond\n" ) ;
    }
    return 0 ;
}
```

```c
# include <stdio.h>
int main( )
{
    int temp ;
    scanf ( "%d", &temp ) ;
    switch ( temp )
    {
        case ( temp <= 20 ) :
            printf ( "Oooooohhhh! Damn cool!\n" ) ;
        case ( temp > 20 && temp <= 30 ) :
            printf ( "Rain rain here again\n" ) ;
        case ( temp > 30 & temp <= 40 ) :
            printf ( "Wish I am on Everest\n" ) ;
        default :
            printf ( "Good old Nagpur weather\n" ) ;
    }
    return 0 ;
}
```

(c) # include <stdio.h>
int main()
{
    float a = 3.5 ;
    switch ( a )
    {
    case 0.5 :
        printf ( "The art of C\n" ) ; break ;
    case 1.5 :
        printf ( "The spirit of C\n" ) ; break ;
    case 2.5 :
        printf ( "See through C\n" ) ; break ;
    case 3.5 :
        printf ( "Simply C\n" ) ;
    }
    return 0 ;
}

(d) # include <stdio.h>
int main()
{
    int a = 3, b = 4, c ;
    c = b - a ;
    switch ( c )
    {
    case 1 | 2 :
        printf ( "God give me a chance to change things\n" ) ;
        break ;

    case a | | b :
        printf ( "God give me a chance to run my show\n" ) ;
        break ;
    }
    return 0 ;
}

## [C] Write a program to find the grace marks for a student using switch. The user should enter the class obtained by the student and the number of subjects he has failed in. Use the following logic :-

- If the student gets first class and the number of subjects he failed in is greater than 3, then he does not get any grace. Otherwise the grace is of 5 marks per subject.

- If the student gets second class and the number of subjects he failed in is greater than 2, then he does not get any grace. Otherwise the grace is of 4 marks per subject.

- If the student gets third class and the number of subjects he failed in is greater than 1, then he does not get any grace. Otherwise the grace is of 5 marks.

- One more form of decision making can be done using switch - case - default

- This should be used when we are to find out whether a variable or an expression has one of the several possible values

- switch should not be used for checking ranges or for a yes / no problem

- General form :

```
switch ( expression ) → use constant or variable expression
{
case constant expression : → use only constant expression
...
case constant expression :
...
default :
...
}
```

- If a case fails, control jumps to the next case

- If a case is satisfied, then all statements below it up to } of switch are executed

- Usually a break is used at the end of statements in each case

- break takes the control out of the switch

- Continue DOES NOT take the control to the beginning of the switch

- Order in which cases are written does not matter

- Default case is optional

- cases in a switch must always be unique

- switch can be used with int, long int, char

- switch cannot be used with float, double

- switch works faster than a series of ifs

- switch is popularly used in menu driven programs to check which choice from the menu has been made by the user

- goto keyword can take the control from any place to any other place within the function

- goto should be used only in a situation where we wish to break out of the innermost loop in a nested loop system

- As far as possible, goto should be avoided since it is difficult to keep track of the control when multiple gotos are used

- exit( ) - function - Terminates program execution

- # include <stdlib.h> for exit( ) to work

## 8 Functions

![](img/b89c7894022dcee44acd869c71d258b6_143_0.png)

> > Think modern, think of functions...

If you wish, you can write all the statements in a program within main( ). But that would be a stupid way of writing a program. Programming can be done more smartly using functions. How? Well this chapter has the answer...

## Contents

- What Is a Function
  - Why Use Functions
- Passing Values between Functions
- Order of Passing Arguments
- Using Library Functions
- One Dicey Issue
- Return Type of Function
- Programs
- Exercises
- KanNotes

A computer program (except for the simplest one) cannot handle all the tasks by itself. Instead, it requests other program-like entities—called 'functions' in C—to get its tasks done. In this chapter, we will study these functions. We will look at a variety of features of these functions, starting with the simplest one and then working towards those that demonstrate the power of C functions.

## What is a Function?

A function is a self-contained block of statements that performs a coherent task of some kind. Let us now look at a simple program that introduces us to the idea of a C function

```
#include <stdio.h>
void message(); /* function prototype declaration */
int main()
{
    message(); /* function call */
    printf( "Cry, and you stop the monotony\n" );
    return 0;
}
void message() /* function definition */
{
    printf( "Smile, and the world smiles with you...\n" );
}
```

And here's the output...

Smile, and the world smiles with you...
Cry, and you stop the monotony!

Here, we have defined two functions—main() and message(). In fact, we have used the word message at three places in the program. Let us understand the meaning of each.

The first is the function prototype declaration and is written as:

```
void message();
```

This prototype declaration indicates that message() is a function which after completing its execution does not return any value. This 'does not return any value' is indicated using the keyword void. It is necessary to declare the prototype of every function that we intend to define in the program.

## The second usage of message is...

```
void message()
{
    printf("Smile, and the world smiles with you...\n");
}
```

This is the function definition. In this definition right now we are having only printf(), but we can also use if, for, while, switch, etc., within it.

## The third usage is...

```
message();
```

Here the function message() is being called by main(). When we call the message() function, control passes to the function message(). The activity of main() is temporarily suspended; it falls asleep while the message() function wakes up and goes to work. When the message() function runs out of statements to execute, the control returns to main(), which comes to life again and begins executing its code at the exact point where it left off. Thus, main() becomes the 'calling' function, whereas message() becomes the 'called' function.

If you have grasped the concept of 'calling' a function, you are prepared for a call to more than one function. Consider the following example:

```
#include <stdio.h>
void italy() ;
void brazil() ;
void argentina() ;
int main()
{
    printf ( "I am in main\n" ) ;
    italy() ;
    brazil() ;
    argentina() ;
    return 0 ;
}
void italy()
{
    printf ( "I am in italy\n" ) ;
}
void brazil()
