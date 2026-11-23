Next, each time a value is chosen for flip, we need to check if it is 1 or 2. If the resulting value of flip is 1, we will consider this to be “heads.” In this case, we will display “heads” to the console and increment our heads variable by 1:

```
for (int count = 1; count <= total; count = count + 1)
{
    flip = int( random(1, 3) );
    if (flip == 1)
    {
        println("heads");
        heads = heads + 1;
    }
}
```

![](bbox=[0.63, 0.2, 0.7, 0.265])

Otherwise, the value assigned to flip is 2, which we consider to be “tails.” In this case, we will display “tails” to the console and increment our tails variable by 1:

```
for (int count = 1; count <= total; count = count + 1)
{
    flip = int( random(1, 3) );
    if (flip == 1)
    {
        println("heads");
        heads = heads + 1;
    }
    else // flip is 2
    {
        println("tails");
        tails = tails + 1;
    }
}
```

![](bbox=[0.63, 0.45, 0.7, 0.515])

![](bbox=[0.63, 0.59, 0.7, 0.655])

Because we are nesting an if-else statement inside the for statement, it is important to keep our curly braces aligned and indented appropriately. We can also add a comment identifying the curly brace closing the for statement:

```
for (int count = 1; count <= total; count = count + 1)
{
    flip = int( random(1, 3) );
    if (flip == 1)
    {
        println("heads");
        heads = heads + 1;
    }
}
```