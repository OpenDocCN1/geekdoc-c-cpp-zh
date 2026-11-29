![](bbox=[0.14, 0.14, 0.79, 0.26])

Figure 10.1: if and else statement flow of execution

Except that is really the same as:

```
```
if (breadType == 10)
    ovenFanOn = true;

ovenTemp = 350;
```
```

Now the baker is upset because every loaf is being cooked wrong except bread of type 10! What you really meant was:

```
```
if (breadType == 10)
{
    ovenFanOn = true;
    ovenTemp = 350;
}
```
```

Here's another bear trap that you'll likely hit:

```
```
if (breadType == 9);
    ovenFanOn = true;
```
```

It is still valid syntax, but the expression after the if statement is an empty expression. An empty expression does nothing, and so now every bread type will have the fan on, which is not what the baker wanted.

# ## 10.1.2 Using else

An else statement may be placed after an if statement, and any time the expression inside the parentheses following the if is not true, the code inside the else