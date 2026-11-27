
- 3. Let A be the matrix that you used to approximate the roots of \(p(\lambda)\) in Exercise 2. The command [X,D]=eig(A) produces a matrix X whose columns form a basis of eigenvectors for A. The corresponding eigenvalues appear as the diagonal entries of D. In MATLAB, let V be the column of X corresponding to \(\lambda = -5\). Normalize V by entering V=V/V(1,1). What do you notice about the entries of V? Do the other eigenvectors of A exhibit a similar pattern? Use this observation to describe the eigenvectors for the matrix in the formula given in Exercise 2 in terms of the roots of the characteristic polynomial. Prove your answer.

- 4. Find a \(4 \times 4\) matrix A whose characteristic polynomial is \(p(\lambda) = \lambda^4 + 3\lambda^2 - 5\lambda + 7\). Then use the MATLAB eig command to approximate the roots.

## 5.1.2 Application to Markov Processes

Example 5.1 on page 271 can be described in terms of a concept from probability called a "Markov process." A probabilist would say that a news reader in Metropolis can be in one of two states: he or she is either a "Jupiter reader" or a "Planet reader." Let us refer to Jupiter reading as state 1 and Planet reading as state 2. Saying that 10% of the Jupiter readers change to the Planet every year means that the probability of a given reader changing from state 1 to state 2 in a given year is 0.1, which is exactly the (2, 1) entry of the transition matrix. In general, the (i, j) entry is the probability of changing from state j to i. What makes this a Markov process is the independence of the transition probabilities of either the current or past readership.

Here is another example of a Markov process:

### EXAMPLE 5.5

The Gauss Auto Rental Agency in Chicago has offices at two airports, O'Hare and Midway, as well as one downtown in the Loop. Table 5.1 shows the probabilities that a car rented at one particular location will be returned to some other location. Assuming that all cars are returned by the end of the day and that the agency does not move cars itself from office to office, what fraction of its total fleet, on the average, is available at each of its offices?

| | O'Hare | Midway | Loop |
|---|---|---|---|
| O'Hare | 0.7 | 0.1 | 0.2 |
| Midway | 0.2 | 0.6 | 0.2 |
| Loop | 0.5 | 0.3 | 0.2 |

Solution. In this example we define the three states by saying that a given car can be at O'Hare, at Midway, or in the Loop. Let H, M, and L denote, respectively, the fraction of the total fleet initially in each place: O'Hare, Midway, and the Loop. Then at the end of a day we expect the fractions for each of the respective offices to be

$$
H_1 = 0.7H + 0.2M + 0.5L
$$
$$
M_1 = 0.1H + 0.6M + 0.3L
$$
$$
L_1 = 0.2H + 0.2M + 0.2L
$$

Thus, the transition matrix is

$$
P = \begin{bmatrix} 0.7 & 0.2 & 0.5 \\ 0.1 & 0.6 & 0.3 \\ 0.2 & 0.2 & 0.2 \end{bmatrix} \quad (5.7)
$$

Remark. It should be noted that, in matrix (5.7), \(p_{ij}\) is the probability of changing from the \(j\)th state to the \(i\)th, contrary to what one might expect. Thus, \(P_{23} = 0.3\), which is the probability of changing from the third state \(L\) to the second state \(M\).

In a general (finite) Markov process, we are studying a system that is describable in terms of a finite number of states numbered 1 through \(n\). We assume that each individual (a probabilist would say “sample”) occupies one and only one of the states. It is also assumed that the system changes periodically and the probability \(p_{ij}\) of changing from state \(j\) to state \(i\) is known and independent of how many individuals occupied any of the states at any given time. The matrix \(P = [p_{ij}]\) is referred to as the **transition matrix**.

The \(p_{ij}\) are of course nonnegative and less than or equal to 1, since they are probabilities. Notice that the entries in each column of the transition matrix from Example 5.5 total to 1. The same statement is true for all transition matrices because an individual who was in state \(j\) before the transition occurred must wind up in one of the \(n\) possible states after the transition. These comments lead to the following definition:

Definition 5.3 An \(n \times n\) matrix \(P\) is a probability matrix if the entries of \(P\) are all nonnegative and the sum of the entries in each column is 1.

For a general Markov process, we usually use the fraction of the total population rather than percentages to measure the occupancy of any given state. Thus, our state vectors are \(n \times 1\) column vectors having nonnegative entries that total 1. Such vectors are called **probability vectors**.

If we begin in a state defined by a probability vector \(V_0\), then after the first transition we will be in state \(V_1 = PV_0\), where \(P\) is the transition matrix. After the next transition we will be in state \(V_2 = PV_1 = P^2V_0\). In general, the \(n\)th state will be \(V_n = P^nV_0\). The sequence of vectors \(V_0, V_1, \dots, V_n, \dots\) is a “Markov chain.”

The following theorem, whose proof is beyond the scope of this text, is fundamental to the study of Markov processes. Some of the exercises indicate the proof of Theorem 5.3 in specific cases.

**Theorem 5.3** Let \(P\) be a probability matrix with no entries equal to 0. Then there is a unique probability vector \(X\) such that \(PX = X\). If \(V_0\) is any probability vector, then \(\lim_{n \to \infty} P^n V_0 = X\).

The vector \(X\) in Theorem 5.3 is called the **equilibrium vector**.

## EXERCISES

### 5.17

Find the equilibrium vector for the following matrices:

- (a) \(\begin{bmatrix} 0.3 & 0.5 \\ 0.7 & 0.5 \end{bmatrix}\)
- (b) \(\begin{bmatrix} 0.1 & 0.3 & 0.2 \\ 0.4 & 0.7 & 0.1 \\ 0.5 & 0 & 0.7 \end{bmatrix}\)
- (c) \(\begin{bmatrix} 0.6 & 0.1 \\ 0.4 & 0.9 \end{bmatrix}\)
- (d) \(\begin{bmatrix} 0.2 & 0.8 & 0.2 \\ 0.4 & 0.1 & 0.2 \\ 0.4 & 0.1 & 0.6 \end{bmatrix}\)

### 5.18

Denote the matrix in Exercise 5.17(a) by \(P\). Let \(V_0 = [1, 0]'\). Compute values of \(P^n V_0\) until the answer agrees with the computed equilibrium vector to within two decimal places. Repeat for the matrix in Exercise 5.17(c).

### 5.19

In Exercises 5.17(a) and 5.17(c), prove that \(Y = [1, -1]'\) is an eigenvector. What is the corresponding eigenvalue? Then reason as in Example 5.1, page 271, to show that Theorem 5.3 on page 285 is true for these matrices.

### 5.20

I tend to be rather moody at times. If I am in a good mood today, there is an 80% chance I will still be in a good mood tomorrow. But if I am grumpy today, there is only a 60% chance that my mood will be good tomorrow.

- (a) Describe the transition matrix for this situation.
- (b) If I am in a good mood today, what is the probability that I will be in a good mood three days from now?
- (c) Over the long term, what percentage of the time am I in a good mood?

### 5.21

The following exercises refer to Example 5.5 on page 283:

- (a) Suppose that on Monday morning we have equal numbers of cars at each location—that is, \(V_0 = \frac{1}{3}[1, 1, 1]'\). What will the distribution be on Tuesday? On Wednesday? Do not compute eigenvectors to answer this part.
- (b) Find the equilibrium vector \(X\).
- (c) Given that the characteristic polynomial for \(P\) is \(p(\lambda) = -\lambda(\lambda - 1)(\lambda - 0.5)\), find eigenvectors \(Y_1\) and \(Y_2\) corresponding, respectively, to the eigenvalues \(\lambda = 0\) and \(\lambda = 0.5\).
- (d) Find constants \(a, c_1, \text{and } c_2\) such that
  $$V_0 = aX + c_1Y_1 + c_2Y_2$$ (5.8)
  where \(V_0\) is as in part (a). Use your answer to find the distribution in five weeks.
- (e) Show (without using Theorem 5.3) that for all probability vectors \(V_0\) (not just the \(V_0\) in part (c)) \(P^n V_0\) approaches \(X\) as \(n \to \infty\), where \(X\) is as in part (b). [Hint: Express \(V_0\) as in equation (5.8) and show that \(a = 1\) by summing the components of the vectors on each side of this equation.]

### 5.22

In a certain market, there are three competing brands of cereal: brands X, Y, and Z. In any given month 40% of Brand X users switch to either Brand Y or Brand Z, with equal numbers going to each. Similarly, 30% of Brand Y users and 20% of Brand Z users switch, with the switchers divided equally between the other two brands.

- (a) What is the transition matrix for this situation?
- (b) What is the expected market share for each brand?

### 5.23

Let \(P\) be an \(n \times n\) probability matrix and let \(Z\) be an \(n \times 1\) matrix. Prove that the sum of the entries in \(PZ\) is the same as that of the entries in \(Z\).

### 5.24

Prove that the product of two probability matrices is a probability matrix.
[Hint: Use Exercise 5.23.]

### 5.25

Let
$$
P = \begin{bmatrix} 0.1 & 0.5 & 0.2 \\ 0.3 & 0 & 0.4 \\ 0.6 & 0.5 & 0.4 \end{bmatrix}
$$

- (a) Which of the hypotheses of Theorem 5.3 does \(P\) not satisfy?
- (b) Show that \(P^2\) satisfies all the hypotheses of Theorem 5.3.
- (c) Use the result from part (b), together with Theorem 5.3, to prove that, for all probability vectors \(V\), \(\lim_{n \to \infty} P^{2n} V = X\), where \(X\) is the unique probability vector such that \(P^2 X = X\).
- (d) For \(X\) as in part (c), prove that \(PX = X\). [Hint: \(PX = P \lim_{n \to \infty} P^{2n} V = \lim_{n \to \infty} P^{2n} (PV)\).]
- (e) Use the result of part (d) to prove that for all probability vectors \(V\), \(\lim_{n \to \infty} P^{2n+1} V = X\), where \(X\) is as in part (c). This result, together with part (c), shows that \(\lim_{n \to \infty} P^n V = X\), proving that Theorem 5.3 holds for \(P\).

### 5.26

Let \(P\) be an \(n \times n\) probability matrix and let \(X = [1, 1, \dots, 1]^t\) be the \(n \times 1\) matrix, all whose entries are 1. What is \(PX\)? (Try some examples if you are not sure.) How does it follow that \(\det(P - I) = 0\)? How does this relate to proving Theorem 5.3?
