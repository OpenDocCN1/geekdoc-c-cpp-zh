Python makes variables very easy to use. Any time you want to use a variable, you can put the name of the variable in your code. The only caveat is that when you first create a variable, it does not have a well-defined, so you can't use that variable in a context where it needs a value.

The most simple way in which a variable can be introduced is through an assignment statement as follows:

```
>>> side = 5
```

The name of the variable created is side, and the statement above sets side to the value 5. A picture of what memory looks like at this point in time is as follows:

![](bbox=[0.5, 0.3, 0.65, 0.34])

If we follow this statement with

```
>>> area = side*side
```

Then our picture in memory is as follows:

![](bbox=[0.45, 0.45, 0.75, 0.5])

Let's analyze what's happening here. Any statement with a variable on the left of a single equal sign and an expression on the right of that equal side is called an assignment statement. The goal of an assignment statement is to assign a variable to a value. It works in the following two step process:

+   1) Figure out the current value of the expression on the right, using the current values of the variables.
+   2) Change the value of the variable on the left to equal this value.

Thus, in the statement above, at the time it was executed, side was equal to 5. Thus, side*side evaluated to 25. Then, the box for area was replaced with the value 25.

# Printing out the Value of a variable

Of course, when we run these two statements in IDLE, we don't SEE any evidence that the variables are these two values. In order to do this, we need to learn how to print out the value of a variable in python. The most simple way to do so is as follows:

```
>>> print(area)
25
>>> print(side)
5
```