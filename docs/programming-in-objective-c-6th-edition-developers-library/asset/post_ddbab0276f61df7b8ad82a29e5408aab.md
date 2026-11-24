

// Program to illustrate pointers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int count = 10, x;
        int *intPtr;

        intPtr = &count;
        x = *intPtr;

        NSLog (@"count = %i, x = %i", count, x);
    }
    return 0;
}

### Program 13.11 Output

count = 10, x = 10

The variables count and x are declared to be integer variables in the normal fashion. On the next line, the variable intPtr is declared to be of type “pointer to int.” Note that you can combine the two lines of declarations into a single line:

```
int count = 10, x, *intPtr;
```

Next, the address operator is applied to the variable count, which has the effect of creating a pointer to this variable, which the program then assigns to the variable intPtr.

Execution of the next statement in the program

```
x = *intPtr;
```

proceeds as follows: The indirection operator tells the Objective-C system to treat the variable intPtr as containing a pointer to another data item. This pointer is then used to access the desired data item, whose type is specified by the declaration of the pointer variable. Because you told the compiler when you declared the variable that intPtr points to integers, the compiler knows that the value referenced by the expression *intPtr is an integer. Also, because you set intPtr to point to the variable count in the previous program statement, this expression indirectly accesses the value of count.

Program 13.12 illustrates some interesting properties of pointer variables. This program uses a pointer to a character.

### Program 13.12

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        char c = 'Q';
        char *charPtr = &c;

        NSLog (@"%c %c", c, *charPtr);

        c = '/';
        NSLog (@"%c %c", c, *charPtr);

        *charPtr = '(';
        NSLog (@"%c %c", c, *charPtr);
    }
    return 0;
}
```

### Program 13.12 Output

```
Q Q
//
((
```

The character variable c is defined and initialized to the character 'Q'. In the next line of the program, the variable charPtr is defined to be of type “pointer to char,” meaning that whatever value is stored inside this variable should be treated as an indirect reference (pointer) to a character. Notice that you can assign an initial value to this variable in the normal fashion. The value you assign to charPtr in the program is a pointer to the variable c, which is obtained by applying the address operator to the variable c. (Note that this initialization would have generated a compiler error had c been defined after this statement because a variable must always be declared before its value can be referenced in an expression.)

The declaration of the variable charPtr and the assignment of its initial value could have been equally expressed in two separate statements, as follows

```
char *charPtr;
charPtr = &c;
```

(and not by the statements

```
char *charPtr;
*charPtr = &c;
```

as might be implied from the single line Declaration).

Remember that the value of a pointer in Objective-C is meaningless until it is set to point to something.

The first NSLog call simply displays the contents of the variable c and the contents of the variable referenced by charPtr. Because you set charPtr to point to the variable c, the value displayed is the contents of c, as verified by the first line of the program’s output.

In the next line of the program, the character '/' is assigned to the character variable c. Because charPtr still points to the variable c, displaying the value of *charPtr in the subsequent NSLog call correctly displays this new value of c at the terminal. This is an important concept. Unless the value of charPtr changes, the expression *charPtr always accesses the value of c. Therefore, as the value of c changes, so does the value of *charPtr.

The previous discussion can help you understand how the program statement that appears next in the program works. We mentioned that unless charPtr were changed, the expression *charPtr would always reference the value of c. Therefore, in the expression

```
*charPtr = '(';
```

the left parenthesis character is being assigned to c. More formally, the character '(' is assigned to the variable that charPtr points to. You know that this variable is c because you placed a pointer to c in charPtr at the beginning of the program.

The previous concepts are the key to your understanding of pointer operation. Review them at this point if they still seem a bit unclear.

## Pointers and Structures

You have seen how to define a pointer to point to a basic data type such as an int or a char. But you can also define a pointer to point to a structure. Earlier in this chapter, you defined your date structure as follows:

```
struct date
{
 int month;
 int day;
 int year;
 };
```

Just as you defined variables to be of type struct date, as in

```
struct date todaysDate;
```

you can define a variable to be a pointer to a struct date variable:

```
struct date *datePtr;
```

You can then use the variable datePtr, as just defined, in the expected fashion. For example, you can set it to point to todaysDate with the following assignment statement:

```
datePtr = &todaysDate;
```

After such an assignment, you can indirectly access any of the members of the date structure that datePtr points to in the following way:

```
(*datePtr).day = 21;
```

This statement sets the day of the date structure pointed to by datePtr to 21. The parentheses are required because the structure member operator period (.) has higher precedence than the indirection operator asterisk (*) .

To test the value of month stored in the date structure that datePtr points to, you can use a statement such as this:

```
if ( (*datePtr).month == 12 )
```

Pointers to structures are so often used that the language has a special operator. The structure pointer operator ->, which is a hyphen followed by the greater-than sign, permits expressions that would otherwise be written as

```
(*x).y
```

to be more clearly expressed as

```
x->y
```

So, you can conveniently write the previous if statement as follows:

```
if ( datePtr->month == 12 )
```

...

We rewrote Program 13.10, the first program to illustrate structures, using the concept of structure pointers. Program 13.13 presents this program.

### Program 13.13

Click here to view code image

```
// Program to illustrate structure pointers
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        struct date
        {
            int month;
            int day;
            int year;
        } ;

        struct date today, *datePtr;

        datePtr = &today;
        datePtr->month = 9;
        datePtr->day = 25;
        datePtr->year = 2014;

        NSLog (@"Today's date is %i/%i/%.2i.",
            datePtr->month, datePtr->day, datePtr->year % 100);
    }
    return 0;
}
```

### Program 13.13 Output

Today's date is 9/25/14.

## Pointers, Methods, and Functions

You can pass a pointer as an argument to a method or function in the normal fashion, and you can have a function or method return a pointer as its result. When you think about it, that’s what your `alloc` and `init` methods have been doing all along—returning pointers. We cover that in more detail at the end of this chapter.

Now consider Program 13.14.

### Program 13.14

Click here to view code image

```
// Pointers as arguments to functions
#import <Foundation/Foundation.h>

void exchange (int *pint1, int *pint2)
{
    int temp;

    temp = *pint1;
    *pint1 = *pint2;
    *pint2 = temp;
}

int main (int argc, char * argv[])
{
    @autoreleasepool {
        void exchange (int *pint1, int *pint2);
        int i1 = -5, i2 = 66, *p1 = &i1, *p2 = &i2;

        NSLog (@"i1 = %i, i2 = %i", i1, i2);
        exchange (p1, p2);
        NSLog (@"i1 = %i, i2 = %i", i1, i2);

        exchange (&i1, &i2);
        NSLog (@"i1 = %i, i2 = %i", i1, i2);
    }
    return 0;
}
```

### Program 13.14 Output

```
i1 = -5, i2 = 66
i1 = 66, i2 = -5
i1 = -5, i2 = 66
```

The purpose of the `exchange` function is to interchange the two integer values that its two arguments point to. The local integer variable `temp` is used to hold one of the integer values while the exchange is made. Its value is set equal to the integer that `pint1` points to. The integer that `pint2` points to is then copied into the integer that `pint1` points to, and the value of `temp` is then stored in the integer that `pint2` points to, thus making the exchange complete.

The `main` routine defines integers `i1` and `i2` with values of -5 and 66, respectively. Two integer

