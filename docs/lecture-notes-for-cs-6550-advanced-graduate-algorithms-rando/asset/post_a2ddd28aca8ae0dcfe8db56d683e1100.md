

```
Solve LP, get optimal primal solution \((x^*, y^*)\) and dual solution \((v^*, w^*)\)
\(C \leftarrow D\)
\(k \leftarrow 0\)
while \(C \neq \emptyset\) do
  \(k \leftarrow k + 1\)
  Choose \(j_k \in C\) that minimizes \(v_j^* + C_j^*\) over all \(j \in C\)
  Choose \(i_k \in N(j_k)\) according to the probability distribution \(x_{i j_k}^*\)
  Assign \(j_k\) and all unassigned clients in \(N^2(j_k)\) to \(i_k\)
  \(C \leftarrow C - \{j_k\} - N^2(j_k)\)
```

**Algorithm 5.1:** Randomized rounding algorithm for the uncapacitated facility location problem.

![](img/d08f1a80fbb331dd1e331a465c5a9238_399_0.png)

**Figure 5.5:** Illustration of proof of Theorem 5.19.

This analysis is a little unsatisfactory in the sense that we bound \(\sum_{i \in F} f_i y_i^*\) by OPT, whereas we know that we have the stronger bound \(\sum_{i \in F} f_i y_i^* + \sum_{i \in F, j \in D} c_{ij} x_{ij}^* \le\) OPT. In this section, we show that by using randomized rounding we can modify the algorithm of Section 4.5 slightly and improve the analysis to a 3-approximation algorithm.

The basic idea is that once we have selected a client \(j\) in the algorithm, instead of opening the cheapest facility in \(N(j)\), we use randomized rounding to choose the facility, and open facility \(i \in N(j)\) with probability \(x_{ij}^*\) (note that \(\sum_{i \in N(j)} x_{ij}^* = 1\)). This improves the analysis since in the previous version of the algorithm we had to make worst-case assumptions about how far away the cheapest facility would be from the clients assigned to it. In this algorithm we can amortize the costs over all possible choices of facilities in \(N(j)\).

In order to get our analysis to work, we modify the choice of client selected in each iteration as well. We define \(C_j^* = \sum_{i \in F} c_{ij} x_{ij}^*\), that is, the assignment cost incurred by client \(j\) in the LP solution \((x^*, y^*)\). We now choose the unassigned client that minimizes \(v_j^* + C_j^*\) over all unassigned clients in each iteration. Our new algorithm is given in Algorithm 5.1. Note that the only changes from the previous algorithm of Section 4.5 (Algorithm 4.2) are in the third to the last and second to the last lines.

We can now analyze this new algorithm.

### Theorem 5.19: Algorithm 5.1 is a randomized 3-approximation algorithm for the uncapacitated facility location problem.

Proof. In an iteration $k$, the expected cost of the facility opened is

$$
\sum_{i \in N(j_k)} f_i x^*_{i j_k} \le \sum_{i \in N(j_k)} f_i y^*_i,
$$

using the LP constraint $x^*_{i j_k} \le y^*_i$. As we argued in Section 4.5, the neighborhoods $N(j_k)$ form a partition of a subset of the facilities so that the overall expected cost of facilities opened is at most

$$
\sum_k \sum_{i \in N(j_k)} f_i y^*_i \le \sum_{i \in F} f_i y^*_i.
$$

We now fix an iteration $k$ and let $j$ denote the client $j_k$ selected and let $i$ denote the facility $i_k$ opened. The expected cost of assigning $j$ to $i$ is

$$
\sum_{i \in N(j)} c_{ij} x^*_{ij} = C^*_j.
$$

As can be seen from Figure 5.5, the expected cost of assigning an unassigned client $l \in N^2(j)$ to $i$, where the client $l$ neighbors facility $h$ which neighbors client $j$ is at most

$$
c_{hl} + c_{hj} + \sum_{i \in N(j)} c_{ij} x^*_{ij} = c_{hl} + c_{hj} + C^*_j.
$$

By Lemma 4.11, $c_{hl} \le v^*_l$ and $c_{hj} \le v^*_j$, so that this cost is at most $v^*_l + v^*_j + C^*_j$. Then since we chose $j$ to minimize $v^*_j + C^*_j$ among all unassigned clients, we know that $v^*_j + C^*_j \le v^*_l + C^*_l$. Hence the expected cost of assigning $l$ to $i$ is at most

$$
v^*_l + v^*_j + C^*_j \le 2v^*_l + C^*_l.
$$

Thus we have that our total expected cost is no more than

$$
\sum_{i \in F} f_i y^*_i + \sum_{j \in D} (2v^*_j + C^*_j) = \sum_{i \in F} f_i y^*_i + \sum_{i \in F} \sum_{j \in D} c_{ij} x^*_{ij} + 2 \sum_{j \in D} v^*_j
$$ 
$$
\le 3 \text{OPT}.
$$

Note that we were able to reduce the performance guarantee from 4 to 3 because the random choice of facility allows us to include the assignment cost $C^*_j$ in the analysis; instead of bounding only the facility cost by OPT, we can bound both the facility cost and part of the assignment cost by OPT.

One can imagine a different type of randomized rounding algorithm: suppose we obtain an optimal LP solution $(x^*, y^*)$ and open each facility $i \in F$ with probability $y^*_i$. Given the open facilities, we then assign each client to the closest open facility. This algorithm has the nice feature that the expected facility cost is $\sum_{i \in F} f_i y^*_i$. However, this simple algorithm clearly has the difficulty that with non-zero probability, the algorithm opens no facilities at all, and hence the expected assignment cost is unbounded. We consider a modified version of this algorithm later in the book, in Section 12.1.

## 5.9 Scheduling a single machine with release dates

In this section, we return to the problem considered in Section 4.2 of scheduling a single machine with release dates so as to minimize the weighted sum of completion times. Recall that we are given as input n jobs, each of which has a processing time \(p_j > 0\), weight \(w_j \ge 0\), and release date \(r_j \ge 0\). The values \(p_j\), \(r_j\), and \(w_j\) are all nonnegative integers. We must construct a schedule for these jobs on a single machine such that at most one job is processed at any point in time, no job is processed before its release date, and once a job begins to be processed, it must be processed nonpreemptively; that is, it must be processed completely before any other job can be scheduled. If \(C_j\) denotes the time at which job \(j\) is finished processing, then the goal is to find the schedule that minimizes \(\sum_{j=1}^n w_j C_j\).

In Section 4.2, we gave a linear programming relaxation of the problem. In order to apply randomized rounding, we will use a different integer programming formulation of this problem. In fact, we will not use an integer programming formulation of the problem, but an integer programming relaxation. Solutions in which jobs are scheduled preemptively are feasible; however, the contribution of job \(j\) to the objective function is less than \(w_j C_j\) unless job \(j\) is scheduled nonpreemptively. Thus the integer program is a relaxation for any solution corresponding to a nonpreemptive schedule, the objective function value is equal to the sum of weighted completion times of the schedule.

Furthermore, although this relaxation is an integer program and has a number of constraints and variables exponential in the size of the problem instance, we will be able to find a solution to it in polynomial time.

We now give the integer programming relaxation. Let \(T\) equal \(\max_j r_j + \sum_{j=1}^n p_j\), which is the latest possible time any job can be processed in any schedule that processes a job nonpreemptively whenever it can. We introduce variables \(y_{jt}\) for \(j = 1, \dots, n\), \(t = 1, \dots, T\), where

\[
y_{jt} = \begin{cases} 1 & \text{if job } j \text{ is processed in time } [t-1, t) \\ 0 & \text{otherwise} \end{cases}
\]

We derive a series of constraints for the integer program to capture the constraints of the scheduling problem. Since at most one job can be processed at any point in time, for each time \(t = 1, \dots, T\) we impose the constraint

\[
\sum_{j=1}^n y_{jt} \le 1.
\]

Since each job \(j\) must be processed for \(p_j\) units of time, for each job \(j = 1, \dots, n\) we impose the constraint

\[
\sum_{t=1}^T y_{jt} = p_j.
\]

Since no job \(j\) can be processed before its release date, we set

\[
y_{jt} = 0
\]

for each job \(j = 1, \dots, n\) and each time \(t = 1, \dots, r_j\). For \(t = r_j + 1, \dots, T\), obviously we want

\[
y_{jt} \in \{0, 1\}.
\]

Note that this integer program has size that is exponential in the size of the scheduling instance because \(T\) is exponential in the number of bits used to encode \(r_j\) and \(p_j\).

Finally, we need to express the completion time of job \(j\) in terms of the variables \(y_{jt}\), \(j=1, \dots, n\). Given a nonpreemptive schedule, suppose that job \(j\) completes at time \(D\). If we set the variables \(y_{jt}\) to indicate the times at which jobs are processed in the schedule, and so \(y_{jt}=1\) for \(t=D-p_j+1, \dots, D\), whereas \(y_{jt}=0\) otherwise. Observe that if we take the average of the midpoints of each unit of time at which job \(j\) is processed (\(t-\frac{1}{2}\) for \(t=D-p_j+1, \dots, D\)), we get the midpoint of the processing time of the job, namely \(D-\frac{p_j}{2}\). Thus

\(\frac{1}{p_j} \sum_{t=D-p_j+1}^D \left( t - \frac{1}{2} \right) = D - \frac{p_j}{2}.\)

Given the settings of the variables \(y_{jt}\), we can rewrite this as

\(\frac{1}{p_j} \sum_{t=1}^T y_{jt} \left( t - \frac{1}{2} \right) = D - \frac{p_j}{2}.\)

We wish to have variable \(C_j\) represent the completion time of job \(j\). Rearranging terms, then, we set the variable \(C_j\) as follows:

\(C_j = \frac{1}{p_j} \sum_{t=1}^T y_{jt} \left( t - \frac{1}{2} \right) + \frac{p_j}{2}.\)

This variable \(C_j\) underestimates the completion time of job \(j\) when all of the variables \(y_{jt}\) that are set to 1 are not consecutive in time. To see this, first start with the case above in which \(y_{jt}=1\) for \(t=D-p_j+1, \dots, D\) for a completion time \(D\). By the arguments above, \(C_j=D\). If we then modify the variables \(y_{jt}\) by successively setting \(y_{jt}=0\) for some \(t \in [D-p_j+1, D-1]\) and \(y_{jt}=1\) for some \(t \le D-p_j\), it is clear that the variable \(C_j\) only decreases.

The overall integer programming relaxation of the problem we will use is

minimize \(\sum_{j=1}^n w_j C_j\) (5.3)
subject to \(\sum_{j=1}^n y_{jt} \le 1, \quad t=1, \dots, T,\) (5.4)
\(\sum_{t=1}^T y_{jt} = p_j, \quad j=1, \dots, n,\) (5.5)
\(y_{jt} = 0, \quad j=1, \dots, n; t=1, \dots, r_j,\)
\(y_{jt} \in \{0, 1\}, \quad j=1, \dots, n; t=1, \dots, T,\)
\(C_j = \frac{1}{p_j} \sum_{t=1}^T y_{jt} \left( t - \frac{1}{2} \right) + \frac{p_j}{2}, \quad j=1, \dots, n.\) (5.6)

Even though we restrict the variables \(y_{jt}\) to take on integer values, the corresponding linear programming relaxation is well-known to have optimal solutions for which these variables have integer values (for a simpler case of this phenomenon, see Exercise 4.6).

We can now consider a randomized rounding algorithm for this problem. Let \((y^*, C^*)\) be an optimal solution to the integer programming relaxation. For each job \(j\), let \(X_j\) be a random variable which is \(t - \frac{1}{2}\) with probability \(y_{jt}^*/p_j\); observe that by (5.5), \(\sum_{t=1}^T \frac{y_{jt}^*}{p_j} = 1\) so that

