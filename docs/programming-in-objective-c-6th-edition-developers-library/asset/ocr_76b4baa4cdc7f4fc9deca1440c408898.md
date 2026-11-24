```
void calculateTriangularNumber (int n)
{
    int i, triangularNumber = 0;

    for ( i = 1; i <= n; ++i )
        triangularNumber += i;

    NSLog (@"Triangular number %i is %i", n, triangularNumber);
}

int main (int argc, char * argv[])
{
    @autoreleasepool {
        calculateTriangularNumber (10);
        calculateTriangularNumber (20);
        calculateTriangularNumber (50);
    }

    return 0;
}
```

# Program 13.4 Output

Click here to view code image

```
Triangular number 10 is 55
Triangular number 20 is 210
Triangular number 50 is 1275
```

The first line of the calculateTriangularNumber function is this:

Click here to view code image

```
void calculateTriangularNumber (int n)
```

It tells the compiler that calculateTriangularNumber is a function that returns no value (the keyword void) and that it takes a single argument, called n, which is an int. Note again that you can't put the argument type inside parentheses, as you are accustomed to doing when you write methods.

The opening curly brace indicates the beginning of the function's definition. Because you want to calculate the nth triangular number, you must set up a variable to store the value of the triangular number as it is being calculated. You also need a variable to act as your loop index. The variables TriangularNumber and i are defined for these purposes and are declared to be of type int. You define and initialize these variables in the same manner that you defined and initialized your variables inside the main routine in previous programs.

Local variables in functions behave the same way they do in methods: If an initial value is given to a variable inside a function, that initial value is assigned to the variable each time the function is called. And if using Automatic Reference Counting (ARC), note that local object variables are also by default initialized to zero each time a function (or method) is called.

Variables defined inside a function (as in methods) are known as automatic local variables because they are automatically “created” each time the function is called and their values are local to the function.