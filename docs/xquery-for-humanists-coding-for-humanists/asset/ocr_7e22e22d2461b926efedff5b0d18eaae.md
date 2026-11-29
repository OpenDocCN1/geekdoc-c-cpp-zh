Let's imagine that we'd like to write a JavaScript program to count out eggs until we reach half a dozen. You might write that program as follows:

```
```javascript
var eggs = 0;

for (i = 0; i < 6; i++)
{
    eggs = eggs + 1;
    console.log(eggs + " eggs");
}
```
```

This program initializes a variable—eggs—and then assigns it a value of zero. We then set up a for loop. Inside the parentheses of that statement, we initialize a counter variable, provide a condition to determine whether the loop should continue or terminate, then increment the counter. The for statement then loops half a dozen times, adding one to the value of eggs and printing its output on the console, only stopping when the counter variable i has a value of six.

As you see, procedural programming works by updating the values of its variables as the program moves along. So, if you terminated this program somewhere in the middle, you'd be able to inspect its state and see exactly where you left off by examining the interim values of eggs and i, respectively. The state of the program changes from statement to statement all along the way.

How might we achieve this same effect in XQuery, since its variables are immutable? We could use a for clause in a FLWOR expression.4

```
```xquery
xquery version "3.1";

for $egg in 1 to 6
return $egg || " eggs"
```
```

The for clause of the FLWOR expression relieves us of any need for a counter (like the i in our JavaScript example above) to carry out the logic of our program.5 The sub-expression 1 to 6 resolves to the sequence (1, 2, 3, 4, 5, 6). Technically, this sequence is known as the