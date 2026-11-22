Using the same approach as in Section 4.2.2.1 of Chapter 4, we can prove the following theorem, as a consequence of Theorems 2 and 6 of Rosen [161].

# **Theorem 8.2** Under Assumptions 2 and 3, the solution to the class optimization problem exists and defines a unique Nash equilibrium.

To see how this theorem applies in a particular example of a multiclass network, consider the case in which each facility \( j \) operates as an M/M/1 queue in steady state with a FIFO discipline and a linear waiting-cost function. In this case, \( G_{ij}(v_j) = h_i \cdot W_j(v_j) \), where

\( W_j(v_j) = \frac{1}{\mu_j - v_j}, \quad 0 \le v_j < \mu_j, \quad (8.9) \)

with \( W_j(v_j) = \infty \) for \( v_j \ge \mu_j \). Let \( \epsilon_j \) be given, with \( 0 < \epsilon_j < \mu_j, j \in J \). Define

\( \hat{A} := \{ \Lambda : \nu_j = \sum_{k \in M} \sum_{r \in R_k : j \in s} \lambda_{ks} \le \mu_j - \epsilon_j, j \in J \} . \)

Since \( \hat{A} \) is defined by linear inequalities, it is closed and convex. It is bounded, since it is contained in the bounded set

\( \tilde{A} := \{ \Lambda : \sum_{r \in R_k} \lambda_{ks} \le \max_{j \in J} \mu_j, k \in M \} . \)

Then Assumption 2 (1) holds. Since \( W_j(v_j) \uparrow \infty \) as \( v_j \uparrow \mu_j \), we can choose an \( \epsilon_j > 0 \) sufficiently small that Assumption 2 (2) holds. Finally, Assumption 3 holds since \( W_j(\cdot) \) is convex and increasing.

# 8.1.2.2 Proof of Theorem 8.1

We shall use an extension of the argument in Section 4.2.2.1 of Chapter 4 to construct a class optimization problem which is equivalent to the individual optimization problem. The existence and uniqueness of the individual optimal solution then follows from the existence and uniqueness of the solution to this class optimization problem.

Consider a particular class \( i \) and the maximization problem,

\(\begin{aligned} \max_{\{\lambda_i, \lambda_{ir}, r \in R_i\}} \quad & U_i(\lambda_i) - (\lambda_i \epsilon_i + \sum_{j \in J} \int_0^{\nu_j} (\delta_j + G_{ij}(v)) dv) \\ \text{s.t.} \quad & \lambda_i = \sum_{r \in R_i} \lambda_{ir}, \\ & \nu_j = \sum_{k \in M} \sum_{r \in R_k : j \in s} \lambda_{ks}, j \in J, \\ & \lambda_{ir} \ge 0, r \in R_i, \end{aligned}\)

where \( \lambda_{ks}, s \in R_k, k \neq i \), are fixed. This problem is a modified version of Problem \( (C_i) \) in a class optimization problem. To be specific, the objective