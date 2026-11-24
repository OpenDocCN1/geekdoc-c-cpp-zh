INPUT: Twelve real numbers, representing the meter readings, on file acoustic.dat.

# OUTPUT

+   - The 12 input values (echo print) and their values relative to the first reading
+   - At the end of the program, the actual value, relative value, and sequence number of both the highest reading and the lowest

# DISCUSSION:

This problem is easy to calculate by hand. We simply scan the list, subtracting the first value from each value in the list. As we scan the list, we also keep track of which value from the list is the highest and which is the lowest.

How do we translate this process into an algorithm? Let's take a closer look at what we are doing. To find the largest number in a list, we compare the first and second numbers and remember the larger one. Then we compare that number with the third one, remembering the larger number. We repeat the process for all of the numbers, and the one we remember at the end is the largest. We use the same process to find the smallest number, except that we remember the smaller number instead of the larger one.

Consider a sample data set:

| Reading Number | Actual Reading | Relative Reading |
|---|---|---|
| 1 | 86.0 | 0.0 |
| 2 | 86.5 | 0.5 |
| 3 | 88.0 | 2.0 |
| 4 | 83.5 | -2.5 |
| 5 | 88.3 | 2.3 |
| 6 | 89.6 | 3.6 |
| 7 | 80.1 | -5.9 |
| 8 | 84.0 | -2.0 |
| 9 | 86.7 | 0.7 |
| 10 | 79.3 | -6.7 |
| 11 | 74.0 | -12.0 |
| 12 | 73.5 | -12.5 |

The maximum reading for this data set was number 6 at 89.6 decibels. The lowest was reading 12 at