# Now let's prove the 2 claims.

# Proof of claim 1:

+   - Let $E_B = \text{BAD edges of } G_j$.

+   - We'll define $f: E_B \to \binom{E_j}{2}$ so that:

for all $e_1 \neq e_2 \in E_B, f(e_1) \cap f(e_2) = \emptyset$

Thus, each $e \in E_B$ has a distinct pair of edges in $E_j$ & hence: $|E_B| \le |E_j|/2$, which proves the claim.

# Here's the function f:

for each $(v,w) \in E_j$ Direct it from the lower degree endpoint to the higher Degree one (Choose arbitrarily if same Degrees)

Suppose for $(v,w) \in E_B$ its Directed $v \to w$ so $Q_{G_j}(v) \le Q_{G_j}(w)$. 

Since $(v,w) \in E_B$ so it's BAD Then $v \& w$ are BAD, by defn.