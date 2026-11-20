```
return 0;
}
```

You can observe that the three steps—initialization, testing and incrementation—required for the loop construct have now been incorporated in one single line in the **for** statement.

Let us now examine how the **for** statement gets executed:

+   - When statement is executed for the first time, the value of **count** is set to an initial value 1.
+   - Next the condition **count <= 3** is tested. Since **count** is 1, the condition is satisfied and the body of the loop is executed for the first time.
+   - Upon reaching the closing brace of **for**, control is sent back to **for** statement, where the value of **count** gets incremented by 1.
+   - Again, the test is performed to check whether the new value of **count** is less than or equal to 3.
+   - If the value of **count** is less than or equal to 3, the statements within the braces of **for** are executed again.
+   - The body of **for** loop continues to get executed till **count** doesn't exceed the final value 3.
+   - When **count** reaches the value 4, the control exits from the loop and is transferred to the statement (if any) immediately after the body of **for**.

It is important to note that the initialization, testing and incrementation part of a **for** loop can replaced by any valid expression. Thus, the following **for** loops are perfectly ok.

```
for (i = 10; i; i --)
    printf ( "%d" i );
for (i = 4; j = 5; j = 0)
    printf ( "%d" i );
for (i = 1; i <= 10 ; printf( "%d", i++ ) )
    ;
for ( scanf ( "%d", &i ); i <= 10; i++ )
    printf ( "%d", i );
```