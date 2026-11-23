The **for** loop in C++, however, is considerably more general than the earlier examples suggest. The general form of the **for** loop pattern is

```
for (init; test; step) {
   statements
}
```

This code is equivalent to the following while statement

```
init;
while (test) {
   statements
   step;
}
```

The code fragment specified by *init*, which is typically a variable declaration, runs before the loop begins and is most often used to initialize an index variable. For example, if you write

```
for (int i = 0; . . .
```

the loop will begin by setting the index variable i to 0. If the loop begins

```
for (int i = -7; . . .
```

the variable i will start as -7, and so on.

The *test* expression is a conditional test written exactly like the test in a **while** statement. As long as the test expression is **true**, the loop continues. Thus, the loop

```
for (int i = 0; i < n; i++)
```

begins with i equal to 0 and continues as long as i is less than n, which turns out to represent a total of n cycles, with i taking on the values 0, 1, 2, and so forth, up to the final value n-1. The loop

```
for (int i = 1; i <= n; i++)
```

begins with i equal to 1 and continues as long as i is less than or equal to n. This loop also runs for n cycles, with i taking on the values 1, 2, and so forth, up to n.

The *step* expression indicates how the value of the index variable changes from cycle to cycle. The most common form of step specification is to increment the index variable using the ++ operator, but this is not the only possibility. For