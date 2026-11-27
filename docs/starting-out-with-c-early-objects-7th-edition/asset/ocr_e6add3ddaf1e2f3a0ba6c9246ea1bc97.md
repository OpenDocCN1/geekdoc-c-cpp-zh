```
end;
```

The loop's update expression increments both the x and y variables.

```
x++, y++;
```

The output produced by this loop is:

+   1 plus 1 equals 2
+   2 plus 2 equals 4
+   3 plus 3 equals 6
+   4 plus 4 equals 8
+   5 plus 5 equals 10

Connecting multiple initialization statements with commas works well in the initialization and update expressions, but do not try to connect multiple expressions this way in the test expression. If you wish to combine multiple expressions in the test expression, you must use the && or || operators.

# Omitting the for Loop's Expressions or Loop Body

Although it is generally considered bad programming style to do so, one or more of the for loop's expressions, or even its loop body, can be omitted.

The initialization expression may be omitted from inside the for loop's parentheses if it has already been performed or if no initialization is needed. Here is an example of a loop with the initialization being performed prior to the loop:

```
int sum = 0;
for ( ; sum < sentinel; sum++)
    sum += num;
```

The update expression may be omitted if it is being performed elsewhere in the loop or if none is needed. Although this type of code is not recommended, the following for loop works just