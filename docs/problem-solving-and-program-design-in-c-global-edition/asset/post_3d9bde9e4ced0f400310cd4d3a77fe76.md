
### FIGURE 3.5 (continued)

```c
rim_area = PI * edge_radius * edge_radius -
PI * hole_radius * hole_radius;

/* Compute the weight of a flat washer. */
unit_weight = rim_area * thickness * density;
/* Compute the weight of the batch of washers. */
weight = unit_weight * quantity;

/* Display the weight of the batch of washers. */
printf("\nThe expected weight of the batch is %.2f", weight);
printf(" grams.\n");

return (0);
}
```

Inner diameter in centimeters> 1.2
Outer diameter in centimeters> 2.4
Thickness in centimeters> 0.1
Material density in grams per cubic centimeter> 7.87
Quantity in batch> 1000

The expected weight of the batch is 2670.23 grams.

### TESTING

To test this program, run it with inner and outer diameters such as 2 centimeters and 4 centimeters that lead to easy calculations for rim area (3 * PI square centimeters). You can verify that the program is computing the correct unit weight by entering 1 for quantity, and then verify that the batch weight is correct by running it for larger quantities.

## EXERCISES FOR SECTION 3.1

### Self-Check

- 1. Describe the problem inputs and outputs and write the algorithm for a program that computes an employee's gross salary given the hours worked and the hourly rate.

- 2. Write a preliminary version of the program from your solution to Self-Check Exercise 1. Show the declaration part of the program and the program comments corresponding to the algorithm and its refinements.

- 3. In computing gross salary, what changes should you make to extend the payroll algorithm in Self-Check Exercise 1 to include overtime hours to be paid at 1.5 times an employee's normal hourly rate? Assume that overtime hours are entered separately.

### Programming

- 1. Add refinements to the program outline that follows and write the final C program.

```c
/* Compute the sum and average of two numbers. */

#include <stdio.h> /* printf, scanf definitions */

int
main(void)
{
    double one, two, /* input - numbers to process */
           sum,      /* output - sum of one and two */
           average;  /* output - average of one and two */

    /* Get two numbers. */
    /* Compute sum of numbers. */
    /* Compute average of numbers. */
    /* Display sum and average. */

    return (0);
}
```

- 2. Write a complete C program for Self-Check Exercise 1.

- 3. Write a complete C program for the revised payroll algorithm developed in Self-Check Exercise 3.

- 4. Assume that flat washers are manufactured by stamping them out from a rectangular piece of material of uniform thickness. Extend the washer program to compute (a) the number of square centimeters of material needed to manufacture a specified quantity of flat washers and (b) the weight of the leftover material.

## 3.2 Library Functions

### Predefined Functions and Code Reuse

A primary goal of software engineering is to write error-free code. Code reuse, reusing program fragments that have already been written and tested whenever possible, is one way to accomplish this goal. Stated more simply, “Why reinvent the wheel?”

C promotes reuse by providing many predefined functions that can be used to perform mathematical computations. C's standard math library defines a function named sqrt that performs the square root computation. The function call in the assignment statement

![](img/e2e5ec857f54673e4aa2136a3f11f564_138_0.png)

activates the code for function sqrt, passing the argument x to the function. You activate a function by writing a function call. After the function executes, the function result is substituted for the function call. If x is 16.0, the assignment statement above is evaluated as follows:

- 1. x is 16.0, so function sqrt computes the \sqrt{16.0} or 4.0.
- 2. The function result, 4.0, is assigned to y.

A function can be thought of as a “black box” that receives one or more input values and automatically returns a single output value. Figure 3.6 illustrates this for the call to function sqrt. The value of x (16.0) is the function input, and the function result, or output, is \sqrt{16.0} (result is 4.0).

If w is 9.0, the assignment statement

```c
z = 5.7 + sqrt(w);
```

is evaluated as follows:

- 1. w is 9.0, so function sqrt computes the square root of 9.0, or 3.0.
- 2. The values 5.7 and 3.0 are added together.
- 3. The sum, 8.7, is stored in z.

### EXAMPLE 3.1

The program in Fig. 3.7 displays the square root of two numbers provided as input data (first and second) and the square root of their sum. To do so, it must call the C function sqrt three times:

### FIGURE 3.6

Function sqrt as a “Black Box”

![](img/e2e5ec857f54673e4aa2136a3f11f564_138_1.png)

```c
first_sqrt = sqrt(first);
second_sqrt = sqrt(second);
sum_sqrt = sqrt(first + second);
```

For the first two calls, the function arguments are variables (first and second). For the third call shows that a function argument can also be an expression (first + second). For all three calls, the result returned by function sqrt is assigned to a variable. Because of the definition of the standard sqrt function is found in the standard math library, the program begins with an additional #include directive.

If you look closely at the program in Fig. 3.7, you will see that each statement contains a call to a library function (printf, scanf, sqrt)—we have used C's pre-defined functions as building blocks to construct a new program.

### Use of Color to Highlight New Constructs

In Fig. 3.7, program lines that illustrate new constructs are in color, so that you can find them easily. We will continue to use color for this purpose in figures that contain programs.

### FIGURE 3.7 Square Root Program

```c
/*
 * Performs three square root computations
 */

#include <stdio.h> /* definitions of printf, scanf */
#include <math.h> /* definition of sqrt */

int
main(void)
{
    double first, second, /* input - two data values */
        first_sqrt, /* output - square root of first */
        second_sqrt, /* output - square root of second */
        sum_sqrt; /* output - square root of sum */

    /* Get first number and display its square root. */
    printf("Enter the first number> ");
    scanf("%lf", &first);
    first_sqrt = sqrt(first);
    printf("The square root of the first number is %.2f\n", first_sqrt);
```

### FIGURE 3.7 (continued)

```c
/* Get second number and display its square root. */
printf("Enter the second number> ");
scanf("%lf", &second);
second_sqrt = sqrt(second);
printf("The square root of the second number is %.2f\n", second_sqrt);
/* Display the square root of the sum of the two numbers. */
sum_sqrt = sqrt(first + second);
printf("The square root of the sum of the two numbers is %.2f\n",
       sum_sqrt);
return (0);
}
```

```
Enter the first number> 9.0
The square root of the first number is 3.00
Enter the second number> 16.0
The square root of the second number is 4.00
The square root of the sum of the two numbers is 5.00
```

### C Library Functions

Table 3.1 lists the names and descriptions of some of the most commonly used functions along with the name of the standard header file to #include in order to have access to each function. A complete list of standard library functions appears in Appendix B.

If one of the functions in Table 3.1 is called with a numeric argument that is not of the argument type listed, the argument value is converted to the required type before it is used. Conversions of type int to type double cause no problems, but a conversion of type double to type int leads to the loss of any fractional part, just as in a mixed-type assignment. For example, if we call the abs function with the type double value -3.47, the result returned is the type int value 3. For this reason, the library has a separate absolute value function (fabs) for type double arguments.

Most of the functions in Table 3.1 perform common mathematical computations. The arguments for log and log10 must be positive; the argument for sqrt cannot be negative. The arguments for sin, cos, and tan must be expressed in radians, not in degrees.
