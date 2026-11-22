The sequence is as follows:

+   1. condition is evaluated. If it is true, execution within the block continues; otherwise, the loop ends and the next statement after the block is executed.

+   2. The Statement(s) to execute while the condition is true block is executed — It can be either a single statement or a block enclosed in braces { }.

+   3. The loop goes back to Step 1.

Notice that the Statement(s) to execute while the condition is true might never be executed.

Obviously, the value of the condition will have to change for the loop to end. In this case, you are changing the value of the condition in the loop, so this acts, for all practical purposes, like a for loop. In general, however, you will more likely test an outside condition in the while loop. For example, you might repeatedly update the position of a ball in a maze as a user is moving his or her iPhone, while loops are used when you don’t know precisely how many times the loop needs to repeat.

# The do while loop

The do while loop works the same way as the while loop with one exception. The condition is evaluated after the execution of Statement(s) to execute while the condition is true instead of before, meaning that you will always have at least one execution of Statement(s) to execute while the condition is true even if the condition is never fulfilled:

```
do {
    aTransaction = [Transaction new];
    [aTransaction createTransaction: n*100 ofType:
        charge];
    [transactions addObject:aTransaction];
    n++;
} while (n <= 3);
```

The do while loop is usually used when the condition that determines the end of the loop is a result of actions taken within the loop. For example, you could use a do while to prompt the user to enter data; the user could then enter some data, press Enter, or do something else to terminate the loop.

The formal do while loop is

```
do { Statement(s) to execute while the condition is true }
   while ( condition );
```