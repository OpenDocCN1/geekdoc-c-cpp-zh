curly brackets after the test are executed.

This example also shows the use of an else clause. At the end of the curly brackets around the operations which you want to execute if the test is true, there's an else followed by another set of curly brackets; these contain the operations you want to execute if the original test evaluated as false.

Try compiling the code above, and change the value with which a is initialised to make sure it does what you expect.

# = or ==

That's all fine, but what's this a == 0 all about? Surely if we want to know whether a is equal to 0, we just put a = 0. Why the two equals signs? Well, try replacing the double equals sign with a single equals and see what happens.

This is a very important aspect of C syntax, and a common source of bugs. The equals sign is used for two different things: one is to assign a value to a variable, whereas the other is to test whether a variable is equal to a value. A single equals sign (=) assigns a variable; a double equals sign (==) tests a variable.

So the statement...

```
if (a == 0)
```

...tests to see if a is equal to 0. If it is, then the test evaluates as true, and the code immediately after the if is executed.

But the statement....

```
if (a = 0)
```

...doesn't compare a against 0 at all: it just sets a to 0. So how does the compiler decide what to do next? In this case, it just looks at the value of what's in the brackets; you've set a to 0, so the value inside the brackets is 0.

In C, a value of 0 is equivalent to false, and a non-zero value is equivalent to true. So by replacing the double equals with a single equals, you've changed the value of a, and then you look to see if the