might not look as you want. Avoiding tabs does not mean that you can't use the Tab key on your keyboard. A good editor gives you the option to replace tabs with spaces (in this case, 4 spaces).

A space follows the keywords if, for, while, and do. The keyword else has the privilege of having one before and one after it if curly braces are used. I write if (condition) on its own line and the statement(s) to execute on the next following line(s) as follows

```
if (x < 0)
    z = 25;

if (y > 2) {
    z = 10;
    x = 100;
    p++;
}
```

instead of the following method

```
if (x < 0) z = 25;
if (y > 2) {z = 10; x = 100; p++;}
```

There are two reasons for this method. The first is that I like to keep the decision portion separate from the execution statement(s). The second reason is consistency with the method I use for while, for, and do statements.

switch statements are treated as any other conditional statement. Note that the case statements are lined up with the case label. The important point here is that switch statements must be easy to follow. cases should also be separated from one another.

```
if (x > 0) {
    y = 10;
    z = 5;
}
```

```
if (z < LIM) {
    x = y + z;
    z = 10;
} else {
    x = y - z;
    z = -25;
}
```