**Exercise 4** Show that Assumption 1 holds for the present model, for both nonpreemptive and preemptive-resume queue disciplines.

Thus, as a corollary to Theorem 4.1, we have the following theorem.

**Theorem 4.8** There exists a unique solution to (4.95), (4.96), hence a unique vector \(\lambda^*\) of individually optimal arrival rates for the M/GI/1 model with linear waiting costs, for both nonpreemptive and preemptive-resume queue disciplines.

# 4.7.2 Class Optimal Arrival Rates

We now consider the problem from the point of view of the manager of each class. The class manager for class \(i\) is concerned with maximizing the net benefit, \(B_i(\lambda_i)\), received per unit time by jobs of class \(i\). In this case \(B_i(\lambda)\) is given by

\(B_i(\lambda_i) = U_i(\lambda_i) - \lambda_i(h_i(W_i(\lambda) + \delta_i) \ . \quad (4.97)\)

Given fixed arrival rates, \(\lambda_k, k \neq i\), the optimal strategy for the manager of class \(i\) is therefore to choose a value for \(\lambda_i\) such that

\(\lambda_i = \arg \max_{\{\lambda_i \ge 0\}} B_i(\lambda_1, \dots, \lambda_i, \dots, \lambda_m) \ . \quad (4.98)\)

A Nash equilibrium \(\lambda^*\) for the class optimization problem is a vector \(\lambda = (\lambda_1, \dots, \lambda_i, \dots, \lambda_m)\) that simultaneously satisfies (4.98) for each \(i \in M\).

For each \(i \in M\), the following *KKT* conditions are necessary for \(\lambda_i\) to maximize \(B_i(\lambda)\), with \(\lambda_k\) fixed for \(k \neq i\):

\(U'_i(\lambda_i) \le h_i \left( W_i(\lambda) + \lambda_i \frac{\partial}{\partial \lambda_i} W_i(\lambda) \right) + \delta_i \ ; \quad (4.99)\)

\(U'_i(\lambda_i) = h_i \left( W_i(\lambda) + \lambda_i \frac{\partial}{\partial \lambda_i} W_i(\lambda) \right) + \delta_i \ , \text{if } \lambda_i > 0 \ . \quad (4.100)\)

Therefore, (4.99) and (4.100) must hold simultaneously for all \(i \in M\) in order for an allocation \(\lambda = (\lambda_i, i \in M)\) to be class optimal.

# 4.7.2.1 Existence and Uniqueness of Class-Optimal Solution

To show that there exists a unique solution to the *KKT* conditions (4.19) and (4.19), hence a unique class-optimal solution, it suffices to show that Assumptions 3 and 4 hold. We leave this as an exercise for the reader.

**Exercise 5** Show that in this case \(G_i(\lambda)\) is convex and nondecreasing in \(\lambda_i\), for each set of fixed values of \(\lambda_k, k \neq i\), for both nonpreemptive and preemptive-resume queue disciplines, and that as a result Assumption 3 holds.

**Exercise 6** Suppose \(U_i(\lambda_i) \to 0\) as \(\lambda_i \to \infty\), for all \(i \in M\). Show that