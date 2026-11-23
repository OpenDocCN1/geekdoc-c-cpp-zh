# Caution: Only Two Semicolons!

Notice that in the first line of the for statement in our ForCount program, only two semicolons are used to separate the three required parts contained within the parentheses:

```
```
for (int count = 1; count <= 5; count = count + 1)
{
    println(count);
}
```
```

A semicolon is not used after the third part, and using one will cause an error:

```
```
for (int count = 1; count <= 5; count = count + 1);
{
    println(count);
}
```
```

Also, as in the case of the if and while statements, be careful not to put a semicolon at the end of the first line of the for statement:

```
```
for (int count = 1; count <= 5; count = count + 1);
{
    println(count);
}
```
```

# Avoiding Infinite Loops

It is important when using a for statement to avoid inadvertently creating an infinite loop. Given the initial value of the counting variable, the specified change in the counting variable that is made each time the loop is repeated must be such that the condition of the For statement eventually becomes false. Otherwise, an infinite loop will result.

![](bbox=[0.102, 0.71, 0.895, 0.74])

```
```
for (int count = 1; count <= 5; count = count + 1)
{
    println(count);
}
```
```

In the for statement in the current version of our ForCount program, the value of the loop variable starts at 1, and it increases by 1 each time the loop is repeated. Thus, we know that the value of the loop variable will eventually be greater than 5. At that point, the loop condition will become false, ending the repetition of the loop.