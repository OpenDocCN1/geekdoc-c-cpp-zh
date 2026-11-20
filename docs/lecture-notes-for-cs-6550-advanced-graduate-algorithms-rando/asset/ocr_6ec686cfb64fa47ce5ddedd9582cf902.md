# **Algorithm 24 Greedy algorithm for maximum-cardinality matching (MCM)**

**Initialize:**
1: \( M \leftarrow \emptyset \) \(\triangleright\) invariant: \( M \) will always be a matching

**Process (token** \( (u,v) \) **):**
2: If \( M \cup \{(u,v)\}\) is a matching then
3: \( M \leftarrow M \cup \{u,v\}\)

**Output:** \( M \)

A matching \( M \) of \( G \) is said to be *maximal* if no edge of \( G \) can be added to \( M \) to produce a larger matching. Note that this is not the same as saying that \( M \) is an MCM. For instance, if \( G \) is path of length 3, then the singleton set consisting of the middle edge is a maximal matching but obviously not an MCM.

It is easy to see that Algorithm 24 maintains a maximal matching of the input graph. This immediately implies that it uses at most \( O(n \log n) \) space, since we have \( |M| \le n/2 \) at all times. The quality analysis is not much harder.

# **Theorem 15.2.1.** The output of Algorithm 24 is a 2-approximate MCM.

Proof. Let \( M^* \) be an MCM. Suppose \( |M| < |M^*|/2 \). Each edge in \( M \) "blocks" (prevents from being added to \( M \)) at most two edges in \( M^* \). Therefore, there exists an unblocked edge in \( M^* \) that could have been added to \( M \), contradicting the maximality of \( M \).

We won't discuss MCM any further, but we note that if we are prepared to use more passes over the stream, it is possible to improve the approximation factor. There are various ways to do so and they all use more sophisticated ideas. Of these, one set of algorithms [**?**, **?**] uses the standard combinatorial idea of improving a matching \( M \) by finding an *augmenting path*, which is a path whose edges are alternately in \( M \) and not in \( M \), beginning and ending in unmatched vertices. A different set of algorithms [AG13] uses linear programming duality.

A key takeaway is that for each \( \epsilon > 0 \), we can produce a \( (1 + \epsilon) \)-approximate MCM using \( p_\epsilon \) passes, where \( p_\epsilon \) is a parameter depending only on \( \epsilon \). It remains open whether \( p_\epsilon \) can be made to be at most \( \text{poly}(\epsilon^{-1}) \).

# ## 15.3 Maximum Weight Matching

We now turn to *weighted graphs*, where the goal is to produce a matching of high weight, specifically, an \( A \)-approximate MWM. Although it will be useful to think of an ideal model where edge weights can be positive reals, for space analysis purposes, we think of edge weights as lying in \( [W] \), for some positive integer \( W \). This is reasonable, because we can approximate real numbers using rationals and a clear denominators.

The algorithm uses a strategy of *eviction*: it maintains a current matching, based on edges seen so far. A newly seen edge might be *in conflict* with some edges (at most two) from the current matching. This is undesirable if the new edge is significantly better than the ones it's in conflict with, so in such a case, we take in the new edge and evict those conflicting edges from the current matching. The full logic is given in Algorithm 25.

# **Algorithm 25 Eviction algorithm for maximum-weight matching (MWM)**

**Initialize:**
1: \( M \leftarrow \emptyset \) \(\triangleright\) invariant: \( M \) will always be a matching

**Process (token** \( (u,v,w) \) **):**
2: \( C \leftarrow \{e \in M : n(u,v) \neq \emptyset\} \) \(\triangleright\) current edge conflicts with \( C \); note that \( |C| \in \{1,2\} \)
3: If \( w > (1 + \alpha) w(C) \) then
4: \( M \leftarrow M \cup \{u,v\} \setminus C \) \(\triangleright\) current edge is too good; take it and evict \( C \)

**Output:** \( M \)