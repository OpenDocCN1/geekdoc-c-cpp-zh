```
Program main()
{
   int months, days ;
   printf("Enter days\n") ;
   scanf("%d", &days) ;
   months = days / 30 ;
   days = days % 30 ;
   printf("Months = %d Days = %d", months, days) ;
}
```

Output
Enter days
265
Months = 8 Days = 25
Enter days
364
Months = 12 Days = 4
Enter days
45
Months = 1 Days = 15

# Fig. 3.1 Illustration of integer arithmetic

The variables months and days are declared as integers. Therefore, the statement `months = days/30;` truncates the decimal part and assigns the integer part to months. Similarly, the statement `days = days%30;` assigns the remainder part of the division to days. Thus the given number of days converted into an equivalent number of months and days and the result is printed as shown in the output.

# Real Arithmetic

An arithmetic operation involving only real operands is called real arithmetic. A real operand may assume values either in decimal or exponential notation. Since floating point values are rounded to the number of significant digits permissible, the final value is an approximate of the correct result. If x, y, and z are floats, then we will have:

```
x = 6.0/7.0 = 0.857143
y = 1.00/0.0 = 0.385838
z = -2.0/3.0 = -0.6666667
```

The operator % cannot be used with real operands.

# Mixed-mode Arithmetic

When one of the operands is real and the other is integer, the expression is called a mixed-mode arithmetic expression. If either operand is of the real type, then only the real operation is performed and the result is always a real number. Thus

```
15/10.0 = 1.5
```

whereas

```
15/10 = 1
```

More about mixed operations will be discussed later when we deal with the evaluation of expressions.

# 3.3 RELATIONAL OPERATORS

We often compare two quantities and depending on their relation, take certain decisions. For example, we may compare the age of two persons, or the price of two items, and so on. These Comparisons can be done with the help of relational operators. We have already used the symbol <, meaning less than. An expression such as

```
a < b or 1 < 20
```

containing a relational operator is termed as a relational expression. The value of a relational expression is either one or zero. It is one if the specified relation is true and zero if the relation is false. For example

but

```
10 < 20 is true
```

```
20 < 10 is false
```

C supports six relational operators in all. These operators and their meanings are shown in Table 3.2.

# Table 3.2 Relational Operators

| Operator | Meaning |
| :--- | :--- |
| < | is less than |
| <= | is less than or equal to |
| > | is greater than |
| >= | is greater than or equal to |
| == | is equal to |
| != | is not equal to |

A simple relational expression contains only one relational operator and takes the following form: