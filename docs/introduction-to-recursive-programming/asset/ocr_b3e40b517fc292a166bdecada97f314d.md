# Listing 12.15 Auxiliary code for the branch and bound algorithm related to the 0-1 knapsack problem.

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

# 12.8 EXERCISES

Exercise 12.1 — There are numerous ways to build algorithms that generate subsets of elements. The methods described in Section 12.2.1 were based on binary recursion trees. The goal of this exercise is to implement alternative procedures that also print all of the subsets of n items provided in a list. However, they must generate a subset at each node of the recursion tree illustrated in Figure 12.17. Observe that there are exactly 2^n nodes, and the labels 0, 1, and 2 represent indices of the elements of an initial input list [a, b, c]. Furthermore, instead of using binary lists to indicate the presence of items in a subset, the partial solutions will contain precisely these indices. For example, the list [0, 2]