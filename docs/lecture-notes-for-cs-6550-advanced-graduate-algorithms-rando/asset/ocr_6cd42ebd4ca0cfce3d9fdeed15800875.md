# Now to see 'Pairwise independence'.

Fix $S_j \& S_\ell$ and consider some $z \in S_j \setminus S_\ell$.

$Pr(Y_j=a, Y_\ell=b) = Pr(Y_j=a | Y_\ell=b) Pr(Y_\ell=b)$

$= Pr(Y_j=a | Y_\ell=b) \dots$

we just showed this.

Reveal all $X_i$'s but $X_z$

Then w.p. $\frac{1}{2}$ $X_z=1$ \& $Y_j$ flips

\& w.p. $\frac{1}{2}$ $\exists X_z=0$ \& $Y_j$ is the same

Therefore, $Pr(Y_j=a | Y_\ell=b)$

$= Pr(Y_j=a | X_1, \dots, X_b \setminus X_z)$

$= \frac{1}{2}$

\& thus $Pr(Y_j=a, Y_\ell=b) = \frac{1}{4}$ .