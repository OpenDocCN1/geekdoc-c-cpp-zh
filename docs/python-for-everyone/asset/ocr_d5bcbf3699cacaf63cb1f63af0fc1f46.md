However, that loop is not appropriate for two reasons. First, it displays the unused 0 entry. We cannot simply iterate over the elements of the list if we want to skip that entry. We need a traditional count-controlled loop instead:

```
for i in range(1, len(counters)):
    print(counters[i])
```

This loop prints the counter values, but it doesn't quite match the sample output. We also want the corresponding face values:

```
for i in range(1, len(counters)):
    print("%2d: %4d" % (i, counters[i]))
```

# Step 3 Use functions to structure your program.

We will provide a function for each step:

+   - countInputs(sides)
+   - printCounters(counters)

The main function calls these

```
counters = countInputs(6)
printCounters(counters)
```

The countInputs function reads all inputs, increments the matching counters, and returns the list of counters. The printCounters function prints the value of the faces and counters, as already described.

# Step 4 Assemble and test the program.

The listing at the end of this section shows the complete program. There is one notable feature that we have not previously discussed. When updating a counter counters[value] = counters[value] + 1

we want to be sure that the user did not provide a wrong input which would cause a list bounds error. Therefore, we reject inputs that are < 1 or > sides.

The following table shows test cases and their expected output. To save space, we only show the counters in the output.

| Test Case | Expected Output | Comment |
|---|---|---|
| 1 2 3 4 5 6 | 1 1 1 1 1 1 | Each number occurs once. |
| 1 2 3 | 1 1 1 0 0 0 | Numbers that don't appear should have counts of zero. |
| 1 2 3 1 2 3 4 | 2 2 2 1 0 0 | The counters should reflect how often each input occurs. |
| (No input) | 0 0 0 0 0 0 | This is a legal input; all counters are zero. |
| 0 1 2 3 4 5 6 7 | Error | Each input should be between 1 and 6. |

Here's the complete program:

# ch06/dice.py

```
1 ##
2 # This program reads a sequence of die toss values and prints how many times
3 # each value occurred.
4 #
```