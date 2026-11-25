[1] We add % as a Token.
[2] We define a meaning for %.

We know the meaning of % for integer operands. For example:

```
> 2%3;
> 2
> 3%2;
> 1
> 5%3;
> 2
```

But how should we handle operands that are not integers? Consider:

```
> 6.7%3.3;
```

What should be the resulting value? There is no perfect technical answer. However, modulo is often defined for floating-point operands. In particular, x%y can be defined as x%y=x-y*int(x/y), so that 6.7%3.3=6.7-3.3*int(6.7/3.3), that is, 0.1. This is easily done using the standard-library function fmod() (floating-point modulo) (PPP2,§24.8). We modify term() to include

```
case '%':
{
    double d = primary();
    if (d == 0)
        error("%:divide by zero");
    left = fmod(left,d);
    t = ts.get();
    break;
}
```

Alternatively, we can prohibit the use of % on a floating-point argument. We check if the floating-point operands have fractional parts and give an error message if they do. The problem of ensuring int operands for % is a variant of the narrowing problem (§2.9), so we could solve it using narrow (§7.4.7):

```
case '%':
{
    int i1 = narrow_int(left);
    int i2 = narrow_int(primary());
    if (i2 == 0)
        error("%: divide by zero");
    left = i1%i2;
    t = ts.get();
    break;
}
```

For a simple calculator, either solution will do.

# 6.6 Cleaning up the code

We have made several changes to the code. They are, we think, all improvements, but the code is beginning to look a bit messy. Now is a good time to review the code to see if we can make it clearer and shorter, add and improve comments, etc. In other words, we are not finished with the