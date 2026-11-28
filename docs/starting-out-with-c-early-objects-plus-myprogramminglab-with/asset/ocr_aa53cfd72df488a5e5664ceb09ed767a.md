Connecting multiple statements with commas is allowed in the initialization and update expressions, but not in the test expression. If you wish to combine multiple expressions in the test expression, you must use the && or || operators.

Here is an example of a for loop header that does this:

```
for (int count = 1; count <= 10 && moreData; count++)
```

This loop will execute only as long as count <= 10 and Boolean variable moreData is true. As soon as either of these conditions becomes false, the loop will be exited.

# Omitting the for Loop's Expressions or Loop Body

Although it is generally considered bad programming style to do so, one or more of the for loop's expressions, or even its loop body, can be omitted.

The initialization expression may be omitted from inside the for loop's parentheses if it has already been performed or if no initialization is needed. Here is an example a loop with the initialization being performed prior to the loop:

```
int num = 1;
for ( ; num <= maxValue; num++)
    cout << num << " " << (num * num) << endl;
```

The update expression may be omitted if it is being performed elsewhere in the loop or if none is needed. Although this type of code is not recommended, the following for loop works just like a while loop:

```
int num = 1;
for ( ; num <= maxValue; )
{
    cout << num << " " << (num * num) << endl;
    num++;
}
```

It is also possible, though not recommended, to write a for loop that has no formal body. In this case, all the work of the loop is done by statements in the loop header. Here is an example that displays the numbers from 1 to 10. The combined increment operation and cout statement in the update expression perform the work of each iteration.

```
for (number = 1; number <= 10; cout << number++);
```

![](bbox=[0.122, 0.682, 0.162, 0.712])

# Checkpoint

+   5.7 What three expressions appear inside the parentheses of the for loop's header?

+   5.8 You want to write a for loop that displays "I love to program" 50 times. Assume that you will use a counter variable named count.
+   A) What initialization expression will you use?
+   B) What test expression will you use?
+   C) What update expression will you use?
+   D) Write the loop.

+   5.9 What will each of the following program segments display?
+   A) for (int count = 0; count < 6; count++)
+       cout << count + count << " ";
+   B) for (int value = -5; value < 5; value++)
+       cout << value << " " << ";"