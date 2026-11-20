of “short proof” do we have in mind? Take the example of the decision variant of the knapsack problem given above. For any “Yes” instance, in which there is a feasible subset of items of value at least $C$, a short proof of this fact is a list of the items in the subset. Given the knapsack instance and the list, an algorithm can quickly verify that the items in the list have total size at most $B$, and total value at least $C$. Note that for any “No” instance, then no possible list of items will be convincing.

We now attempt to formalize this rough idea as follows. A short proof is one whose encoding is bounded by some polynomial in the size of the instance. An easily verifiable proof is one that can be verified in time bounded by a polynomial in the size of the instance and the proof. This gives the following definition.

# Definition B.2: A decision problem is said to be in the problem class NP if there exists a verification algorithm $A(\cdot, \cdot)$ and two polynomials, $p_1$ and $p_2$, such that:

+   1. for every “Yes” instance $x$ of the problem, there exists a proof $y$ with $|y| \le p_1(|x|)$ such that $A(x, y)$ outputs “Yes”,

+   2. for every “No” instance $x$ of the problem, for all proofs $y$ with $|y| \le p_1(|x|)$, $A(x, y)$ outputs “No”,

+   3. the running time of $A(x, y)$ is $O(p_2(|x| + |y|))$.

NP stands for non-deterministic polynomial time.

Observe that nothing precludes a decision problem in NP from having a polynomial-time algorithm. However, the central problem of complexity theory is whether *every* problem in NP has a polynomial-time algorithm. This is usually expressed as the question of whether the class P of decision problems with polynomial-time algorithms is the same as the class NP, or more succinctly, as whether P = NP.

As an approach to this problem, it has been shown that there are problems in NP that are representative of the entire class, in the sense that if they have polynomial-time algorithms, then P = NP, and if they do not, then P $\neq$ NP. These are the NP-complete problems. To define NP-completeness, we will need the notion of a polynomial-time reduction.

# Definition B.3: Given two decision problems $A$ and $B$, there is a polynomial-time reduction from $A$ to $B$ (or $A$ reduces to $B$ in polynomial time) if there is a polynomial-time algorithm that takes as input an instance of $A$ and produces as output an instance of $B$ and has the property that a “Yes” instance of $B$ is output if and only if a “Yes” instance of $A$ is input.

We will use the symbol $\le$ to denote a polynomial-time reduction so that we write $A \le B$ if $A$ reduces to $B$ in polynomial time. Sometimes the symbol $\le_m^p$ is used in the literature to denote a polynomial-time reduction. We can now give a formal definition of NP-completeness.

# Definition B.4 (NP-complete): A problem $B$ is NP-complete if $B$ is in NP, and for every problem $A$ in NP, there is a polynomial-time reduction from $A$ to $B$.

The following theorem is now easy to show.

# Theorem B.5: Let $B$ be an NP-complete problem. If $B$ has a polynomial-time algorithm, then P = NP.

Proof. It is easy to see that P $\subseteq$ NP. To show that NP $\subseteq$ P, pick any problem $A \in$ NP. For any instance of the problem $A$, we can run our polynomial-time reduction from $A$ to $B$ and use the polynomial-time algorithm for $B$. We return “Yes” if this algorithm returns “Yes”, and “No”