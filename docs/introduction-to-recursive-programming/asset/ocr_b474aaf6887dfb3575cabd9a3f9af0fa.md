# Listing 12.14 Branch and bound code for solving the 0-1 knapsack problem.

```
def knapsack_0_1_bnb(i, w_left, current_v, max_v, sol,
            opt_sol, opt_v, w, v, C):
    # Check base case
    if i == len(sol):
        # Check if better solution has been found
        if current_v > opt_v:
            # Update optimal value and solution
            opt_v = current_v
            for k in range(0, len(sol)):
                opt_sol[k] = sol[k]
    else:
        # Generate candidates
        for k in range(0, 2):
            # Check if recursion tree can be pruned
            # according to (capacity) constraint
            if k * w[i] <= w_left:
                # Update maximum possible value
                new_max_v = max_v - (1 - k) * v[i]
                # Check if recursion tree can be pruned
                # according to optimal value
                if new_max_v > opt_v:
                    # Expand partial solution
                    sol[i] = k
                    # Update remaining capacity
                    new_w_left = w_left - k * w[i]
                    new_current_v = current_v + k * v[i]
                    # Try to expand partial solution
                    opt_v = knapsack_0_1_bnb(i + 1, new_w_left,
                        new_current_v,
                        new_max_v, sol,
                        opt_sol, opt_v,
                        w, v, C)
    # return value of optimal solution found so far
    return opt_v
```