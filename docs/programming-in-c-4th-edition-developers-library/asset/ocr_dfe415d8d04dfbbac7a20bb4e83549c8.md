# Automatic Local Variables

Variables defined inside a function are known as *automatic local* variables because they are automatically “created” each time the function is called, and because their values are local to the function. The value of a local variable can only be accessed by the function in which the variable is defined. Its value cannot be accessed by any other function. If an initial value is given to a variable inside a function, that initial value is assigned to the variable *each time* the function is called.

When defining a local variable inside a function, it is more precise in C to use the keyword `auto` before the definition of the variable. An example of this is as follows:

Click here to view code image

```
auto int i, triangularNumber = 0;
```

Because the C compiler assumes by default that any variable defined inside a function is an automatic local variable, the keyword `auto` is seldom used, and for this reason it is not used in this book.

Returning to the program example, after the local variables have been defined, the function calculates the triangular number and displays the results. The closing brace then defines the end of the function.

Inside the `main()` routine, the value 10 is passed as the argument in the first call to `calculateTriangularNumber()`. Execution is then transferred directly to the function where the value 10 *becomes the value of the formal parameter n* inside the function. The function then proceeds to calculate the value of the 10th triangular number and display the result.

The next time that `calculateTriangularNumber()` is called, the argument 20 is passed. In a similar process, as described earlier, this value becomes the value of `n` inside the function. The function then proceeds to calculate the value of the 20th triangular number and display the answer at the terminal.

For an example of a function that takes more than one argument, rewrite the greatest common divisor program (Program 4.7) in function form. The two arguments to the function are the two numbers whose greatest common divisor (*gcd*) you want to calculate. See Program 7.5.

Program 7.5 Revising the Program to Find the Greatest Common Divisor

Click here to view code image

```
/* Function to find the greatest common divisor
of two nonnegative integer values */
```