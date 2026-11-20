there is a rounded long job of size greater than $T$, then there is no such schedule. Otherwise, we can describe an input by a $k^2$-dimensional vector, where the $i$th component specifies the number of long jobs of rounded size equal to $iT/k^2$, for each $i=1, \dots, k^2$. (In fact, we know that for $i<k$, there are no such jobs equal, since that would imply that their original processing requirement was less than $T/k$, and hence not long.) So there are at most $n^{k^2}$ distinct inputs — a polynomial number!

How many distinct ways are there to feasibly assign long jobs to one machine? Each rounded long job still has processing time at least $T/k$. Hence, at most $k$ jobs are assigned to one machine. Again, an assignment to one machine can be described by a $k^2$-dimensional vector, where again the $i$th component specifies the number of long jobs of rounded size equal to $iT/k^2$ that are assigned to that machine. Consider the vector $(s_1, s_2, \dots, s_{k^2})$; we shall call it a *machine configuration* if

$$\sum_{i=1}^{k^2} s_i \cdot iT/k^2 \le T.$$

Let $\mathcal{C}$ denote the set of all machine configurations. Note that there are at most $(k+1)^{k^2}$ distinct configurations, since each machine must process a number of rounded long jobs that is in the set $\{0, 1, \dots, k\}$. Since $k$ is fixed, this means that there are a constant number of configurations.

Let $\text{OPT}(n_1, \dots, n_{k^2})$ denote the minimum number of (identical) machines sufficient to schedule this arbitrary input. This value is governed by the following recurrence relation, based on the idea that a schedule consists of assigning some jobs to one machine, and then using as few machines as possible for the rest:

$$\text{OPT}(n_1, \dots, n_{k^2}) = 1 + \min_{(s_1, \dots, s_{k^2}) \in C} \text{OPT}(n_1 - s_1, \dots, n_{k^2} - s_{k^2}).$$

This can be viewed as a table with a polynomial number of entries (one for each possible input type), and to compute each entry, we need to find the minimum over a constant number of previously computed values. The desired schedule exists exactly when the corresponding optimal value is at most $m$.

Finally, we need to show that we can convert the family of algorithms $\{B_k\}$ into a polynomial-time approximation scheme. Fix the relative error $\epsilon > 0$. We use a bisection search procedure to determine a suitable choice of the target value $T$ (which is required as part of the input for each algorithm $B_k$). We know that the optimal makespan for our scheduling input is within the interval $[L_0, U_0]$, where

$$L_0 = \max \left\{ \left\lceil \sum_{j=1}^n p_j/m \right\rceil , \max_{j=1, \dots, n} p_j \right\}$$

and

$$U_0 = \left\lceil \sum_{j=1}^n p_j/m \right\rceil + \max_{j=1, \dots, n} p_j.$$

(We strengthen the lower bound with the $\lceil \cdot \rceil$ by relying on the fact that the processing requirements are integral.) Throughout the bisection search, we maintain such an interval $[L, U]$, with the algorithmic invariants (1) that $L \le C^*_{\max}$, and (2) that we can compute a schedule with makespan at most $(1+\epsilon)U$. This is clearly true initially: by the arguments of Section 2.3, $L_0$ is a lower bound on the length of an optimal schedule, and using a list scheduling algorithm we can compute a schedule of length at most $U_0$.