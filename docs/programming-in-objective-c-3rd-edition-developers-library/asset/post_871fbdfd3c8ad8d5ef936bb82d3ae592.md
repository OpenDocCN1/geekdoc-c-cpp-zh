
Whereas in mathematics the notation Mij is used, in Objective-C the equivalent notation is as follows:

```
M[i] [j]
```

Remember, the first index number refers to the row number, whereas the second index number references the column. Therefore, the statement

```
sum = M[0] [2] + M[2] [4];
```

adds the value contained in row 0, column 2 (which is -3) to the value contained in row 2, column 4 (which is 14) and assigns the result of 11 to the variable sum.

Two-dimensional arrays are declared the same way that one-dimensional arrays are; thus,

```
int M [4] [5];
```

declares the array M to be a two-dimensional array consisting of 4 rows and 5 columns, for a total of 20 elements. Each position in the array is defined to contain an integer value.

Two-dimensional arrays can be initialized in a manner analogous to their one-dimensional counterparts. When listing elements for initialization, the values are listed by row. Brace pairs are used to separate the list of initializers for one row from the next. Thus, to define and initialize the array M to the elements listed in the preceding table, you can use a statement such as the following:

```
int M [4] [5] = {
{ 10, 5, -3, 17, 82 },
{ 9, 0, 0, 8, -7 },
{ 32, 20, 1, 0, 14 },
{ 0, 0, 8, 7, 6 }
};
```

Pay particular attention to the syntax of the previous statement. Note that commas are required after each brace that closes off a row, except in the case of the last row. The use of the inner pairs of braces is actually optional. If these aren't supplied, initialization proceeds by row. Therefore, the previous statement could also have been written as follows:

```
int M [4] [5] = {
10, 5, -3, 17, 82, 9, 0, 0, 8, -7, 32, 20, 1, 0, 14, 0, 0, 8, 7, 6 };
```

As with one-dimensional arrays, the entire array need not be initialized. A statement such as the following initializes only the first three elements of each row of the matrix to the indicated values:

```
int M [4] [5] = {
{ 10, 5, -3 },
{ 9, 0, 0 },
{ 32, 20, 1 },
{ 0, 0, 8 }
};
```

The remaining values are set to 0. Note that, in this case, the inner pairs of braces are required to force the correct initialization. Without them, the first two rows and the first two elements of the third row would have been initialized instead. (Verify for yourself that this would be the case.)

## Functions

The NSLog routine is an example of a function that you have used in every program so far. Indeed, every program also has used a function called main. Let's go back to the first program you wrote (Program 2.1), which displayed the phrase "Programming is fun." at the terminal:

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSLog (@"Programming is fun.");
    [pool drain];
    return 0;
}
```

This function, called printMessage, produces the same output:

```
void printMessage (void)
{
    NSLog (@"Programming is fun.");
}
```

The first line of a function definition tells the compiler four things about the function:

- Who can call it
- The type of value it returns
- Its name
- The number and type of arguments it takes

The first line of the printMessage function definition tells the compiler that printMessage is the name of the function and that it returns no value (the first use of the keyword void). Unlike methods, you don't put the function's return type inside a set of parentheses. In fact, you get a compiler error message if you do.

After telling the compiler that printMessage doesn't return a value, the second use of the keyword void says that it takes no arguments.

Recall that main is a specially recognized name in the Objective-C system that always indicates where the program is to begin execution. There always must be a main. So you can add a main function to the preceding code to end up with a complete program, as shown in Program 13.3.

## Program 13.3

```
#import <Foundation/Foundation.h>

void printMessage (void)
{
    NSLog (@"Programming is fun.");
}

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    printMessage ();
    [pool drain];

    return 0;
}
```

## Program 13.3 Output

Programming is fun.

Program 13.3 consists of two functions: printMessage and main. As mentioned earlier, the idea of calling a function is not new. Because printMessage takes no arguments, you call it simply by listing its name followed by a pair of open and close parentheses.

## Arguments and Local Variables

In Chapter 5, “Program Looping,” you developed programs for calculating triangular numbers. Here you define a function to generate a triangular number and call it, appropriately enough, calculateTriangularNumber. As an argument to the function, you specify which triangular number to calculate. The function then calculates the desired number and displays the results. Program 13.4 shows the function to accomplish the task and a main routine to try it.

## Program 13.4

```
#import <Foundation/Foundation.h>

// Function to calculate the nth triangular number

void calculateTriangularNumber (int n)
{
    int i, triangularNumber = 0;

    for ( i = 1; i <= n; ++i )
        triangularNumber += i;

    NSLog (@"Triangular number %i is %i", n, triangularNumber);
}

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    calculateTriangularNumber (10);
    calculateTriangularNumber (20);
    calculateTriangularNumber (50);

    [pool drain];
    return 0;
}
```

## Program 13.4 Output

```
Triangular number 10 is 55
Triangular number 20 is 210
Triangular number 50 is 1275
```

The first line of the calculateTriangularNumber function is this:

```
void calculateTriangularNumber (int n)
```

It tells the compiler that calculateTriangularNumber is a function that returns no value (the keyword void) and that it takes a single argument, called n, which is an int. Note again that you can’t put the argument type inside parentheses, as you are accustomed to doing when you write methods.

The opening curly brace indicates the beginning of the function’s definition. Because you want to calculate the nth triangular number, you must set up a variable to store the value of the triangular number as it is being calculated. You also need a variable to act as your loop index. The variables triangularNumber and i are defined for these purposes and are declared to be of type int. You define and initialize these variables in the same manner that you defined and initialized your variables inside the main routine in previous programs.

Local variables in functions behave the same way they do in methods: If an initial value is given to a variable inside a function, that initial value is assigned to the variable each time the function is called.

Variables defined inside a function (as in methods) are known as automatic local variables because they are automatically “created” each time the function is called and their values are local to the function.

Static local variables are declared with the keyword static, retain their values through function calls, and have default initial values of 0.

The value of a local variable can be accessed only by the function in which the variable is defined. Its value cannot be directly accessed from outside the function.

Returning to our program example, after the local variables have been defined, the function calculates the triangular number and displays the results at the terminal. The closed brace then defines the end of the function.

Inside the main routine, the value 10 is passed as the argument in the first call to calculateTriangularNumber. Execution then transfers directly to the function where the value 10 becomes the value of the formal parameter n inside the function. The function then calculates the value of the 10th triangular number and displays the result.

The next time calculateTriangularNumber is called, the argument 20 is passed. In a similar process, as described earlier, this value becomes the value of n inside the function. The function then calculates the value of the 20th triangular number and displays the answer.

## Returning Function Results

As with methods, a function can return a value. The type of value returned with the return statement must be consistent with the return type declared for the function. A function declaration that starts like this

```
float kmh_to_mph (float kmh_speed)
```

begins the definition of a function kmh_to_mph, which takes one float argument called kmh_speed and returns a floating-point value. Similarly,

```
int gcd (int u, int v)
```

defines a function called gcd with integer arguments u and v and returns an integer value. Let's rewrite the greatest common divisor algorithm used in Program 5.7 in function form. The two arguments to the function are the two numbers whose greatest common divisor (gcd) you want to calculate (see Program 13.5).

## Program 13.5

```
#import <Foundation/Foundation.h>
// This function finds the greatest common divisor of two
// nonnegative integer values and returns the result
int gcd (int u, int v)
{
    int temp;
    while ( v != 0 )
    {
        temp = u % v;
        u = v;
        v = temp;
    }
    return u;
}
main ()
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int result;
```
