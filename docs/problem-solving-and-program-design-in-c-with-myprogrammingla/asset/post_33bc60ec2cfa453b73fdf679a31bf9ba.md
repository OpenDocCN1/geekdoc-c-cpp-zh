
## FIGURE 6.3 Function Separate

```c
/*
 * Separates a number into three parts: a sign (+, -, or blank),
 * a whole number magnitude, and a fractional part.
 *
void
separate(double num, /* input - value to be split */
         char *signp, /* output - sign of num */
         int *wholep, /* output - whole number magnitude of num */
         double *fracp) /* output - fractional part of num */
{
    double magnitude; /* local variable - magnitude of num */

    /* Determines sign of num */
    if (num < 0)
        *signp = '-';
    else if (num == 0)
        *signp = ' ';
    else
        *signp = '+';

    /* Finds magnitude of num (its absolute value) and
       separates it into whole and fractional parts */
    magnitude = fabs(num);
    *wholep = floor(magnitude);
    *fracp = magnitude - *wholep;
}
```

## EXAMPLE 6.3

Function separate in Fig. 6.3 finds the sign, whole number magnitude, and fractional parts of its first parameter. In our previous examples, all the formal parameters of a function represent inputs to the function from the calling function. In function separate, however, only the first formal parameter, num, is an input; the other three formal parameters—signp, wholep, and fracp—are output parameters, used to carry multiple results from function separate back to the function calling it. Note that output parameters are declared as pointers. Figure 6.4 illustrates the function as a box with one input and three outputs.

## FIGURE 6.4 Diagram of Function separate with Multiple Results

![](img/944e01ebbdc28f505e9d5f582696b394_344_0.png)

Let's focus for a moment on the heading of the function in Fig. 6.3.

```
void
separate(double num, /* input - value to be split */
             char *signp, /* output - sign of num */
             int *wholep, /* output - whole number magnitude
                            of num */
             double *fracp) /* output - fractional part of num */
```

The actual argument value passed to the formal parameter num is used to determine the values to be sent back through signp, wholep, and fracp. Notice that in Fig. 6.3 the declarations of these output parameters in the function heading have asterisks before the parameter names denoting that they are pointers. The assignment statements in the function use indirection reference to send back the function results. The function type is void as it is for functions returning no result, and the function body does not include a return statement to send back a single value, as we saw in earlier functions.

The declaration char *signp tells the compiler that output parameter signp will contain the address of a type char variable. Another way to express the idea that signp is the address of a type char variable is to say that the parameter signp is a pointer to a type char variable. Similarly, the output parameters wholep and fracp are pointers to variables of types int and double. We have chosen names for these output parameters that end in the letter “p” because they are all pointers.

## FIGURE 6.5 Program That Calls a Function with Output Arguments

```
1. /*
2. * Demonstrates the use of a function with input and output parameters.
3. */
4.
5. #include <stdio.h>
6. #include <math.h>
void separate(double num, char *signp, int *wholep, double *fracp);

int
main(void)
{
    double value; /* input - number to analyze */
    char sn; /* output - sign of value */
    int whl; /* output - whole number magnitude of value */
    double fr; /* output - fractional part of value */

    /* Gets data */
    printf("Enter a value to analyze> ");
    scanf("%lf", &value);

    /* Separates data value into three parts */
    separate(value, &sn, &whl, &fr);

    /* Prints results */
    printf("Parts of %.4f\n sign: %c\n", value, sn);
    printf(" whole number magnitude: %d\n", whl);
    printf(" fractional part: %.4f\n", fr);

    return (0);
}

/*
 * Separates a number into three parts: a sign (+, -, or blank),
 * a whole number magnitude, and a fractional part.
 * Pre: num is defined; signp, wholep, and fracp contain addresses of memory
 * cells where results are to be stored
 * Post: function results are stored in cells pointed to by signp, wholep, and
 * fracp
 */
void
separate(double num, /* input - value to be split */
         char *signp, /* output - sign of num */
         int *wholep, /* output - whole number magnitude of num */
         double *fracp) /* output - fractional part of num */
{
    double magnitude; /* local variable - magnitude of num */

    /* Determines sign of num */
    if (num < 0)
        *signp = '-';
    else if (num == 0)
        *signp = ' ';
    else
        *signp = '+';

    /* Finds magnitude of num (its absolute value) and separates it into
       whole and fractional parts */
    magnitude = fabs(num);
    *wholep = floor(magnitude);
    *fracp = magnitude - *wholep;
}
```

Enter a value to analyze> 35.817
Parts of 35.817
sign: +
whole number magnitude: 35
fractional part: 0.8170

but pre- and postconditions have been added to its block comment. The calling function must declare variables in which function `separate` can store the multiple results it computes. Function `main` in our example declares three variables to receive these results—a type `char` variable `sn`, a type `int` variable `whl`, and a type `double` variable `fr`. Notice that no values are placed in these variables prior to the call to function `separate`, for it is the job of `separate` to define their values.

Figure 6.6 shows the data areas of `main` and `separate` as they are set up by the function call statement.

```
separate(value, &sn, &whl, &fr);
```

This statement causes the number stored in the actual argument `value` to be copied into the input parameter `num` and the addresses of the arguments `sn`, `whl`, and `fr` to be stored in the corresponding output parameters `signp`, `wholep`, and `fracp`. The small numbers in color represent possible actual addresses in memory. Since it makes no difference to our program which specific cells are used, we draw an arrow from `signp` to `sn`. Note that the use of the address-of operator `&` on the actual arguments `sn`, `whl`, and `fr` is essential. If the operator `&` were omitted, we would be passing to `separate` the *values* of `sn`, `whl`, and `fr`, information that is worthless from the perspective of `separate`. The only way `separate` can store values in `sn`, `whl`, and `fr` is if it knows where to find them in memory. The purpose of separate with regard to its second, third, and fourth arguments is comparable to the purpose of the library function scanf with regard to all of its arguments except the first (the format string).

In addition to the fact that the values of the actual output arguments in the call to separate are useless, these values are also data types that do not match the types of the corresponding formal parameters. Table 6.2 shows the effect of the address-of operator & on the data type of a reference. You see that in general if a reference x is of type “whatever-type,” the reference &x is of type “pointer to whatever-type,” that is, “whatever-type *.”

## TABLE 6.2 Effect of & Operator on the Data Type of a Reference

| Declaration | Data Type of x | Data Type of &x |
|---|---|---|
| char x | char | char * (pointer to char) |
| int x | int | int * (pointer to int) |
| double x | double | double * (pointer to double) |

So far, we have examined how to declare simple output parameters in a function prototype and how to use the address-of operator & in a function call statement to pass pointers of appropriate types. Now we need to study how the function manipulates these pointers in order to send back multiple results. The statements in function separate that cause the return of results follow.

```
*signp = '-';
*signp = ' ';
*signp = '+';
*wholep = floor(magnitude);
*fracp = magnitude - *wholep;
```

In each case, the name of the formal parameter is preceded by the indirection operator *. Recall that when the unary * operator is applied to a reference that is of some pointer type, it has the effect of following the pointer referenced by its operand.

For the data pictured in Fig. 6.6, the statement

```
*signp = '+';
```

follows the pointer in signp to the cell that function main calls sn and stores in it the character '+'. The statement

```
*wholep = floor(magnitude);
```

follows the pointer in wholep to the cell called whl by main and stores the integer 35 there. Similarly, the statement

```
*fracp = magnitude - *wholep;
```

uses two indirect references: One accesses the value in main's local variable whl through the pointer wholep, and another accesses fr of main through the pointer fracp to give the final output argument the value 0.817.

## Meanings of * Symbol

We have now seen three distinct meanings of the symbol *. In Chapter 2, we studied its use as the binary operator meaning multiplication. Function separate introduces two additional meanings. The * in the declarations of the function's formal parameters are part of the names of the parameters' data types. These *s should be read as "pointer to." Thus the declaration

```
char *signp;
```

tells the compiler that the type of parameter signp is "pointer to char."

The * has a completely different meaning when it is used as the unary indirection operator in the function body. Here it means "follow the pointer." Thus, when used in a reference, *signp means follow the pointer in signp. Notice that the data type of the reference *signp is char, the data type of *wholep is int, and the data type of *fracp is double.
