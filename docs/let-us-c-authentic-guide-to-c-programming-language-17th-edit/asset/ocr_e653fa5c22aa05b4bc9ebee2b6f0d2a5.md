```
sal = 9000 ;
else if ( g == 'T' && yos < 10 && qual == 1 )
bonus = 1000 ;
else if ( g == 'P' && yos == 0 || qual == 0 )
bonus = 0000 ;
printf( "Bonus of Employee = %d\n", bonus );
return 0 ;
}
```

I hope you can follow the implementation of this program on your own.

# The ! Operator

The third logical operator is the NOT operator, written as !. This operator reverses the result of the expression it operates on. So if the expression evaluates to true, then applying ! operator to it results into a flase. Vice versa, if the expression evaluates to false, then applying ! to it makes it true. Here is an example showing use of ! operator.

```
if ( y < 10 )
```

If y is less than 10, the result will be false, since ( y < 10 ) is true.

The NOT operator is often used to reverse the logical value of a single variable, as in the expression

```
if ( ! flag )
```

This is another way of saying:

```
if ( flag == 0 )
```

Figure 4.2 summarizes the working of all the three logical operators.

| x | y | !x | !y | x && y | x || y |
|---|---|---|---|---|---|
| False | False | True | True | False | False |
| False | True | True | False | False | True |
| True | False | False | True | False | True |
| True | True | False | False | True | True |