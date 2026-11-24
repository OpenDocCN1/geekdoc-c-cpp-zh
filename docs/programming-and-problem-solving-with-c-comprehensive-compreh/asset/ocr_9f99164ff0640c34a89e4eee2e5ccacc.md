![](bbox=[0.156, 0.088, 0.642, 0.375])

The answer is that you check for this condition after the next value is input. That is, when you read in a new value, you check whether the preceding value was lower. If it was, then you check whether it was the lowest value input so far. You've seen the algorithm for keeping track of a previous value — now you just have to add it to the program.

Now we can return to the checklist and see what must change. The control of the loop stays the same; only the process changes. Thus we can skip the first three questions.

+   4. What is the process being repeated? It is the same as before, except where we check for the lowest value. Instead, we first check whether the preceding value is less than the current value. If it is, then we check whether **preceding** should replace the lowest value so far. In replacing the lowest value, we must assign **readingNumber** minus one to **lowNumber**, because the dip occurred with the previous reading. We could also keep track of the previous value of **readingNumber**, but it is easier to calculate it.

+   5. How should the process be initialized? The change here is that we must initialize **preceding**. We can set it equal to the first value. We also have to initialize the precedingRelative value to 0.0.

+   6. How should the process be updated? We add steps to set **preceding** equal to **current** at the end of the loop, and to save **Relative** in **precedingRelative** for use in the next iteration.

+   7. What is the state of the program on exiting the loop? At this point, **preceding** holds the last value input and **precedingRelative** holds the last relative value computed. **low** holds the value of the lowest dip, **lowNumber** contains the reading number of the lowest dip, and **lowRelative** is the difference between the lowest dip and the first value.

Now let's look at the modules that have changed. We'll use highlighting to indicate the steps that are different:

| Initialize Process | Level 1 |
|---|---|