
## Listing 12.15 Auxiliary code for the branch and bound algorithm related to the 0-1 knapsack problem.

```
def knapsack_0_1_branch_and_bound_wrapper(w, v, C):
    sol = [0] * (len(w))
    opt_sol = [0] * (len(w))
    total_v = knapsack_0_1_bnb(0, C, 0, sum(v), sol,
                               opt_sol, -1, w, v, C)
    print_knapsack_solution(opt_sol, w, v, C, total_v)

w = [3, 6, 9, 5] # List of object weights
v = [7, 2, 10, 4] # List of object values
C = 15 # Weight capacity of the knapsack
knapsack_0_1_branch_and_bound_wrapper(w, v, C)
```

Note that it is initialized to the sum of all of the values of the objects in the wrapper method. In the recursive case, after making sure that a partial solution with a new candidate is valid (in line 17), the method computes the new value of the bound new_max_v in line 20. Observe that when k = 0 the new bound is decreased by v_i, while when k = 1 it remains unaltered. Subsequently, the method uses another if statement to check if it can prune the tree according to the new bound and the optimal value of a solution computed in earlier calls (line 24). The rest of the code is analogous to the backtracking algorithm. Finally, Listing 12.15 contains an associated wrapper method, defines an instance of the problem (through w, v, and C), and solves it.

## 12.8 EXERCISES

### Exercise 12.1

There are numerous ways to build algorithms that generate subsets of elements. The methods described in Section 12.2.1 were based on binary recursion trees. The goal of this exercise is to implement alternative procedures that also print all of the subsets of n items provided in a list. However, they must generate a subset at each node of the recursion tree illustrated in Figure 12.17. Observe that there are exactly 2^n nodes, and the labels 0, 1, and 2 represent indices of the elements of an initial input list [a, b, c]. Furthermore, instead of using binary lists to indicate the presence of items in a subset, the partial solutions will contain precisely these indices. For example, the list [0, 2]

![](img/b600ed831cda07dfedb629b85747f559_438_0.png)

Figure 12.17 Alternative recursion tree of an algorithm that generates all of the subsets of three items.

![](img/b600ed831cda07dfedb629b85747f559_438_1.png)

Figure 12.18 One solution to the four-rooks puzzle.

### Exercise 12.2

Implement a backtracking algorithm that prints all of the solutions to the n-rooks puzzle. It is analogous to the n-queens puzzle, but uses rooks instead of queens. Since rooks can only move vertically and horizontally, two (or more) rooks cannot appear in the same row or column. However, several can appear on a same diagonal. Figure 12.18 shows a solution to the puzzle.

### Exercise 12.3

Implement a backtracking function that counts the number of valid solutions to a sudoku puzzle that may not be well-posed (i.e., it may have 0, 1, or more solutions).

![](img/b600ed831cda07dfedb629b85747f559_439_0.png)

Figure 12.19 A 3 x 3 magic square.

![](img/b600ed831cda07dfedb629b85747f559_439_1.png)

Figure 12.20 Chess knight moves.

### Exercise 12.4

A magic square is an \(n \times n\) grid of the first \(n^2\) positive integers such that the sum of the elements in each row, column, and diagonal is equal. The particular sum is called the “magic constant,” and is \(n(n^2 + 1)/2\) for a general \(n\). Figure 12.19 shows an example of a \(3 \times 3\) magic square, where the magic constant is 15. Design a backtracking algorithm that prints every possible \(3 \times 3\) magic square. Note: it is not necessary to implement a method that finds magic squares for a general \(n\). What problem could we run into when computing magic squares of larger values of \(n\)?

### Exercise 12.5

A knight can jump from a square to another one in _L_-shaped patterns, as shown in Figure 12.20(a), where (b) shows a sequence of four moves. The “knight’s tour” problem consists of determining a sequence of moves of a knight on an \(n \times n\) chessboard, when starting from

![](img/b600ed831cda07dfedb629b85747f559_440_0.png)

Figure 12.21 An instance and solution to the traveling salesman problem.

a specific square, such that it visits every square only once. Implement a backtracking algorithm that provides one knight’s tour, and test it for n = 5 and n = 6. Besides n, the method will receive the coordinates of an initial square on the chessboard. Finally, it is not necessary to search for a “closed” tour that ends at a square that is one move away from the initial square.

### Exercise 12.6

The “traveling salesman problem” is a classical discrete optimization problem. Given n cities, the goal is to find the shortest path that visits each one exactly once and returns to the starting city. Figure 12.21 shows the shortest path for 10 cities. Implement a backtracking algorithm that solves the problem. Assume that the locations of the cities are specified in a text file, where each line contains the x and y coordinates of the cities on a two-dimensional map. The file can be read with the loadtxt method from the NumPy package. The starting city will be the one specified in the first line of the file. In addition, consider Euclidean distances between cities (the salesman travels from one city to another by following a straight line). These can be computed, for example, with the method dist in the SciPy package. In particular, the recursive backtracking method should receive a matrix of distances between the cities (their locations are not necessary when using this distance matrix). Finally, test the code for n <= 10.

### Exercise 12.7

The following problem is known as “tug of war.” Given a nonempty set of n numbers, where n is even, the goal consists of dividing it into two subsets of n/2 elements in order to minimize the absolute difference between the sum of the numbers in each subset. For

![](img/b600ed831cda07dfedb629b85747f559_441_0.png)

Figure 12.22 Two ways to represent a solution for the tug of war problem.

example, given the set {3, 5, 9, 14, 20, 24}, the optimal way to partition it leads to the two subsets: {5, 9, 24}, and {3, 14, 20}. The sums of their elements are 38 and 37, and the absolute difference between these sums is 1.

Implement a backtracking algorithm based on generating subsets that solves this problem. Assuming that the input set is coded as a list, the solution would be a binary list of length n with n/2 zeros, and n/2 ones. The positions of the zeros (or ones) would indicate the locations of the elements of a particular subset. In the example, one solution could be the list [0, 1, 1, 0, 0, 1] (the list [1, 0, 0, 1, 1, 0] would be equivalent), representing the subset {5, 9, 24}.

In addition, implement a more efficient strategy where the solution is a list s of length n/2 whose elements appear in increasing order, and correspond to the locations of the elements of a particular subset. For example, the subset {5, 9, 24} would be represented by the list [1, 2, 5]. Figure 12.22 shows these two ways to represent a solution.

### Exercise 12.8

In the problem described in Section 12.4 the goal consisted of printing every subset T of a set of n positive integers S, for which the sum of the elements of T was equal to some integer value x. Design an alternative recursive function that instead computes the (valid) subset T with the least cardinality (i.e., number of elements). In particular, it will store the optimal subset in a list, and will return the optimal cardinality. For example, for S = {1, 2, 3, 5, 6, 7, 9} and x = 13, the method would store the subset {6, 7}, and return the value 2. In addition, note that in this optimization problem the optimal subset may not be unique, but the optimal cardinality is. For instance, for S = {2, 6, 3, 5} and x = 8, both {2, 6} and {3, 5} would be optimal subsets. Code the partial (and optimal) solution as a list of binary digits, similarly to the method in Listing 12.7. Also, prune the tree considering the validity of a solution and the best cardinality found. Finally, code a wrapper method
