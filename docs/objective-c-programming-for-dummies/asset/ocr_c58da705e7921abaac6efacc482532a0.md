So, it's time to find out more about loops. You'll use three kinds of loops:

+   - The for loop
+   - The while loop
+   - The do while loop

# ## The for loop

In Chapter 7, I introduce you to loops with the for in loop, which enables you to take each entry in an array and do something with it until you run out of entries in the array:

```
for (NSNumber * aTransaction in europeTransactions) {
    [europeBudget spendDollars: aTransaction];
}
```

The for in loop is a special case of something more general called a for loop.

A very simple for loop looks like this:

```
for (int i = 1; i < 4; i++) {
    NSLog(@"i = %i", i );
}
```

This results in

```
i = 1
i = 2
i = 3
```

The for loop repeats a set of statements for a specific number of times. In the example, you have only one statement:

```
NSLog(@"i = %i", i );
```

But you can have as many as you want.

for loops use a variable as a counter to determine how many times to repeat the loop. In this case, the counter is i.

The easiest way to think of the for loop is that when it reaches the brace at the end, it jumps back up to the beginning of the loop, which checks the condition again and decides whether to repeat the block one more time or stop repeating it and move on to the next statement after the block.