# do ... while Loops

A do ... while loop is similar to a while loop. The only difference is that the condition comes after the block of code:

```
do {
do something
} while(condition)
```

This means that the block of code will always be run at least once, regardless of the condition being true or not.

Here's the same example we saw before, rewritten as a do ... while loop:

```
let bottles = 10;
do {
  console.log(`There were ${bottles} green bottles, hanging on
  ➞ a wall. And if one green bottle should accidentally fall,
  ➞ there'd be ${bottles-1} green bottles hanging on the wall`);
  bottles--;
} while (bottles > 0)
```

# For Loops

For loops are probably the most commonly type of loop used in JavaScript, and take the following form:

```
for (initialization ; condition ; after) { do something }
```

The initialization code is run before the loop starts and is usually employed to initialize any variables used in the loop. The condition has to be satisfied for the loop to continue. The after code is what to do after each iteration of the loop, and it is typically used to increment a counter of some sort.