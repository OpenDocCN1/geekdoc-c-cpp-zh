Now we perform a code walk-through, verifying that the C++ code faithfully matches the pseudocode algorithm. At this point (or earlier, during the algorithm walk-through), we do a hand trace to confirm that the logic is correct.

For the hand trace, we should pick values of hours, minutes, and seconds that ensure code coverage. To execute every path through the control flow, we need cases in which the following conditions occur:

+   1. The first If condition is false.
+   2. The first If condition is true and the second is false.
+   3. The first If condition is true, the second is true, and the third is false.
+   4. The first If condition is true, the second is true, and the third is true.

Below is a table displaying values of hours, minutes, and seconds that correspond to these four cases. For each case we also write down what we hope will be the values of the variables after executing the algorithm.

| Case | Hours | Minutes | Seconds | Hours | Minutes | Seconds |
|---|---|---|---|---|---|---|
| 1 | 10 | 5 | 30 | 10 | 5 | 31 |
| 2 | 4 | 6 | 59 | 4 | 7 | 0 |
| 3 | 13 | 59 | 59 | 14 | 0 | 0 |
| 4 | 23 | 59 | 59 | 0 | 0 | 0 |

Using the initial values for each case, a hand trace of the code confirms that the algorithm produces the desired results.

Finally, we write a test driver for the Increment function, just to be sure that our understanding of the algorithm logic is the same as the computer's! Here is a possible test driver:

![](bbox=[0.07, 0.61, 0.83, 0.94])