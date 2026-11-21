If the argument is not factorable, the original input argument will be returned unmmoded.

The subs function will substitute a value for a symbolic variable in an expression. For example,

```
>> myexp = x^3 + 3 + x^2 - 2
myexp =
x^3 + 3 * x^2 - 2
>> subs(myexp,3)
ans =
52
```

If there are multiple variables in the expression, one will be chosen by default for the substitution (in this case, x), or the variable for which the substitution is to be made can be specified:

```
>> syms a b x
> varexp = a * x^2 + b * x;
>> subs(varexp,3)
ans =
9 * a + 3 * b
```

```
>> subs(varexp,'a',3)
ans =
3 * x^2 + b * x
```

With symbolic math, MATLAB works by default with rational numbers, meaning that results are kept in fractional forms. For example, performing the addition 1/3 + 1/2 would normally result in a double value:

```
>> 1/3 + 1/2
ans =
0.8333
```

However, by making the expression symbolic, the result is symbolic also. Any numeric function (e.g., double) could change that:

```
>> sym(1/3 + 1/2)
ans =
5/6
>> double(ans)
ans =
0.8333
```

The numden function will separately return the numerator and denominator of a symbolic expression:

```
>> sym(1/3 + 1/2)
ans =
5/6
```