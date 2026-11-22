The execution flow for a for loop is as follows:

+   1. The counter is initialized (only once):
+   
+   int i = 1

+   2. The counter is evaluated. If it is true, execution within the block continues; otherwise, the loop ends, and the next statement after the block is executed:
+   
+   i < 4

+   3. The loop statement(s) that appear in a block enclosed in braces, { }, or a single statement is executed:
+   
+   NSLog (@"i = %i", i );

+   4. The counter is incremented:
+   
+   i++

+   5. Steps 2 through 4 are repeated until the condition for terminating the loop is met. When it is, execution continues with the next statement after the for loop statements.

You add the following for loop to your program to add some transactions to the array you just created:

```
Transaction *aTransaction ;
for (int n = 1; n < 2; n++) {
    aTransaction = [Transaction new];
    [aTransaction createTransaction:n100 ofType:cash];
    [transactions addObject:aTransaction];
}
```

Can you determine how many times this loop will be executed?

That's right, once. You are creating one transaction of transactionType cash for 100 (n*100, where n=1) and adding it to the transactions array.

Although normally you wouldn't use a loop to execute a statement only once, I use it here because it's simple enough that you can really see how the counter is evaluated and how the condition is met.

Again putting on my tie, the formal description is

```
for ( counter; condition; update counter ) {
    Statement(s) to execute while the condition is true
}
```