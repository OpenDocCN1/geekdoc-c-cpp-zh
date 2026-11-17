Now how does that help us with our problem, switching the first and the second half of the array?
Let's put the first coin into place, by swapping it with the fifth coin. However, as
C++ programmers, we will say that we swap the coins in positions 0 and 4:

![](bbox=[0.26, 0.175, 0.83, 0.33])

Next, we swap the coins in positions 1 and 5:

![](bbox=[0.26, 0.385, 0.83, 0.53])

Two more swaps, and we are done:

![](bbox=[0.26, 0.585, 0.83, 0.73])

Now an algorithm is becoming apparent:

```
i = 0
j = ... (we'll think about that in a minute)
while (don't know yet)
    swap elements at positions i and j
    i++
    j++
```

Where does the variable j start? When we have eight coins, the coin at position zero is
moved to position 4. In general, it is moved to the middle of the array, or to position
size / 2.