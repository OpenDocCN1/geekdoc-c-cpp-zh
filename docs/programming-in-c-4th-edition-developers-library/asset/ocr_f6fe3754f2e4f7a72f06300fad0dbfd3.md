```
triangularNumber);
}

int main (void)
{
    calculateTriangularNumber (10);
    calculateTriangularNumber (20);
    calculateTriangularNumber (50);

    return 0;
}
```

# Program 7.4 Output

```
Triangular number 10 is 55
Triangular number 20 is 210
Triangular number 50 is 1275
```

# Function Prototype Declaration

The function calculateTriangularNumber () requires a bit of explanation. The first line of the function:

Click here to view code image

```
void calculateTriangularNumber (int n)
```

is called the function prototype declaration. It tells the compiler that calculateTriangularNumber () is a function that returns no value (the keyword void) and that takes a single argument, called n, which is an int. The name that is chosen for an argument, called its formal parameter name, as well as the name of the function itself, can be any valid name formed by observing the naming rules outlined in Chapter 3, “Variables, Data Types, and Arithmetic Expressions,” for forming variable names. For obvious reasons, you should choose meaningful names.

After the formal parameter name has been defined, it can be used to refer to the argument anywhere inside the body of the function.

The beginning of the function’s definition is indicated by the opening curly brace. Because you want to calculate the nth triangular number, you have to set up a variable to store the value of the triangular number as it is being calculated. You also need a variable to act as your loop index. The variables triangularNumber and i are defined for these purposes and are declared to be of type int. These variables are defined and initialized in the same manner that you defined and initialized your variables inside the main routine in previous programs.