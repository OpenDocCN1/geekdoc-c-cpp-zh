Here is the output of a sample run:

![](bbox=[0.203, 0.121, 0.961, 0.391])

The totals here look strange: They add up to only 85 characters. Where are the other 15? Well, the numbers are not counted in the totals, so that gives 94. But that still leaves 6 unaccounted for. Careful examination of the data shows that reading must partway through the seventh line. Aha! The end-of-line characters on the first 5 lines of input account for the other missing characters!

Now we see that the code is actually correct—it was just our expectation of the results that was off. As you can see, sometimes the expected output in a test plan fails to take everything into consideration. Testing isn’t always a one-way street where we have all the answers ahead of time and simply verify the code. In some cases, we find errors in the test plan, and need to fix it instead.

# SOFTWARE MAINTENANCE CASE STUDY: Changing a Loop Implementation

MAINTENANCE TASK: You are given a program you have never seen before and asked to change the loop from a While loop to a For loop. The first step in converting one loop to another is to identify the parts of the loop that relate to its control.

+   1. Identify the loop control variable (LCV).
+   2. Determine where the LCV is declared.
+   3. Determine where the LCV is initialized.
+   4. Determine where and how the LCV is updated.
+   5. Identify the loop termination condition.

How can we do this in an unfamiliar program? We begin by reading the documentation to see what the program is supposed to accomplish.