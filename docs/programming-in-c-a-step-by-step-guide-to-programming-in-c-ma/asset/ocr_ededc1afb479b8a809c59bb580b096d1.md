structure. Strictly speaking, a **for loop** doesn't have to have a “control variable” at all; the three expressions can be anything, although the loop will make the most sense if they are related and together form the expected initialize, test, increment sequence.

The powers-of-two example using **for** is:

```
int x;
for(x = 2; x < 1000; x = x * 2)
    printf("%d\n", x);
```

There is no earth-shaking or fundamental difference between the **while** and for **loops**. In fact, given the general for loop for(expr1; expr2; expr3) statement you could usually rewrite it as a while loop, moving the initialize and increment expressions to statements before and within the loop: expr1; while(expr2) { statement expr3; }

Similarly, given the general while loop while(expr) statement you could rewrite it as a for loop: for(; expr; ) statement