
## FIGURE 3.20
Function with Input Arguments and One Result

![](img/944e01ebbdc28f505e9d5f582696b394_159_0.png)

## FIGURE 3.21 Functions find_circum and find_area

```
/*
 * Computes the circumference of a circle with radius r.
 *
 * Pre: r is defined and is > 0.
 *
 * PI is a constant macro representing an approximation of pi.
 */
double
find_circum(double r)
{
   return (2.0 * PI * r);
}

/*
 * Computes the area of a circle with radius r.
 *
 * Pre: r is defined and is > 0.
 *
 * PI is a constant macro representing an approximation of pi.
 *
 * Library math.h is included.
 */
double
find_area(double r)
{
   return (PI * pow(r, 2));
}
```

Each function heading begins with the word double, indicating that the function result is a real number. Both function bodies consist of a single return statement. When either function executes, the expression in its return statement is evaluated and returned as the function result. If PI is the constant macro 3.14159, calling function find_circum causes the expression 2.0 * 3.14159 * r to be evaluated. To evaluate this expression, C substitutes the actual argument used in the function call for the formal parameter r.

For the function call below

```
radius = 10.0;
circum = find_circum(radius);
```

the actual argument, radius, has a value of 10.0, so the function result is 62.8318 (2.0 * 3.14159 * 10.0). The function result is assigned to circum. Figure 3.22 illustrates the function execution.

The function call to find_area

```
area = find_area(radius);
```

causes C to evaluate the expression 3.14159 * pow(r, 2), where pow is a library function (part of math.h) that raises its first argument to the power indicated by its second argument (pow(r, 2) computes r^2). When radius is 10.0, pow returns 100.0 and find_area returns a result of 314.159, which is assigned to area. This example shows that a user-defined function can call a C library function.

## Function Definition (Input Arguments and Single Result)

SYNTAX: function interface comment
type
frame ( formal parameter declaration list )
{
    local variable declarations
    executable statements
}

(continued)

```
EXAMPLE: /*
 * Finds the cube of its argument.
 * Pre: n is defined.
 */
 int
 cube(int n)
 {
     return (n * n * n);
 }
```

INTERPRETATION: The function interface comment is described in the next Program Style display. The next two lines are the function heading, which specifies the function name, fname, and the type of the result returned, ftype. It also indicates the names and types of the formal parameters in the formal parameter declaration list. Note that the lines of the heading do not end in semicolons. The braces enclose the function body. The type of any additional variables needed should be declared in the local variable declarations. The executable statements describe the data manipulation that the function performs on the parameters and local variables in order to compute the result value. Execution of a return statement causes the function to return control to the statement that called it. The function returns the value of the expression following return as its result.

Note: Use void as the formal parameter declaration list to indicate that a function has no arguments. The parentheses around the expression that follows return are not required.

## Program Style Function Interface Comment

The block comment and heading that begin each function in Fig. 3.21 contain all the information required in order to use the function. The function interface block comment begins with a statement of what the function does. Then the line * Pre: n is defined.

- precondition a condition assumed to be true before a function call

describes the condition that should be true before the function is called; this condition is known as the precondition. You will also want to include a statement describing the condition that must be true after the function completes execution, if some details of this postcondition are not included in the initial statement of the function's purpose.

- postcondition a condition assumed to be true after a function executes

We recommend that you begin all function definitions in this way. The function interface comment combined with the heading (or prototype) provides valuable documentation to other programmers who might want to reuse your functions in a new program without reading the function code.

## Functions with Multiple Arguments

Functions find_area and find_circum each have a single argument. We can also define functions with multiple arguments.

### EXAMPLE 3.6

Function scale (Fig. 3.23) multiplies its first argument (a real number) by 10 raised to the power indicated by its second argument (an integer). For example, the function call scale(2.5, 2) returns the value 250.0 (2.5 × 10²). The function call scale(2.5, –2) returns the value 0.025 (2.5 × 10⁻²).

In function scale, the statement scale_factor = pow(10, n); calls function pow to raise 10 to the power specified by the second formal parameter n. Local variable scale_factor, defined only during the execution of the function, stores this value. The return statement defines the function result as the product of the first formal parameter, x, and scale_factor.

Figure 3.24 shows a very simple main function written to test function scale. The prototype for function scale is

double scale(double x, int n);

## FIGURE 3.23 Function scale

```
/*
 * Multiplies its first argument by the power of 10 specified
 * by its second argument.
 * Pre: x and n are defined and math.h is included.
 */
double
scale(double x, int n)
{
   double scale_factor; /* local variable */
   scale_factor = pow(10, n);

   return (x * scale_factor);
}
```

## FIGURE 3.24 Testing Function scale

```
/*
 * Tests function scale.
 *
 */
#include <stdio.h>         /* printf, scanf definitions */
#include <math.h>          /* pow definition */

/* Function prototype */

double scale(double x, int n);

int
main(void)
{
    double num_1;
    int num_2;

    /* Get values for num_1 and num_2 */
    printf("%s", "Enter a real number> ");
    scanf("%lf", &num_1);
    printf("%s", "Enter an integer> ");
    scanf("%d", &num_2);

    /* Call scale and display result. */
    printf("Result of call to function scale is %f\n",
           scale(num_1, num_2));       actual arguments

    return (0);
}

double
scale(double x, int n)
{
    double scale_factor;    /* local variable - 10 to power n */

    scale_factor = pow(10, n);

    return (x * scale_factor);
}
```

Enter a real number> 2.5
Enter an integer> -2
Result of call to function scale is 0.025

The printf statement calls function scale and displays the function result after it is returned. The arrows drawn in Fig. 3.24 show the information flow between the two actual arguments and formal parameters. To clarify the information flow, we omitted the function interface comment. The argument list correspondence is shown below.

| Actual Argument | corresponds to | Formal Parameter |
|-----------------|----------------|------------------|
| num_1           |                | x                |
| num_2           |                | n                |

## Argument List Correspondence

When using multiple-argument functions, you must be careful to include the correct number of arguments in the function call. Also, the order of the actual arguments used in the function call must correspond to the order of the formal parameters listed in the function prototype or heading.

Finally, if the function is to return meaningful results, assignment of each actual argument to the corresponding formal parameter must not cause any loss of information. Usually, you should use an actual argument of the same data type as the corresponding formal parameter, although this is not always essential. For example, the <math.h> library description indicates that both parameters of the function pow are of type double. Function scale calls pow with two actual arguments of type int. This call does not cause a problem because there is no loss of information when an int is assigned to a type double variable. If you pass an actual argument of type double to a formal parameter of type int, loss of the fractional part of the actual argument would likely lead to an unexpected function result. Next, we summarize these constraints on the number, order, and type (not) of input arguments.

- The number of actual arguments used in a call to a function must be the same as the number of formal parameters listed in the function prototype.
- The order of arguments in the lists determines correspondence. The first actual argument corresponds to the first formal parameter, the second actual argument corresponds to the second formal parameter, and so on.
- Each actual argument must be of a data type that can be assigned to the corresponding formal parameter with no unexpected loss of information.

## The Function Data Area

Each time a function call is executed, an area of memory is allocated for storage of that function's data. Included in the function data area are storage cells for its formal parameters and any local variables that may be declared in the function. The function data area is always lost when the function terminates; it is recreated empty (all values undefined) when the function is called again.
