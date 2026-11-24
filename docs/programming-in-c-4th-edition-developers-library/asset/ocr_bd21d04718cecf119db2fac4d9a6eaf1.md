```
}
int main (void)
{
    printf ("squareRoot (2.0) = %f\n", squareRoot (2.0));
    printf ("squareRoot (144.0) = %f\n", squareRoot
            (144.0));
    printf ("squareRoot (17.5) = %f\n", squareRoot (17.5));
    return 0;
}
```

# Program 7.8 Output

Click here to view code image

```
squareRoot (2.0) = 1.414216
squareRoot (144.0) = 12.000000
squareRoot (17.5) = 4.183300
```

The actual values that are displayed by running this program on your computer system might differ slightly in the less significant digits.
The preceding program requires a detailed analysis. The absoluteValue () function is defined first. This is the same function that was used in Program 7.7.
Next, you find the squareRoot () function. This function takes one argument named x and returns a value of type float. Inside the body of the function, two local variables named epsilon and guess are defined. The value of epsilon, which is used to determine when to end the iteration process, is set to .00001. You can change epsilon to an even smaller value.
The smaller the value of epsilon, the more accurate the result will be, but a smaller value will also take more time to calculate the result. The value of your guess at the square root of the number is initially set to 1.0. These initial values are assigned to these two variables each time that the function is called.
After the local variables have been declared, a while loop is set up to perform the iterative calculations. The statement that immediately follows the while condition is repetitively executed as long as the absolute difference between guess^2 and x is greater than or equal to epsilon. The expression
guess * guess - x
is evaluated and the result of the evaluation is passed to the absoluteValue function. The result returned by the absoluteValue function is then compared against the value of epsilon. If the value is greater than or equal to epsilon, the desired accuracy of the square root has not yet been obtained. In