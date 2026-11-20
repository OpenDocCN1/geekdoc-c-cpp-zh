```
y <- 0
F <- emptyset
l <- 1
while not all connected components of (V, F) are inactive do
    Let C be the set of all active connected components C of (V, F) (p(C, y, pi) > 0 and
    r not in C)
    Increase y_C for all C in C uniformly until either for some e_t in delta(S), C' in C,
    e_t = sum_{S:e_t in delta(S)} y_S or for some C in C, p(C, y, pi) = 0
    if for some C in C, p(C, y, pi) = 0 then
        Make C inactive and remove C from C
    else
        F <- F U {e_t}
        l <- l + 1
Let F' be the connected component of (V, F) containing r
for k <- l - 1 downto 1 do
    if e_k in F' then
        Let C be vertices connected to r by e_k
        if p(C, y, pi) = 0 then
            Remove e_k from F' and remove all edges of F' with both endpoints in C
return F'
```

# Algorithm 14.1: Primal-dual algorithm for the prize-collecting Steiner tree problem.

Suppose we consider removing edge e. Removing e will disconnect some set of vertices C from the root. We check whether p(C, y, pi) = 0. If it is, we remove from F' the edge e and all the edges of F' connecting vertices of C (so that F' remains a tree containing the root). Otherwise we keep edge e.

We show that this algorithm gives us a performance guarantee of 2. As in the case of the generalized Steiner tree algorithm, this result follows from a lemma whose proof we will defer for a few moments.

# Lemma 14.2: Let F' be the tree returned by the algorithm, and let X be the vertices not spanned by F'. In any given iteration in which C is the set of active components,

\(\sum_{C \in \mathcal{C}} |\delta(C) \cap F'| + |\{C \in \mathcal{C} : C \subseteq X\}| \le 2|\mathcal{C}|.\)

From this lemma we can prove the performance guarantee.

# Theorem 14.3: Algorithm 14.1 is a 2-approximation algorithm for the prize-collecting Steiner tree problem.

Proof. Let F' be the final tree containing the root, and let X be the vertices not spanned by F'. We first claim that X can be partitioned into sets X_1, ..., X_k such that the potential p(X_j, y, pi) = 0 for each set X_j. To see this, note that for any vertex in X either it was connected to the root before the edge deletion process or it was not. If it was not connected to the root, then it was in some inactive component I not containing the root, and I was inactive since the potential p(I, y, pi) = 0. If the vertex was connected to the root before the edge deletion process, then it must have been disconnected in some step in which an edge was removed and