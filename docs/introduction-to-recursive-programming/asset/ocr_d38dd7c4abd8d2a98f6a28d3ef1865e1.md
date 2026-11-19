| | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 0 | 'b' | 'b' | 'b' | 'aa' | 'caac' |
| 1 | . | 'c' | 'c' | 'aa' | 'caac' |
| 2 | . | . | 'a' | 'aa' | 'aa' |
| 3 | . | . | . | 'a' | 'a' |
| 4 | . | . | . | . | 'c' |

Figure 10.24 Matrix L after running Listing 10.7 with s = 'bcaac'.

large diagonal. Then, it would continue with the next diagonal (nodes (i, i+1), for i = 0, ..., n-2), and so on, until reaching node (0, n-1). Listing 10.7 contains a possible iterative implementation. Note that it calculates the solutions to the subproblems in a bottom-up manner, starting with the smaller instances, until it is capable of returning the solution to the full initial problem. In particular, it first initializes matrix L with empty strings (line 3), and also stores s_i in l_{i,i}, for i = 0, ..., n-1 (lines 5 and 6). The two following loops progressively fill matrix L, diagonal by diagonal, until they reach the top-right node in the dependency graph. Lines 13-15 check if the substring s_{i..j} is a palindrome, and store it in case that it is. Otherwise, the following four lines store in l_{i,j} the longest substring that is either in l_{i+1,j} or l_{i,j-1}. Figure 10.24 shows the state of matrix L when the method returns, with all of the solutions to the subproblems, for the initial input string s = 'bcaac'. The algorithm runs in \Theta(n^2) time, since it also builds the matrix L, and where each entry is obtained in \Theta(1) time (it is possible to develop more efficient algorithms that do not use a matrix of strings).

# 10.5 EXERCISES

Exercise 10.1 — Guess what each of the following functions f compute by evaluating them with different (nonnegative integer) input arguments. In addition, verify that a guessed function, say g, is correct by designing a recursive algorithm for it, and by using the decomposition in the corresponding description of f. The recursive definition of g should therefore be identical to f.