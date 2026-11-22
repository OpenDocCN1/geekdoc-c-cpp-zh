# EXERCISES FOR SECTION 5.6

# Self-Check

+   1. Identify these three steps in the pseudocode that follows: the initialization of the loop control variable, the loop repetition condition, and the update of the loop control variable.
+   
+   a. Get a value for n.
+   b. Give p the value 1.
+   c. While n is positive
+      d. Multiply p by n.
+      e. Subtract 1 from n.
+   f. Print p with a label.

+   2. What would be the behavior of the loop in Fig. 5.11 if the braces around the loop body were omitted?

# Programming

+   1. Translate the pseudocode from Exercise 1 using a while loop. Which of these three labels would it make sense to print along with the value of p?
+   n*i = n! = n to the ith power =
+   
+   2. Modify the loop in Fig. 5.4 so that it is a sentinel-controlled loop. Get an input value for pay as both the initialization and update steps of the loop. Use the value -99 as the sentinel.
+   
+   3. Rewrite the program in Fig. 5.4 to run in batch mode with an endfile-controlled loop.
+   
+   4. Write a program segment that allows the user to enter values and prints out the number of whole numbers and the number of values with fractional parts entered. Design this segment as a sentinel-controlled loop using zero as the sentinel value.

# 5.7 Nested Loops

Loops may be nested just like other control structures. Nested loops consist of an outer loop with one or more inner loops. Each time the outer loop is repeated, the inner loops are reentered, their loop control expressions are reevaluated, and all required iterations are performed.

EXAMPLE 5.7 The program in Fig. 5.12 contains a sentinel loop nested within a counting loop. This structure is being used to tally by month the local Audubon Club members’