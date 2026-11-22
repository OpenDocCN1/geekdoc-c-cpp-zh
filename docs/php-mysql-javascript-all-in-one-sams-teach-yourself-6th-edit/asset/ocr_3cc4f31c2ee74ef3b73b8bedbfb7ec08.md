> NOTE
> You can use multiple statements after each `case` statement within the `switch` structure, and not just the single-line statements shown here. You don't need to enclose them in braces. If the case matches, the JavaScript interpreter executes statements until it encounters a `break` or the next `case`.

One of the main benefits of using a `switch` statement instead of an `if...else` statement is readability—in one glance you know that all the conditional tests are for the same expression, and therefore you can focus on understanding the desired outcome of the conditional tests. But using a `switch` statement is purely optional—you might find you prefer `if...else` statements, and there's nothing wrong with that. Any efficiency gains in using a `switch` statement instead of an `if...else` statement will not be noticeable to human eyes, if any is even present at all. The bottom line is this: Use what you like.

# Using for Loops

The `for` keyword is the first tool to consider for creating loops, much as you saw in the preceding chapter during the random-number example. A `for` loop typically uses a variable (called a `counter` or an `index`) to keep track of how many times the loop has executed, and it stops when the counter reaches a certain number. A basic `for` statement looks like this:

```
for (somevar = 1; somevar < 10; somevar++) {
// more code
}
```

There are three parameters to the `for` loop, each separated by semicolons:

+   - The first parameter (`somevar = 1` in the example) specifies a variable and assigns an initial value to it. This is called the **initial expression** because it sets up the initial state for the loop.
+   - The second parameter (`somevar < 10` in the example) is a condition that must remain true to keep the loop running. This is called the **condition** of the loop.
+   - The third parameter (`somevar++` in the example) is a statement that it executes with each iteration of the loop. This is called the **increment expression** because it typically used to increment the counter. The increment expression executes at the end of each loop iteration. Increment is just an example here—any operation can be performed.

After the three parameters are specified, a left brace (`{`) is used to signal the beginning of a block. A right brace (`}`) is used at the end of the block. All the statements between the braces will be executed with each iteration of the loop.