```
count [ 10 ]
```

At this point, when we check our Boolean expression, it is false, since count, which is 10, is NOT less than NUM_TIMES. Thus, we exit the loop and continue to the statement return 0, which terminates the program.

In general, after examining this program in detail it should be fairly clear that we can execute any set of statements a set number of times using the same general construct:

```
int count = 0;
while (count < NUM_TIMES) {
    // Insert code to be repeated here.
    count = count + 1;
}
```

where NUM_TIMES is set to however many times the code block is to be repeated.

# I love C Programming with a Twist

Imagine that instead of just outputting the same string each time, we would like to print our list as a numbered list. Namely, the first couple lines of output would read:

+   1. I love C Programming!
+   2. I love C Programming!

A very minor adjustment has to be made in our program. In fact, we can simply make the following slight change to the printf statement:

```
printf("%d. I love C Programming!\n", count++);
```

The key idea is that now, since we have an expression based on a variable in this line, on different loop iterations, something slightly different will print. In particular, the very first time through, count will be 0. The expression count+1 evaluates to 1 and this is exactly what gets printed.

Note that simply putting down the expression count+1 in the printf DOES NOT actually change the value of count. Rather, count stays at 0, but instead of printing count, we print a value that is one greater than the current value of count. The statement

```
count = count + 1;
```

in the following line is still needed to actually change count.