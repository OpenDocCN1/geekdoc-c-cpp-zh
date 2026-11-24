# Infinite Loops

A very annoying loop error is an *infinite loop*: a loop that runs forever and can be stopped only by killing the program or restarting the computer. If there are output statements in the loop, then many lines of output flash by on the screen. Otherwise, the program just sits there and hangs, seeming to do nothing. On some systems, you can kill a hanging program by hitting Ctrl + C. On others, you can close the window in which the program runs.

A common reason for infinite loops is forgetting to update the variable that controls the loop.

```
year = 1
while year <= 20 :
    interest = balance * RATE / 100
    balance = balance + interest
```

Here the programmer forgot to add a `year = year + 1` command in the loop. As a result, the year always stays at 1, and the loop never comes to an end.

Another common reason for an infinite loop is accidentally incrementing a counter that should be decremented (or vice versa). Consider this example:

```
year = 20
while year > 0 :
    interest = balance * RATE / 100
    balance = balance + interest
    year = year + 1
```

The year variable really should have been decremented, not incremented. This is a common error because incrementing counters is so much more common than decrementing that your fingers may type the `+` on autopilot. As a consequence, year is always larger than 0, and the loop never ends.

![](bbox=[0.75, 0.45, 0.92, 0.62])

Like this hamster who can't stop running in the treadmill, an infinite loop never ends.

# Off-by-One Errors

Consider our computation of the number of years that are required to double an investment:

```
year = 0
while balance < TARGET :
    year = year + 1
    interest = balance * RATE / 100
    balance = balance + interest
print("The investment doubled after", year, "years.")
```

Should year start at 0 or at 1? Should you test for `balance < TARGET` or for `balance <= TARGET`? It is easy to be off by one in these expressions.

Some people try to solve off-by-one errors by randomly inserting -1 or +1 until the program seems to work, which is a terrible strategy. It can take a long time to test all the various possibilities. Expending a small amount of mental effort is a real time saver.