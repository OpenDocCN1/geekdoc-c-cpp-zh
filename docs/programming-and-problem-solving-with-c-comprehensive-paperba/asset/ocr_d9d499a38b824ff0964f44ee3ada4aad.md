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

The maximum reading for this data set was number 6 at 89.6 decibels. The lowest was reading 12 at 73.5 decibels.

“Scan the list” in our by-hand algorithm translates into a loop. Now that we understand the process, let’s design the looping algorithm using our checklist.

+   1. What is the condition that ends the loop? Because there are exactly 12 values in a set of readings, we use a counter to control the loop. When it exceeds 12, the loop exits.

+   2. How should the condition be initialized? The first value will be input before the loop is used because it is a special case—it is the value that is subtracted from all the other values to get their relative values. Also, its relative value is automatically 0.0. Thus the first iteration of the loop gets the second value, so the counter will start at 2.

+   3. How should the condition be updated? The counter should be incremented at the end of each iteration.

+   4. What is the process being repeated? The process reads a value, echo prints it, subtracts the first value from the new value, prints the result, and checks whether the new value should replace the current high or low value.

+   5. How should the process be initialized? The first number must be read in. Its relative value is automatically printed as 0.0. It is the initial high and low, and it is also saved as the base reading. The sequence number for both the high and low values will be set to 1 and their relative values will be 0.0.

+   6. How should the process be updated? In each iteration, a new current reading is input. If the current reading is greater than high, it replaces the current high. If the current reading is lower than the current low, then it becomes the new low. We must also save the reading number of the highest and lowest values, and their relative values.

+   7. What is the state of the program on exiting the loop? Twelve readings have been input and echo printed together with 12 relative values. The loop control variable equals 13. high contains the greatest value read, highNumber the number of that value, and highRelative the relative value