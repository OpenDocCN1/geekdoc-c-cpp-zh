```
if(x>y)
{
    if(x>z)
    {
        printf("x is greatest\n");
    }
    else
    {
        printf("z is greatest\n");
    }
}
else
{
    if(y>z)
    {
        printf("y is greatest");
    }
    else
    {
        printf("z is greatest");
    }
}
```

Test the correctness of the program by giving a different set of values for x, y and z.

> The output of the program for one set of values is given below:
> enter three unequal integers
> 908 231 907
> x is greatest

Look at the example. It uses multiple nesting of if...else.

Take care to see that every opening brace has a corresponding closing brace. It is better to indent the braces as shown in the example so that no mistake is committed. Take care to see that else matches with the corresponding if and each opening brace { matches with a corresponding closing brace }; if either an opening { or closing } is extra, then an error will result.

# COMBINING WITH LOGICAL OPERATORS

In the above examples we have been checking one condition at a time. It would be better if we could check more than one condition at a time using logical operators (discussed in Chapter 5) for combining more than one condition.

In the above example, we concluded that
if x>y and if x>z, then x is the greatest.

We will represent the same as
if ((x>y) && (x>y))
printf("x is greatest");