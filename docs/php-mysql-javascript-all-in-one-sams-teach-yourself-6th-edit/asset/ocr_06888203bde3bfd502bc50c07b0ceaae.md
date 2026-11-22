# Escaping from a Loop

There is a way out of a long-running and seemingly infinite loop. You can use the `break` statement at some point during the loop to exit immediately and continue with the first statement after the loop. Here is a simple example of the use of `break`:

```
while (true) {
  n++;
  if (values[n] == 1) break;
}
```

Although the `while` statement is set up as an infinite loop, the `if` statement checks the corresponding value of an array, and if it finds a value of 1, it exits the loop.

When the JavaScript interpreter encounters a `break` statement, it skips the rest of the loop and continues the script with the first statement after the right brace at the loop’s end. You can use the `break` statement in any type of loop, whether infinite or not. This provides an easy way to exit if an error occurs, or if another condition is met.

# Continuing a Loop

One more JavaScript statement is available to help you control the execution of a loop. The `continue` statement skips the rest of the loop but, unlike `break`, it continues with the next iteration of the loop. Here is a simple example:

```
for (i=1; i<=20; i++) {
  if (score[i]==0) continue;
  document.write("Student number " + i + ", Score: "
    + score[i] + "<br>");
}
```

This script uses a `for` loop to print scores for 20 students, stored in the `score` array (not shown here). The `if` statement is used to check for scores with a value of 0. The script assumes that a score of 0 means that the student didn’t take the test, so it continues the loop without printing that score.

# Looping Through Object Properties

Yet another type of loop is available in JavaScript. The `for..in` loop is not as flexible as an ordinary `for` or `while` loop, but it is specifically designed to perform an operation on each property of an object.