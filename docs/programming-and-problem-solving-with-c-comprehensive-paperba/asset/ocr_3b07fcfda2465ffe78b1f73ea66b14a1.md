+   - 6.3.1 What are the two major types of loops encountered when solving problems? (p. 246)
+   - 6.3.2 Give a real-life example of the two major types of loops when solving problems. (p. 246)
+   - 6.3.3 How is a flag-controlled loop like a sentinel-controlled loop, and how do the two types of loops differ? (pp. 249–255)
+   - 6.3.4 Does averaging a set of values that are input by a loop involve summing, counting, or both? (pp. 255–259)
+   - 6.3.5 Write a While statement that exits when the int variable count is greater than 10 or the Boolean flag found is true. (pp. 247–255)
+   - 6.3.6 Add a test for the condition end-of-file on cin to the loop in Question 6.3.5, and add statements to the loop that perform a priming read and an updating read of inData from cin. (pp. 252–254)
+   - 6.3.7 Add initialization and update operations to the loop in Question 6.3.6 that cause it to count the occurrences of the value 1 that are input to variable inData, and to sum all of the values read into inData. (p. 256)

# 6.4 How to Design Loops

It's one thing to understand how a loop works when you look at it, and something else again to design a loop that solves a given problem. In this section, we consider the process of designing loops. We can divide this process into two tasks: designing the control flow and designing the processing that takes place in the loop. We can, in turn, break each task into three phases: the task itself, initialization, and update. It's also important to specify the state of the program when it exits the loop, because a loop that leaves variables and files in a mess is not well designed.

There are seven points to consider in designing a loop:

+   1. What is the condition that ends the loop?
+   2. How should the condition be initialized?
+   3. How should the condition be updated?
+   4. What is the process being repeated?
+   5. How should the process be initialized?
+   6. How should the process be updated?
+   7. What is the state of the program on exiting the loop?

We will use these questions as a checklist. The first three help us design the parts of the loop that control its execution. The next three help us design the processing within the loop. The last question reminds us to make sure that the loop exits in an appropriate manner.

# Designing the Flow of Control

The most important step in loop design is deciding what should make the loop stop. If the termination condition isn't well thought out, our program might potentially contain infinite loops and other mistakes. So here is our first question:

+   - What is the condition that ends the loop?