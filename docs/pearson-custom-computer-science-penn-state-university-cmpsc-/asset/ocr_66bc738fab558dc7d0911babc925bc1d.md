**Program Output with Example Input Shown in Bold**
Here are the valid coin values, in cents: 100 50 25 10 5 1
Enter the amount of cents (as an integer) to make change for: **62 [Enter]**
What is the maximum number of coins to give as change? **6 [Enter]**
Number of possible combinations: 77
Best combination of coins:
50 10 1 1

# # 10 Focus on Software Engineering: Recursion vs. Iteration

**CONCEPT:** Recursive algorithms can also be coded with iterative control structures. There are advantages and disadvantages to each approach.

Any algorithm that can be coded with recursion can also be coded with an iterative control structure, such as a while loop. Both approaches achieve repetition, but which is best to use?

There are several reasons not to use recursion. Recursive algorithms are certainly less efficient than iterative algorithms. Each time a function is called, the system incurs overhead that is not necessary with a loop. Also, in many cases an iterative solution may be more evident than a recursive one. In fact, the majority of repetitive programming tasks are best done with loops.

Some problems, however, are more easily solved with recursion than with iteration. For example, the mathematical definition of the GCD formula is well-suited to a recursive approach. The QuickSort algorithm is also an example of a function that is easier to code with recursion than iteration.

The speed and amount of memory available to modern computers diminishes the performance impact of recursion so much that inefficiency is no longer a strong argument against it. Today, the choice of recursion or iteration is primarily a design decision. If a problem is more easily solved with a loop, that should be the approach you take. If recursion results in a better design, that is the choice you should make.

# ## Review Questions and Exercises

# ### Short Answer

+   1. What is the base case of each of the recursive functions listed in questions 12, 13, and 14?
+   2. What type of recursive function do you think would be more difficult to debug, one that uses direct recursion, or one that uses indirect recursion? Why?
+   3. Which repetition approach is less efficient, a loop or a recursive function? Why?
+   4. When should you choose a recursive algorithm over an iterative algorithm?
+   5. Explain what is likely to happen when a recursive function that has no way of stopping executes.

# ### Fill-In-the-Blank

+   6. The _______ of recursion is the number of times a function calls itself.
+   7. A recursive function's solvable problem is known as its _______. This causes the recursion to stop.