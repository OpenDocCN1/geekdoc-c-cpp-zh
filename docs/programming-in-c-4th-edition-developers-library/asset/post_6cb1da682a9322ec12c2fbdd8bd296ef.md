
#define NO 0

defines the name NO and makes its subsequent use in the program equivalent to specifying the value 0. Therefore, the statement

```
gameOver = NO;
```

assigns the value of NO to gameOver, and the statement

```
if ( gameOver == NO ) ...
```

compares the value of gameOver against the defined value of NO. Just about the only place that you cannot use a defined name is inside a character string; so the statement

```
char *charPtr = "YES";
```

sets charPtr pointing to the string "YES" and not to the string "1".

A defined name is not a variable. Therefore, you cannot assign a value to it, unless the result of substituting the defined value is in fact a variable. Whenever a defined name is used in a program, whatever appears to the right of the defined name in the #define statement gets automatically substituted into the program by the preprocessor. It's analogous to doing a search and replace with a text editor; in this case, the preprocessor replaces all occurrences of the defined name with its associated text.

Notice that the #define statement has a special syntax: There is no equal sign used to assign the value 1 to YES. Furthermore, a semicolon does not appear at the end of the statement. Soon, you will understand why this special syntax exists. But first, take a look at a small program that uses the YES and NO defines as previously illustrated. The function isEven in Program 12.1 simply returns YES if its argument is even and NO if its argument is odd.

## Program 12.1 Introducing the #define Statement

Click here to view code image

```
#include <stdio.h>
#define YES 1
#define NO 0
// Function to determine if an integer is even
int isEven (int number)
{
    int answer;
    if ( number % 2 == 0 )
        answer = YES;
    else
        answer = NO;

    return answer;
}

int main (void)
{
    int isEven (int number);

    if ( isEven (17) == YES )
        printf ( "yes " );
    else
        printf ( "no " );

    if ( isEven (20) == YES )
        printf ( "yes\n" );
    else
        printf ( "no\n" );

    return 0;
}
```

## Program 12.1 Output

no yes

The #define statements appear first in the program. This is not required; they can appear _anywhere_ in the program. What is required is that a name be defined before it is referenced by the program. Defined names do not behave like variables: There is no such thing as a local define. After a name has been defined in a program, either inside or outside a function, it can subsequently be used _anywhere_ in the program. Most programmers group their #define statements at the beginning of the program (or inside an _include_ file¹) where they can be quickly referenced and shared by more than one source file.

1. Read on to learn how defines can be set up inside special files that you can include in your program.

The defined name NULL is frequently used by programmers to represent the null pointer.²

2. NULL is already defined on your system inside a file named <stdio.h>. Again, include files are discussed in more detail shortly.

By including a definition such as

```
#define NULL 0
```

in a program, you can then write more readable statements, such as

```
while ( listPtr != NULL )
...
```

to set up a while loop that will execute as long as the value of listPtr is not equal to the null pointer.

As another example of the use of a defined name, suppose you want to write three functions to find the area of a circle, the circumference of a circle, and the volume of a sphere of a given radius. Because all these functions need to use the constant π, which is not a particularly easy constant to remember, it makes sense to define the value of this constant once at the start of the program and then use this value where needed in each function.³

> 3. The identifier M_PI is already defined for you in the header file <math.h>. By including that file in your program, you can use it directly in your programs.

## Program 12.2 More on Working with Defines

Click here to view code image

```
/* Function to calculate the area and circumference of a
circle, and the volume of a sphere of a given radius */

#include <stdio.h>

#define PI 3.141592654

double area (double r)
{
    return PI * r * r;
}

double circumference (double r)
{
    return 2.0 * PI * r;
}

double volume (double r)
{
    return 4.0 / 3.0 * PI * r * r * r;
}

int main (void)
{
    double area (double r), circumference (double r),
    volume (double r);
    printf ("radius = 1: %.4f %.4f %.4f\n",
    area(1.0), circumference(1.0), volume(1.0));
    printf ("radius = 4.98: %.4f %.4f %.4f\n",
    area(4.98), circumference(4.98), volume(4.98));
    return 0;
}
```

## Program 12.2 Output

Click here to view code image

```
radius = 1: 3.1416 6.2832 4.1888
radius = 4.98: 77.9128 31.2903 517.3403
```

The symbolic name PI is defined as the value 3.141592654 at the beginning of
the program. Subsequent use of the name PI inside the area(),
circumference(), and volume() functions has the effect of causing its
defined value to be automatically substituted at the appropriate point.

Assignment of a constant to a symbolic name frees you from having to remember
the particular constant value every time you want to use it in a program.
Furthermore, if you ever need to change the value of the constant (if, perhaps,
you find out that you are using the wrong value; for example), you only have to
change the value in one place in the program: in the #define statement.
Without this approach, you would have to otherwise search throughout the
program and explicitly change the value of the constant whenever it was used.

You might have realized that all the #define statements you have seen so far
(YES, NO, NULL, and PI) have been written in capital letters. The reason this
is done is to visually distinguish a defined value from a variable. Some
programmers adopt the convention that all defined names be capitalized, so that
it becomes easy to determine when a name represents a variable and when it
represents a defined name. Another common convention is to prefix the defined
value with the letter k. In that case, the following characters of the name are not
capitalized. kMaximumValues and kSignificantDigits are two
examples of defined names that adhere to this convention.

## Program Extendability

Using a defined name for a constant value helps to make programs more readily
extendable. For example, when you define an array, you must specify the number
of elements in the array—either explicitly or implicitly (by specifying a list of
initializers). Subsequent program statements will likely use the knowledge of the number of elements contained inside the array. For example, if the array dataValues is defined in a program as follows:

```
float dataValues[1000];
```

there is a good chance that you will see statements in the program that use the fact that dataValues contains 1,000 elements. For instance, in a for loop

```
for ( i = 0; i < 1000; ++i )
```

... you would use the value 1000 as an upper bound for sequencing through the elements of the array. A statement such as

```
if ( index > 999 )
```

... might also be used in the program to test if an index value exceeds the maximum size of the array.

Now suppose that you had to increase the size of the dataValues array from 1,000 to 2,000 elements. This would necessitate changing all statements that used the fact that dataValues contained 1,000 elements.

A better way of dealing with array bounds, which makes programs easier to extend, is to define a name for the upper array bound. So, if you define a name such as MAXIMUM_DATAVALUES with an appropriate #define statement:

Click here to view code image

```
#define MAXIMUM_DATAVALUES 1000
```

you can subsequently define the dataValues array to contain MAXIMUM_DATAVALUES elements with the following program line:

Click here to view code image

```
float dataValues[MAXIMUM_DATAVALUES];
```

Statements that use the upper array bound can also make use of this defined name. To sequence through the elements in dataValues, for example, the for statement

Click here to view code image

```
for ( i = 0; i < MAXIMUM_DATAVALUES; ++i )
```

... could be used. To test if an index value is greater than the upper bound of the array, you could write

Click here to view code image
