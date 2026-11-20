
- Functions are a group of instructions achieving some goal
- Why create functions:
  - 1) Better complexity management - Easy to Design, Easy to Debug
  - 2) Provide reuse mechanism - Avoids rewriting same code repeatedly
- Types of functions:
  - 1) Library – printf(), scanf(), pow()
  - 2) User-defined – main()

Rules for building both are same

- Three things should be done while creating a function:
  - 1) Function definition
  - 2) Function call
  - 3) Function prototype declaration
- General form:

```
return-type function-name ( type arg1, type arg2, type arg3 )
{
    statement1 ; statement2 ;
    return (variable/constant/expression) ; => can return only 1 value
}
```

- A C program is a collection of one or more functions
- If a C program contains 1 function, its name is main()
- If it contains > 1 function, then one of them must be main()
- Execution of any C program always begins with main()
- Function names in a program must be unique
- Any function can call any other function
- Functions can be defined in any order

- More the function calls, slower the execution
- If values are passed to a function, the function must collect it while defining it
- Arguments passed to a function are called actual arguments
- Arguments received by a function are called formal arguments
- Actual & Formal arguments must match in Number, Order and Type
- Actual arguments can be constants / variables / expressions
- Formal arguments must be variables
- Nested calls are legal. Ex : a = sin ( cos ( b ) );
- Call within an expression is legal. Ex. : a = sin ( b ) + cos ( c );
- The error “Unresolved external” usually means there is a mistake in the function name spelling
- return ( s ) ; - Returns control & value
- return ; - Returns only control
- If value is returned from a function, we can choose to ignore it
- To ensure that no value is returned from a function, use void as the return-type in function definition and its prototype declaration
- A function by default returns an integer value. If we do not specifically return an integer value then a garbage integer value would be returned
- A function can return a non-integer value. The type of value must be suitably mentioned in the function definition and its prototype declaration as in :

```
float area ( float r ); /* function prototype declaration */
```

```
float area ( float r ) /* function definition */
```

```
{ .. }
```

## 9 Pointers

![](img/b89c7894022dcee44acd869c71d258b6_163_0.png)

> "Know pointers, will travel..."

When you set out on a journey and reach an important milestone, you visit a temple and thank God. Pointer is such a milestone in your journey of learning C programming. Once you know it, it will open totally new vistas for you. This chapter will show you how...

### Contents

- Call by Value and Call by Reference
- An Introduction to Pointers
- Back to Function Calls
- Conclusions
- Programs
- Exercises
- KanNotes

Which feature of C do beginners find most difficult to understand? The answer is easy: pointers. Other languages have pointers but few use them as frequently as C does. This chapter is devoted to pointers and their usage in function calls. Let us begin with the function calls.

### Call by Value and Call by Reference

By now, we are well familiar with how to call functions. But, if you observe carefully, whenever we called a function and passed something to it we have always passed the ‘values’ of variables or expressions to the called function. Such function calls are called ‘calls by value’. The examples of call by value are shown below:

```
sum = calsum ( a, b, c );
f = factr ( a );
```

Instead of passing the value of a variable, we can pass the location number (also called address) of the variable to a function. Such a call is known as ‘call by reference’. To understand ‘call by reference’ and its utility, we must first equip ourselves with knowledge of a concept called ‘pointers’.

### An Introduction to Pointers

The difficulty beginners have with pointers has much to do with the pointer terminology than the actual concept. So in our discussion of pointers, we will try to understand pointers in terms of programming concepts that we already know.

Consider the declaration,

```
int i = 3 ;
```

This declaration tells the C compiler to:

- (a) Reserve space in memory to hold the integer value.
- (b) Associate the name i with this memory location.
- (c) Store the value 3 at this location.

We may represent i's location in memory by the memory map shown in Figure 9.1. We can see that the computer has selected memory location 65524 as the place to store the value 3. The location number 65524 is not a number to be relied upon, because some other time the computer may choose a different location for storing the value 3. The important point is, i's address in memory is a number.

![](img/b89c7894022dcee44acd869c71d258b6_166_0.png)

Figure 9.1

We can print this address number through the following program:

```
#include <stdio.h>
int main( )
{
    int i = 4 ;
    printf ( "\nAddress of i = %u", &i ) ;
    printf ( "\nValue of i = %d", i ) ;
    printf ( "\nValue of i = %d", *( &i ) ) ;
    return 0 ;
}
```

The output of the above program would be:

```
Address of i = 65524
Value of i = 3
Value of i = 3
```

The '&' used in the first printf() is 'address of' operator. The expression &i returns the address of the variable i, which in this case happens to be 65524. Since 65524 represents an address, there is no question of a sign being associated with it. Hence it is printed out using %u, which is a format specifier for printing an unsigned integer. We have been using the '&' operator all the time in the scanf() statement.

The other pointer operator available in C is '*', called 'value at address' operator. It is being used in the third printf(). It gives the value stored at address 65524, which is 3. The 'value at address' operator is also called 'indirection' operator.

Note that printing the value of '*(&i)' is same as printing the value of i.

The expression &i gives the address of the variable i. This address can be collected in a variable, by saying,

```
j = &i;
```

Figure 9.2 shows the memory map of i and j.

![](img/b89c7894022dcee44acd869c71d258b6_167_0.png)

Figure 9.2

As you can see, i's value is 3 and j's value is i's address. Since j is a variable that contains the address of i, it is declared as,

```
int *j;
```

This declaration tells the compiler that j will be used to store the address of an integer value. In other words, j points to an integer. How do we justify the usage of * in this declaration? For this, let us go by the meaning of *. It stands for 'value at address'. Thus, int *j would mean, the value at the address stored in j is an int. Here is a program that demonstrates these relationships.

```
#include <stdio.h>
main()
{
int i = 3 ;
int *j ;
j = &i ;
printf ( "Address of i = %u\n", &i ) ;
printf ( "Address of i = %u\n", j ) ;
printf ( "Address of j = %u\n", &j ) ;
printf ( "Value of j = %u\n", j ) ;
printf ( "Value of i = %d\n", i ) ;
printf ( "Value of i = %d\n", *( &i ) ) ;
printf ( "Value of i = %d\n", *j ) ;
return 0 ;
}
```

The output of the above program would be:

```
Address of i = 65524
Address of j = 65524
Address of k = 65522
Value of i = 65524
Value of j = 3
Value of k = 3
Value of i = 3
```

Work through the above program carefully, taking help of the memory locations of i and j shown in Figure 9.2. This program summarizes everything that we have discussed so far. If you don't understand the program's output, or the meanings of &i, &j, *i and *j (&i and &i), re-read the last few pages. Everything we say about pointers from here onwards will depend on your understanding these expressions thoroughly.

Look at the following declarations:

```
int *alpha ;
float *ch ;
char *s ;
```

Here, alpha, ch and s are declared as pointer variables, i.e., variables that hold addresses. Remember that, addresses (location nos.) are always going to be whole numbers, therefore, pointers always contain whole numbers.

The declaration float *s does not mean that s is going to contain a floating-point value. What it means is, s is going to contain the address of a floating-point value. Similarly, char *ch means that ch is going to contain the address of a char value.

The concept of pointers has been further extended in the following program.

```
#include <stdio.h>
int main( )
{
    int i = 3, *j, **k ;
    j = &i ;
    k = &j ;
}
```
