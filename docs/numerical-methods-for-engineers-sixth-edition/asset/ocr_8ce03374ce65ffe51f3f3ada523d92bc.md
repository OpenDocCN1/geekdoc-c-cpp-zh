Solution. The calculation of the k’s can be summarized in the following table:

| x | y | f(x, y) |
|---|---|---|
| k1 0 | 2 | 3 |
| k2 0.4 | 3.2 | 3.908511 |
| k3 0.6 | 4.20883 | 4.359883 |
| k4 1.2 | 7.228398 | 6.832587 |
| k5 2 | 15.42765 | 12.09831 |
| k6 1.75 | 12.17686 | 10.13237 |

These can then be used to compute the fourth-order prediction

y₁ = 2 + (37/383 + 250/621 · 4.359883 + 125/594 · 6.832587 + 512/1771 · 10.13237) 2 = 14.83192

along with a fifth-order formula:

y₁ = 2 + (2825/27,648 + 18,575/48,384 + 4.359883 + 13,525/55,296 · 6.832587 + 277/14,336 · 12.09831 + 1/4 · 10.13237) 2 = 14.83677

The error estimate is obtained by subtracting these two equations to give

Eₐ = 14.83677 − 14.83192 = 0.004842

# 25.5.3 Step-Size Control

Now that we have developed ways to estimate the local truncation error, it can be used to adjust the step size. In general, the strategy is to increase the step size if the error is too small and decrease it if the error is too large. Press et al. (1992) have suggested the following criterion to accomplish this:

h_new = h_present | Δ_new / Δ_present |^α (25.47)

where h_present and h_new are the present and the new step sizes, respectively, Δ_present is the computed present accuracy, Δ_new = the desired accuracy, and α is a constant that is equal to 0.2 when the step size is increased (that is, when Δ_present ≤ Δ_new) and 0.25 when the step size is decreased (Δ_present > Δ_new).

The key parameter in Eq. (25.47) is obviously Δ_new because it is your vehicle for specifying the desired accuracy. One way to do this would be to relate Δ_new to a relative error level. Although this works well when only positive values occur, it can cause problems for solutions that pass through zero. For example, you might be simulating an oscillating function that repeatedly passes through zero but is bounded by maximum absolute values. For such a case, you might want these maximum values to figure in the desired accuracy.