**Theorem 5.3** Let \( P \) be a probability matrix with no entries equal to 0. Then there is a unique probability vector \( X \) such that \( PX = X \). If \( V_0 \) is any probability vector, then \( \lim_{n \to \infty} P^n V_0 = X \).

The vector \( X \) in Theorem 5.3 is called the **equilibrium vector**.

# EXERCISES

**5.17** Find the equilibrium vector for the following matrices:

+   (a) \(\begin{bmatrix} 0.3 & 0.5 \\ 0.7 & 0.5 \end{bmatrix}\)
+   
+   (b) \(\begin{bmatrix} 0.1 & 0.3 & 0.2 \\ 0.4 & 0.7 & 0.1 \\ 0.5 & 0 & 0.7 \end{bmatrix}\)
+   
+   (c) \(\begin{bmatrix} 0.6 & 0.1 \\ 0.4 & 0.9 \end{bmatrix}\)
+   
+   (d) \(\begin{bmatrix} 0.2 & 0.8 & 0.2 \\ 0.4 & 0.1 & 0.2 \\ 0.4 & 0.1 & 0.6 \end{bmatrix}\)

**5.18** Denote the matrix in Exercise 5.17(a) by \( P \). Let \( V_0 = [1, 0]' \). Compute values of \( P^n V_0 \) until the answer agrees with the computed equilibrium vector to within two decimal places. Repeat for the matrix in Exercise 5.17(c).

**5.19** In Exercises 5.17(a) and 5.17(c), prove that \( Y = [1, -1]' \) is an eigenvector. What is the corresponding eigenvalue? Then reason as in Example 5.1, page 271, to show that Theorem 5.3 on page 285 is true for these matrices.

**5.20** I tend to be rather moody at times. If I am in a good mood today, there is an 80% chance I will still be in a good mood tomorrow. But if I am grumpy today, there is only a 60% chance that my mood will be good tomorrow.

+   (a) Describe the transition matrix for this situation.
+   
+   (b) If I am in a good mood today, what is the probability that I will be in a good mood three days from now?
+   
+   (c) Over the long term, what percentage of the time am I in a good mood?

**5.21** The following exercises refer to Example 5.5 on page 283:

+   (a) Suppose that on Monday morning we have equal numbers of cars at each location—that is, \( V_0 = \frac{1}{3}[1, 1, 1]' \). What will the distribution be on Tuesday? On Wednesday? Do not compute eigenvectors to answer this part.
+   
+   (b) Find the equilibrium vector \( X \).
+   
+   (c) Given that the characteristic polynomial for \( P \) is \( p(\lambda) = -\lambda(\lambda - 1)(\lambda - 0.5) \), find eigenvectors \( Y_1 \) and \( Y_2 \) corresponding, respectively, to the eigenvalues \( \lambda = 0 \) and \( \lambda = 0.5 \).