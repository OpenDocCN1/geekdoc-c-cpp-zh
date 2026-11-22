The while keyword, plus a condition, forms a while statement. These are used to execute a block of code repeatedly until the given condition evaluates to False. At this point, the line immediately after the loop in the program is executed. Here's the syntax:

```
while some condition is True:
    do something
```

The for keyword is used to repeat a block of code a fixed number of times or to iterate over a sequence of items. Here's the basic syntax:

```
for something in something:
    do something
```

When the for loop runs out of items, its underlying condition becomes False, and the loop ends and returns control to the first line of code under the for loop's block.

# The while Statement

The while statement tests a condition and executes the block over and over until the condition is False (Figure 10-3) or you explicitly end the loop with a break statement (more on these later). In fact, a while loop can go on forever.

![](bbox=[0.24, 0.49, 0.55, 0.7])

Figure 10-3: Flowchart for a generic while loop

A while loop is useful for performing some action until a target is reached. For instance, you can simulate the population growth of a herd of deer until the population reaches a target value, at which time the simulation loop could stop and log details, such as the time it took to reach the target or the average weight of an adult deer.

A much simpler example is testing for a password. In the code that follows, we give a user a set number of times to enter the correct value.

```
In [36]: password = ''
```

```
In [37]: count = 0
```