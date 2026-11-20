
## Corollary A.3 (Complementary slackness): Let \(\bar{x}\) and \(\bar{y}\) be feasible solutions to the LPs \((P)\) and \((D)\), respectively. Then \(\bar{x}\) and \(\bar{y}\) obey the complementary slackness conditions if and only if they are optimal solutions to their respective LPs.

Proof. If \(\bar{x}\) and \(\bar{y}\) are optimal solutions, then by strong duality the two inequalities (A.5) and (A.6) must hold with equality, which implies that the complementary slackness conditions are obeyed. Similarly, if the complementary slackness conditions are obeyed, then (A.5) and (A.6) must hold with equality, and it must be the case that \(\sum_{j=1}^m c_j \bar{x}_j = \sum_{i=1}^m b_i \bar{y}_i\). By weak duality, \(\sum_{j=1}^n c_j x_j \ge \sum_{i=1}^m b_i y_i\) for any feasible \(x\) and \(y\) so therefore \(\bar{x}\) and \(\bar{y}\) must both be optimal.

So far we have only discussed the case in which the LPs \((P)\) and \((D)\) are feasible, but of course it is possible that one or both of them are infeasible. The following theorem tells us that if the primal is infeasible and the dual is feasible, the dual must be unbounded; that is, given a feasible \(y\) with objective function value \(z\), then for any \(z' > z\) there exists a feasible \(y'\) of value \(z'\). Similarly, if the dual is infeasible and the primal is feasible, then the primal is unbounded: given feasible \(x\) with objective function value \(z\), then for any \(z' < z\) there exists a feasible \(x'\) with value \(z'\). If an LP is not unbounded, we say it is bounded.

## Theorem A.4: For primal and dual LPs \((P)\) and \((D)\), one of the following four statements must hold: \((i)\) both \((P)\) and \((D)\) are feasible; \((ii)\) \((P)\) is infeasible and \((D)\) is unbounded; \((iii)\) \((P)\) is unbounded and \((D)\) is infeasible; or \((iv)\) both \((P)\) and \((D)\) are infeasible.

Sometimes in the design of approximation algorithms it is helpful to take advantage of the fact that if an LP is feasible, there exist algorithmic solutions of a particular form, called basic feasible solutions. Furthermore, if an optimal solution exists, then there exists an basic optimal solution; that is, an optimal solution that is also a basic feasible solution. Most linear programming algorithms will return a basic optimal solution. Consider the canonical primal LP: there are \(n + m\) constraints and \(n\) variables. A basic solution is obtained by selecting \(n\) of the constraints, treating them as equalities, and solving the resulting \(n \times n\) linear system (assuming the system is consistent and the \(n\) constraints are linearly independent). The solution might not be feasible since we ignored some of the constraints. The oldest and most frequently used linear programming algorithm, called the simplex method, works by moving from basic solution to basic solution, at each step swapping a constraint outside of the linear system for another in the linear system in a particular manner, eventually reaching a basic feasible solution, then finally a basic optimal solution.

In this appendix, we briefly review the concepts of NP-completeness and reductions. We will use the knapsack problem of Section 3.1 as a running example. Recall that in the knapsack problem, we are given a set of n items \( I = \{1, ..., n\} \), where each item \( i \) has a value \( v_i \) and a size \( s_i \). All sizes and values are positive integers. The knapsack has capacity \( B \), where \( B \) is also a positive integer. The goal is to find a subset of items \( S \subseteq I \) that maximizes the value \( \sum_{i \in S} v_i \) of items in the knapsack subject to the constraint that the total size of these items is no more than the capacity; that is, \( \sum_{i \in S} s_i \le B \).

Recall the definition of a polynomial-time algorithm.

## Definition B.1: An algorithm for a problem is said to run in polynomial time, or said to be a polynomial-time algorithm, with respect to a particular model of computer (such as a RAM) if the number of instructions executed by the algorithm can be bounded by a polynomial in the size of the input.

More formally, let \( x \) denote an instance of a given problem; for example, an instance of the knapsack problem is the number \( n \) of items, the numbers \( s_i \) and \( v_i \) giving the sizes and values of the items, and the number \( B \) giving the size of the knapsack. To present the instance as an input to an algorithm \( A \) for the problem, we must encode it in bits in some fashion; let \( |x| \) be the number of bits in the encoding of \( x \). Then \( |x| \) is called the size of the instance or the instance size. Furthermore, we say that \( A \) is a polynomial-time algorithm if there exists a polynomial \( p(n) \) such that the running time of \( A \) is \( O(p(|x|))\).

We will need the concept of a decision problem. A decision problem is one whose output is either “Yes” or “No”. It is not difficult to think of decision problems related to optimization problems. For instance, consider a decision variant of the knapsack problem in which, in addition to inputs \( B \), and \( v_i \) and \( s_i \) for every item \( i \), there is also an input \( C \), and the problem is to output “Yes” if the optimum solution to the knapsack instance has value at least \( C \), and “No” otherwise. The instances of a decision problem can be divided into “Yes” instances and “No” instances; that is, instances in which the correct output for the instance is “Yes” (or “No”). The class P contains all decision problems that have polynomial-time algorithms.

Roughly speaking, the class NP is the set of all decision problems such that for any “Yes” instance of the problem, there is a short, easily verifiable “proof” that the answer is “Yes”. Additionally, for each “No” instance of the problem, no such “proof” is convincing. What kind of “short proof” do we have in mind? Take the example of the decision variant of the knapsack problem given above. For any “Yes” instance, in which there is a feasible subset of items of value at least $C$, a short proof of this fact is a list of the items in the subset. Given the knapsack instance and the list, an algorithm can quickly verify that the items in the list have total size at most $B$, and total value at least $C$. Note that for any “No” instance, then no possible list of items will be convincing.

We now attempt to formalize this rough idea as follows. A short proof is one whose encoding is bounded by some polynomial in the size of the instance. An easily verifiable proof is one that can be verified in time bounded by a polynomial in the size of the instance and the proof. This gives the following definition.

## Definition B.2: A decision problem is said to be in the problem class NP if there exists a verification algorithm $A(\cdot, \cdot)$ and two polynomials, $p_1$ and $p_2$, such that:

- 1. for every “Yes” instance $x$ of the problem, there exists a proof $y$ with $|y| \le p_1(|x|)$ such that $A(x, y)$ outputs “Yes”,
- 2. for every “No” instance $x$ of the problem, for all proofs $y$ with $|y| \le p_1(|x|)\), $A(x, y)\) outputs “No”,
- 3. the running time of $A(x, y)\) is $O(p_2(|x| + |y|))$.

NP stands for non-deterministic polynomial time.

Observe that nothing precludes a decision problem in NP from having a polynomial-time algorithm. However, the central problem of complexity theory is whether *every* problem in NP has a polynomial-time algorithm. This is usually expressed as the question of whether the class P of decision problems with polynomial-time algorithms is the same as the class NP, or more succinctly, as whether P = NP.

As an approach to this problem, it has been shown that there are problems in NP that are representative of the entire class, in the sense that if they have polynomial-time algorithms, then P = NP, and if they do not, then P $\neq$ NP. These are the NP-complete problems. To define NP-completeness, we will need the notion of a polynomial-time reduction.

## Definition B.3: Given two decision problems $A$ and $B$, there is a polynomial-time reduction from $A$ to $B$ (or $A$ reduces to $B$ in polynomial time) if there is a polynomial-time algorithm that takes as input an instance of $A$ and produces as output an instance of $B$ and has the property that a “Yes” instance of $B$ is output if and only if a “Yes” instance of $A$ is input.

We will use the symbol $\le$ to denote a polynomial-time reduction so that we write $A \le B$ if $A$ reduces to $B$ in polynomial time. Sometimes the symbol $\le_m^p$ is used in the literature to denote a polynomial-time reduction. We can now give a formal definition of NP-completeness.

## Definition B.4 (NP-complete): A problem $B$ is NP-complete if $B$ is in NP, and for every problem $A$ in NP, there is a polynomial-time reduction from $A$ to $B$.

The following theorem is now easy to show.

## Theorem B.5: Let $B$ be an NP-complete problem. If $B$ has a polynomial-time algorithm, then P = NP.

Proof. It is easy to see that P $\subseteq$ NP. To show that NP $\subseteq$ P, pick any problem $A \in$ NP. For any instance of the problem $A$, we can run our polynomial-time reduction from $A$ to $B$ and use the polynomial-time algorithm for $B$. We return “Yes” if this algorithm returns “Yes”, and “No”
