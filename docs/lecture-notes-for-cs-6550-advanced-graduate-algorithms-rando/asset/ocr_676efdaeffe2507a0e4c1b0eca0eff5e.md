Note that being bipartite is a *monotone* property (just as connectedness is): that is, given a non-bipartite graph, adding edges to it cannot make it bipartite. Therefore, once a streaming algorithm detects that the edges seen so far make the graph non-bipartite, it can stop doing more work. Here is our proposed algorithm.

```
Algorithm 22 Bipartiteness testing
Initialize:
1: \( F \leftarrow \emptyset, \text{flag} \leftarrow 1 \)
Process (token \(\{u, v\}\)):
2: if flag then
3:   if \( F \cup \{\{u, v\}\} \) does not contain a cycle then
4:     \( F \leftarrow F \cup \{\{u, v\}\} \)
5:   else if \( F \cup \{\{u, v\}\} \) contains an odd cycle then
6:     \(\text{flag} \leftarrow 0\)
Output: flag
```

Just like our CONNECTEDNESS algorithm before, this one also maintains the invariant that \( F \) is a subgraph of \( G \) and is a forest. Therefore it uses \( O(n \log n) \) space. Its correctness is guaranteed by the following theorem.

**Theorem 14.3.1.** Algorithm 22 outputs 1 (meaning “yes”) iff the input graph \( G \) is bipartite.

**Proof.** Suppose the algorithm outputs 0. Then \( G \) must contain an odd cycle. This odd cycle does not have a proper 2-coloring, so neither does \( G \). Therefore \( G \) is not bipartite.

Next, suppose the algorithm outputs 1. Let \( \chi : [n] \rightarrow \{0, 1\} \) be a proper 2-coloring of the final forest \( F \) (such a \( \chi \) clearly exists, since forests are bipartite). We claim that \( \chi \) is also a proper 2-coloring of \( G \), which would imply that \( G \) is bipartite and complete the proof.

To prove the claim, consider any edge \( e = \{u, v\} \) of \( G \). If \( e \in F \), then we already have \( \chi(u) \neq \chi(v) \). Otherwise, \( F \cup \{e\} \) must contain an even cycle. Let \( \pi \) be the path in \( F \) obtained by deleting \( e \) from this cycle. Then \( \pi \) runs between \( u \) and \( v \) and has odd length. Since every edge on \( \pi \) is properly colored by \( \chi \), we again get \( \chi(u) \neq \chi(v) \).

The above algorithm description and analysis focuses on space complexity (for a reason: it is the main issue here) and does not address the time required to process each token. It is a good exercise to figure out how to make this processing time efficient as well.

# ## 14.4 Shortest Paths and Distance Estimation via Spanners

Now consider the problem of estimating distances in \( G \). Recall that every graph naturally induces a metric on its vertex set: given two vertices \( x, y \in V(G) \), the distance \( d_G(x, y) \) between them is the length of the shortest \( x \)-to-\( y \) path in \( G \).

```
\( d_G(x, y) := \min(\text{length}(\pi) : \pi \text{ is a path in } G \text{ from } x \text{ to } y), \quad (14.1) \)
```

where the minimum of an empty set defaults to \( \infty \) (i.e., \( d_G(x, y) = \infty \) if there is no \( x \)-to-\( y \) path). In a streaming setting, our problem is to process an input (vanilla) graph stream describing \( G \) and build a data structure using which we can then answer *distance queries* of the form “what is the distance between \( x \) and \( y \)?”

The following algorithm computes an estimate \( \hat{d}(x, y) \) for the distance \( d_G(x, y) \). It maintains a suitable subgraph \( H \) of \( G \) which, as we shall see, satisfies the following property.

```
\( \forall x, y \in [n] : d_G(x, y) \le d_H(x, y) \le t \cdot d_G(x, y), \quad (14.2) \)
```

where \( t \ge 1 \) is an integer constant. The algorithm can then report \( \hat{d}(x, y) = d_H(x, y) \) and this answer will be correct up to an approximation factor of \( t \). A subgraph \( H \) satisfying eq. (14.2) is called a \( t \)-*spanner* of \( G \). Note that the left inequality trivially holds for every subgraph \( H \) of \( G \).