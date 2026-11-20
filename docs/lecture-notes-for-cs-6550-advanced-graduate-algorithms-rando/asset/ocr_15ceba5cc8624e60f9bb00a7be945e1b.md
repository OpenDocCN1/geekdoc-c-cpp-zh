By the claim, the prob. x & y collide is
\(\le 4 \sum_{l=1}^{\infty} \frac{3^{-l}}{n} = 4 \times \frac{1}{2} \times \frac{1}{n} = \frac{2}{n}\)

Hence, # of expected collisions with x is O(1)

So when adding x into S there's O(1)
other elements that are moved in expectation.

# Proof of claim: induct on l.

Base case: l=1 so edge [scribble] i->j or j->i

Fix i & j. Prob. x $\in$ S has h(x)=i & h(x)=j (or reverse)

is 2/n^2

Summing over x $\in$ S

Prob of edge i->j or j->i is

\(\le m \frac{2}{n^2} \le \frac{1}{3n}\) for n > 6m.