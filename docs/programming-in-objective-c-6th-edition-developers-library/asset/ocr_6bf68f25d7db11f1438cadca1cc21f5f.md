Static local variables are declared with the keyword `static`, retain their values through function calls, and have default initial values of 0.

The value of a local variable can be accessed only by the function in which the variable is defined. Its value cannot be directly accessed from outside the function.

Returning to our program example, after the local variables have been defined, the function calculates the triangular number and displays the results at the terminal. The closed brace then defines the end of the function.

Inside the `main` routine, the value `10` is passed as the argument in the first call to `calculateTriangularNumber`. Execution then transfers directly to the function where the value `10` becomes the value of the formal parameter `n` inside the function. The function then calculates the value of the 10th triangular number and displays the result.

The next time `calculateTriangularNumber` is called, the argument `20` is passed. In a similar process, as described earlier, this value becomes the value of `n` inside the function. The function then calculates the value of the 20th triangular number and displays the answer.

# Returning Function Results

As with methods, a function can return a value. The type of value returned with the `return` statement must be consistent with the return type declared for the function. A function declaration that starts like this

Click here to view code image

```
float kmh_to_mph (float km_speed)
```

begins the definition of a function `kmh_to_mph`, which takes one `float` argument called `km_speed` and returns a floating-point value. Similarly,

```
int gcd (int u, int v)
```

defines a function called `gcd` with integer arguments `u` and `v` and returns an integer value.

Let's rewrite the greatest common divisor algorithm used in Program 5.7 in function form. The two arguments to the function are the two numbers whose greatest common divisor (gcd) you want to calculate (see Program 13.5).

# Program 13.5

Click here to view code image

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
```