In the Towers of Hanoi game, the size of the problem was the number of discs to be moved. When only one was left on the beginning peg, it could be moved to its final destination.

Recursion incurs extra overhead that iteration doesn't. Thus, in most cases, iteration is more efficient. For some problems, however, a recursive algorithm is the natural solution. In those situations, the corresponding iterative solution is likely to be more complex— programming the iterative version often involves manually implementing the equivalent of the call stack. While you may not use recursion on a regular basis, it is a powerful tool to have in your programming toolkit.

# Quick Check Answers

18.1.1 The base case. 18.1.2 A definition given in terms of a smaller version of itself. 18.1.3 An algorithm that expresses the solution in terms of a call to itself, a recursive call. 18.1.4 We have infinite recursion, the recursive equivalent of an infinite loop. 18.2.1 The base case would be that when N is 0, the result is 1. The general case would be that when N is greater than 0, we multiply it by the product of the numbers from 1 to N – 1, as returned from a recursive call. 18.2.2 1. Understand the problem; 2. Determine the base case(s); 3. Determine the recursive case(s). 18.3.1 When the number of circles equals 0. 18.3.2 recursive calls. The first is to move n – 1 circles from the beginning peg to auxiliary peg and the second is to move n–1 circles from the auxiliary peg to the ending peg. 18.4.1 The base case would be that if there are no elements remaining, we return. The general case would be that if there are elements remaining, we print the first one, then recurse to print the rest. 18.4.2 A recursive algorithm in which no statements are executed after the return from the recursive call. 18.4.3 That it could be solved more easily using iteration. 18.5.1 The base case would be that the link of the current node is NULL, so we print it. The general case would be that if the link of the current node is not NULL, we print the remainder of the list before printing the current node. 18.6.1 The nature of the problem in terms of its efficiency.

# Exam Preparation Exercises

+   1. Recursion is an alternative to
+      a. branching.
+      b. looping.
+      c. function invocation.
+      d. event handling.

+   2. A recursive function can be void or value returning. True or false?

+   3. When a function calls itself recursively, its parameters and local variables are saved on the run-time stack until it returns. True or false?

+   4. Tail recursion occurs when all of the processing happens at the end of the function, after the return from the recursive call. True or false?