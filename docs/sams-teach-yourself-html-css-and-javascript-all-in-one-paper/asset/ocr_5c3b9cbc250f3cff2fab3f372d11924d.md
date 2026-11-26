# ## Continuing a Loop

One more statement is available to help you control the execution of statements in a loop. The continue statement skips the rest of the loop, but, unlike break, it continues with the next iteration of the loop. Here is a simple example:

```
```
for (i=1; i<21; i++) {
  if (score[i]=0) continue;
  document.write("Student number ",i, " Score: ", score[i], "\n");
}
```
```

This script uses a for loop to print out scores for 20 students, stored in the score array. The if statement is used to check for scores with a value of 0. The script assumes that a score of 0 means that the student didn't take the test, so it continues the loop without printing that score.

# ## Looping Through Object Properties

Yet another type of loop is available in JavaScript. The for...in loop is not as flexible as an ordinary for or while loop. Instead, it is specifically designed to perform an operation on each property of an object.

For example, the navigator object contains properties that describe the user's browser. You can use for...in to display this object's properties:

```
```
for (i in navigator) {
  document.write("property: " + i);
  document.write(" value: " + navigator[i] + "<br>");
}
```
```

Like an ordinary for loop, this type of loop uses an index variable (i in the example). For each iteration of the loop, the variable is set to the next property of the object. This makes it easy when you need to check or modify each of an object's properties.

# TRY IT YOURSELF Working with Arrays and Loops

To apply your knowledge of loops, you will now create a script that deals with arrays using loops. As you progress through this script, try to imagine how difficult it would be without JavaScript's looping features.