Recall from last class,
for \( k \in \{1, ..., n\} \) and integer \( \ell \ge 0 \),
let \( X_{\ell, k} = \begin{cases} 1 & \text{if zeros}(h(k)) \ge \ell \\ 0 & o/w \end{cases} \)

& let \( Y_{\ell} = \sum_{k: f_k > 0} X_{\ell, k} = |\{k \in S: \text{zeros}(h(k)) \ge \ell\}| \)

Consider the final value of Z.
The alg. outputs \( \hat{Q} = Y_Z 2^Z \)

Let's bound the prob. that \( \hat{Q} \) is a poor approx. of Q:
we want to show that \( \hat{Q} > (1+\epsilon)Q \) or \( \hat{Q} < (1-\epsilon)Q \)
are unlikely.

\( \hat{Q} > (1+\epsilon)Q \iff Y_Z 2^Z > (1+\epsilon)Q \iff Y_Z 2^Z - Q \ge \epsilon Q \)

\& \( \hat{Q} < (1-\epsilon)Q \iff Y_Z 2^Z < (1-\epsilon)Q \iff Y_Z 2^Z - Q < -\epsilon Q \)

So, the alg. FAILS if \( |Y_Z 2^Z - Q| \ge \epsilon Q \)
or \( |Y_Z - \frac{Q}{2^Z}| \ge \frac{\epsilon Q}{2^Z} \)

Note, \( E[Y_Z] = \frac{Q}{2^Z} \)