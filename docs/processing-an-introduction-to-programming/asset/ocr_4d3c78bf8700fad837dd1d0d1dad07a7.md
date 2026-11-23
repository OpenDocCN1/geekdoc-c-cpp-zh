```
while (count <= 5)
{
    println(count);
    count = count + 1;
}
```

Third, inside the loop, the value of the counting variable is changed in such a way that the loop condition eventually becomes false, thereby ending the loop:

```
int count;
count = 1;
while (count <= 5)
{
    println(count);
    count = count + 1;
}
```

Here, we see another example of an assignment statement that has the same variable (count) on both sides of the assignment operator (=).

```
count = count + 1;
```

Let's look closer at the action of this statement. The initial value of count is 1. We can visualize this as

![](bbox=[0.43, 0.54, 0.56, 0.58])

As always, an expression on the right-hand side of the assignment operator (=) is evaluated first:

```
count = (count + 1);
```

Again, you may enclose this expression in parentheses if you find that makes this kind of assignment statement easier to understand:

```
count = (count + 1);
```

As the evaluation of this expression begins, a copy of the current value of count is retrieved. We can visualize this as

![](bbox=[0.28, 0.8, 0.72, 0.85])

The expression on the right-hand side now essentially becomes

```
count = (1 + 1);
```