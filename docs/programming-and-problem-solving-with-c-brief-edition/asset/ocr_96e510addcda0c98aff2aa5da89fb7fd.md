The output from a run with three circles follows. “Original” means that the parameters listed beside it are from the nonrecursive call, which is the first call to DoTowers. “From first” means that the parameters listed are for a call issued from the first recursive statement. “From second” means that the parameters listed are for a call issued from the second recursive statement. Notice that a call cannot be issued from the second recursive statement until the preceding call from the first recursive statement has completed execution.

| CALLED FROM | #CIRCLES | BEGIN | AUXIL. | END | INSTRUCTIONS |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Original : | 3 | 1 | 2 | 3 | |
| From first: | 2 | 1 | 3 | 2 | |
| From first: | 1 | 1 | 2 | 3 | |
| From first: | 0 | 1 | 3 | 2 | |
| | | | | | Move circle 1 from 1 to 3 |
| From second: | 0 | 2 | 1 | 3 | |
| | | | | | Move circle 2 from 1 to 2 |
| From second: | 1 | 3 | 1 | 2 | 2 |
| From first: | 0 | 3 | 2 | 1 | |
| | | | | | Move circle 1 from 3 to 2 |
| From second: | 0 | 1 | 3 | 2 | |
| | | | | | Move circle 3 from 1 to 3 |
| From second: | 2 | 2 | 1 | 3 | |
| From first: | 1 | 2 | 3 | 1 | |
| From first: | 0 | 2 | 1 | 3 | |
| | | | | | Move circle 1 from 2 to 1 |
| From second: | 0 | 3 | 2 | 1 | |
| | | | | | Move circle 2 from 2 to 3 |
| From second: | 1 | 1 | 2 | 3 | |
| From first: | 0 | 1 | 3 | 2 | |
| | | | | | Move circle 1 from 1 to 3 |
| From second: | 0 | 2 | 1 | 3 | |

+   - 13.3.1 What is the base case in the recursive solution to the Tower of Hanoi problem?(p. 695)
+   - 13.3.2 How many recursive calls are in the recursive solution to the Tower of Hanoi problem and what do they do? (p. 695)

# 13.4 Recursive Algorithms with Structured Variables

In our definition of a recursive algorithm, we said there were two cases: the recursive or general case, and the base case for which an answer can be expressed nonrecursively. In the general case for all our algorithms so far, an argument was expressed in terms of a smaller value each time. When structured variables are used, the recursive case is often in terms of a smaller structure rather than a smaller value; the base case occurs when there are no values left to process in the structure.

We examine a recursive algorithm for printing the contents of a one-dimensional array of n elements to show what we mean.