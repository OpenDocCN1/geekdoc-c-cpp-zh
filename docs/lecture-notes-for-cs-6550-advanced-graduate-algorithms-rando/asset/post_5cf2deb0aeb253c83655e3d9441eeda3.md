
- 5.13 Show that the \(O(\log n)\) factor in Corollary 5.30 can be replaced with \(O(\log n / \log \log n)\) by using Theorem 5.23.

- 5.14 Show that there is a linear programming relaxation for the integer multicommodity flow problem of Section 5.10 that is equivalent to the linear program (5.10) but has a number of variables and constraints that are bounded by a polynomial in the input size of the flow problem.

## Chapter Notes

The textbooks of Mitzenmacher and Upfal [226] and Motwani and Raghavan [228] give more extensive treatments of randomized algorithms.

A 1967 paper of Erdős [99] on the maximum cut problem showed that sampling a solution uniformly at random as in Theorem 5.3 gives a solution whose expected value is at least half the sum of the edge weights. This is one of the first randomized approximation algorithms of which we are aware. This algorithm can also be viewed as a randomized version of a deterministic algorithm given by Sahni and Gonzalez [257] (the deterministic algorithm of Sahni and Gonzalez is given in Exercise 5.2).

Raghavan and Thompson [247] were the first to introduce the idea of the randomized rounding of a linear programming relaxation. The result for integer multicommodity flows in Section 5.11 is from their paper.

Random sampling and randomized rounding are most easily applied to unconstrained problems, such as the maximum satisfiability problem and the maximum cut problem, in which any solution is feasible. Even problems such as the prize-collecting Steiner tree problem and the uncapacitated facility location problem can be viewed as unconstrained problems: we merely need to select a set of vertices to span or facilities to open. Randomized approximation algorithms for constrained problems exist, but are much rarer.

The results for the maximum satisfiability problem in this chapter are due to a variety of authors. The simple randomized algorithm of Section 5.1 is given by Yannakakis [293] as a randomized variant of an earlier deterministic algorithm introduced by Johnson [179]. The “biased coins” algorithm of Section 5.3 is a similar randomization of an algorithm of Lieberherr and Specker [216]. The randomized rounding, “better of two”, and non-linear randomized rounding algorithms in Sections 5.4, 5.5, and 5.6 respectively are due to Goemans and Williamson [137].

The derandomization of randomized algorithms is a major topic of study. The method of conditional expectations given in Section 5.2 is implicit in the work of Erdős and Selfridge [101], and has been developed by Spencer [271].

The randomized algorithm for the prize-collecting Steiner tree problem in Section 5.7 is an unpublished result of Goemans.

The algorithm of Section 5.8 for uncapacitated facility location is due to Chudak and Shmoys [77].

The scheduling algorithm of Section 5.9 is due to Schulz and Skutella [261]. The algorithm for solving the integer programming relaxation of this problem is due to Goemans [132], and the \(\alpha\)-point algorithm that uses a single value of \(\alpha\) is also due to Goemans [133].

Chernoff [71] gives the general ideas used in the proof of Chernoff bounds. Our proofs of these bounds follow those of Mitzenmacher and Upfal [226] and Motwani and Raghavan [228].

The randomized algorithm for 3-coloring a dense 3-colorable graph is due to Arora, Karger, and Karpinski [16]; a deterministic algorithm for the problem had earlier been given by Edwards [97]. Theorems 5.31 and 5.32 are due to Khanna, Linial and Safra [190] (see also Guruswami and Khanna [152]) and Dinur, Mossel, and Regev [90] respectively.
Exercises 5.4 and 5.5 are due to Goemans and Williamson [137]. Exercise 5.6 is due to Trevisan [279, 280]. Exercise 5.7 is due to Norton [237]. Ageev and Sviridenko [1] gave the algorithm and analysis in Exercise 5.8, while Exercise 5.9 is also due to Ageev and Sviridenko [2, 3]. The algorithm for the uniform labeling problem in Exercise 5.10 is due to Kleinberg and Tardos [197]; the uniform labeling problem models a problem arising in image processing. Exercise 5.12 is an unpublished result of Williamson.

## Randomized rounding of semidefinite programs

We now turn to a new tool which gives substantially improved performance guarantees for some problems. So far we have used linear programming relaxations to design and analyze various approximation algorithms. In this section, we show how nonlinear programming relaxations can give us better algorithms than we know how to obtain via linear programming; in particular we use a type of nonlinear program called a semidefinite program. Part of the power of semidefinite programming is that semidefinite programs can be solved in polynomial time.

We begin with a brief overview of semidefinite programming. Throughout the chapter we assume some basic knowledge of vectors and linear algebra; see the notes at the end of the chapter for suggested references on these topics. We then give an application of semidefinite programming to approximating the maximum cut problem. The algorithm for this problem introduces a technique of rounding the semidefinite program by choosing a random hyperplane. We then explore other problems for which choosing a random hyperplane, or multiple random hyperplanes, is useful, including approximating quadratic programs, approximating clustering problems, and coloring 3-colorable graphs.

### 6.1 A brief introduction to semidefinite programming

Semidefinite programming uses symmetric, positive semidefinite matrices, so we briefly review a few properties of these matrices. In what follows, \(X^T\) is the transpose of the matrix \(X\), and vectors \(v \in \Re^n\) are assumed to be column vectors, so that \(v^T v\) is the inner product of \(v\) with itself, while \(vv^T\) is an \(n\) by \(n\) matrix.

> Definition 6.1: A matrix \(X \in \Re^{n \times n}\) is positive semidefinite iff for all \(y \in \Re^n\), \(y^T X y \ge 0\).

Sometimes we abbreviate "positive semidefinite" as "psd." Sometimes we will write \(X \succeq 0\) to denote that a matrix \(X\) is positive semidefinite. Symmetric positive semidefinite matrices have some special properties which we list below. From here on, we will generally assume (unless otherwise stated) that any psd matrix \(X\) is also symmetric.

> Fact 6.2: If \(X \in \Re^{n \times n}\) is a symmetric matrix, then the following statements are equivalent:

- 1. \(X\) is psd;
- 2. \(X\) has non-negative eigenvalues;
- 3. \(X = V^T V\) for some \(V \in \Re^{m \times n}\) where \(m \le n\);
- 4. \(X = \sum_{i=1}^n \lambda_i w_i w_i^T\) for some \(\lambda_i \ge 0\) and vectors \(w_i \in \Re^n\) such that \(w_i^T w_i = 1\) and \(w_i^T w_j = 0\) for \(i \ne j\).

A semidefinite program (SDP) is similar to a linear program in that there is a linear objective function and linear constraints. In addition, however, a square symmetric matrix of variables can be constrained to be positive semidefinite. Below is an example in which the variables are \(x_{ij}\) for \(1 \le i, j \le n\).

maximize or minimize \(\sum_{i,j} c_{ij} x_{ij}\)
subject to \(\sum_{i,j} a_{ijk} x_{ij} = b_k, \forall k\),
           \(x_{ij} = x_{ji}, \forall i, j\),
           \(X = (x_{ij}) \succeq 0\).

Given some technical conditions, semidefinite programs can be solved to within an additive error of \(\epsilon\) in time that is polynomial in the size of the input and \(\log(1/\epsilon)\). We explain the technical conditions in more detail in the notes at the end of the chapter. We will usually ignore the additive error when discussing semidefinite programs and assume that the SDPs can be solved exactly, since the algorithms we will use do not assume exact solutions, and one can usually analyze the algorithm that has additive error in the same way with only a small loss in performance guarantee.

We will often use semidefinite programming in the form of vector programming. The variables of vector programs are vectors \(v_i \in \Re^n\), where the dimension \(n\) of the space is the number of vectors in the vector program. The vector program has an objective function and constraints that are linear in the inner product of these vectors. We write the inner product of \(v_i\) and \(v_j\) as \(v_i \cdot v_j\), or sometimes as \(v_i^T v_j\). Below we give an example of a vector program.

maximize or minimize \(\sum_{i,j} c_{ij} (v_i \cdot v_j)\)
subject to \(\sum_{i,j} a_{ijk} (v_i \cdot v_j) = b_k, \forall k\),
           \(v_i \in \Re^n, i = 1, ..., n\).

We claim that in fact the SDP (6.1) and the vector program (6.2) are equivalent. This follows from Fact 6.2: in particular, it follows since a symmetric \(X\) is psd if and only if \(X = V^T V\) for some matrix \(V\). Given a solution to the SDP (6.1), we can take the solution \(X\), compute in polynomial time a matrix \(V\) for which \(X = V^T V\) (to within small error, which we again will ignore), and set \(v_i\) to be the \(i\)th column of \(V\). Then \(x_{ij} = v_i^T v_j = v_i \cdot v_j\), and the \(v_i\) are a feasible solution of the same value to the vector program (6.2). Similarly, given a solution \(v_i\) to the vector program, we construct a matrix \(V\) whose \(i\)th column is \(v_i\), and let \(X = V^T V\). Then \(X\) is symmetric and psd, with \(x_{ij} = v_i \cdot v_j\), so that \(X\) is a feasible solution of the same value for the SDP (6.1).
