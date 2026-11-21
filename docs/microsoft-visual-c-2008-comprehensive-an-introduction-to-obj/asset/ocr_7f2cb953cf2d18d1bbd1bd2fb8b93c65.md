# # USING THE NOT OPERATOR

You use the **NOT operator**, which is written as an exclamation point (!), to negate the result of any Boolean expression. Any expression that evaluates as `true` becomes `false` when preceded by the NOT operator, and any `false` expression preceded by the NOT operator becomes `true`.

For example, suppose a monthly car insurance premium is $200 if the driver is younger than age 26 and $125 if the driver is age 26 or older. Each of the following `if` statements (which have been placed on single lines for convenience) correctly assigns the premium values.

```
if(age < 26) premium = 200; else premium = 125;
if((age < 26)) premium = 125; else premium = 200;
if(age >= 26) premium = 125; else premium = 200;
if((age >= 26)) premium = 200; else premium = 125;
```

The statements with the NOT operator are somewhat more difficult to read, particularly because they require the double set of parentheses, but the result is the same in each case. Using the NOT operator is clearer when the value of a Boolean variable is tested. For example, a variable initialized as `bool oldEnough = (age >= 25);` can become part of the relatively easy-to-read expression `if(!oldEnough)...`.

> > **NOTE** The NOT operator has higher precedence than the AND and OR operators. For example, suppose you have declared two Boolean variables named `ageOverMinimum` and `ticketsUnderMinimum`. The following expressions are evaluated in the same way:
> > `ageOverMinimum && !ticketsUnderMinimum`
> > `ageOverMinimum && !(ticketsUnderMinimum)`

> > **UPDATE** Augustus de Morgan was a 19th-century mathematician who originally observed the following:
> > `!(a && b) is equivalent to !a || !b`
> > `!(a || b) is equivalent to !a && !b`

T T F

# ## TWO TRUTHS AND A LIE: USING THE NOT OPERATOR

+   1. Assume `p`, `q`, and `r` are all Boolean variables that have been assigned the value `true`. After the following statement executes, the value of `p` is still `true`.
+      `p = !q || !r;`
+   
+   2. Assume `p`, `q`, and `r` are all Boolean variables that have been assigned the value `true`. After the following statement executes, the value of `p` is still `true`.
+      `p = !(q && !r);`
+   
+   3. Assume `p`, `q`, and `r` are all Boolean variables that have been assigned the value `true`. After the following statement executes, the value of `p` is still `true`.
+      `p = !(b || !r);`

The false statement is #2. `p` and `q` are all Boolean variables that have been assigned the value `true`. After `p = !(b || !r);` executes, the value of `p` is `false`. First `b` is evaluated as `true`, so the entire expression within the parentheses is `true`. The leading NOT operator reverses that result to `false` and assigns it to `p`.