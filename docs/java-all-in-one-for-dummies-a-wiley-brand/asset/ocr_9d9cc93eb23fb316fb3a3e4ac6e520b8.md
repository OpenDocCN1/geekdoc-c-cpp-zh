With an Or operator, however, you can do the same thing with a compound condition:

```
```
if ((salesTotal < 1000.0) || (salesClass == 3))
    commissionRate = 0.0;
```
```

To evaluate the expression for this if statement, Java first evaluates the expressions on either side of the | operator. Then, if at least one of these expressions is true, the whole expression is true. Otherwise the expression is false.

In most cases, you should use the Conditional Or operator (||) instead of the regular Or operator (|), like this:

```
```
if ((salesTotal < 1000.0) || (salesClass == 3))
    commissionRate = 0.0;
```
```

Like the Conditional And operator (&&), the Conditional Or operator stops evaluating as soon as it knows what the outcome is. Suppose that the sales total is $5000. Then there's no need to evaluate the second expression. Because the first expression evaluates to true and only one of the expressions needs to be true, Java can skip the second expression. If the sales total is $5,000, of course, the second expression must be evaluated.

As with the And operators, you should use the regular Or operator only if your program depends on some side effect of the second expression, such as work done by a method call.

# ## Using the ^ operator

The ^ operator performs what in the world of logic is known as an Exclusive Or, commonly abbreviated as Xor. It returns true if one — and only one — of the two subexpressions is true. If both expressions are true, or if both expressions are false, the ^ operator returns false.

Most programmers don't bother with the ^ operator because it's pretty confusing. My feelings won't be hurt if you skip this section.

Put another way, the ^ operator returns true if the two subexpressions have different results. If they have the same result, it returns false.

Suppose that you're writing software that controls your model railroad set, and you want to find out whether two switches are set in a dangerous position that might allow a collision. If the switches are represented by simple integer variables named switch1 and switch2, and 1 means the track is switched to the left and 2 means the track is switched to the right, you could easily test them like this: