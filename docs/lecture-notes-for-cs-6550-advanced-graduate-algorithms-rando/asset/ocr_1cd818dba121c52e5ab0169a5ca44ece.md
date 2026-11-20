In this unit, we will only study algorithms in a vanilla (i.e., insertion-only) streaming setting.

# 14.1.1 Semi-Streaming Space Bounds

Unfortunately, most of the interesting things we may want to compute for a graph provably require \(\Omega(n)\) space in a streaming model, even allowing multiple passes over the input stream. These include such basic questions as “Is \(G\) connected?” and even “Is there a path from \(u\) to \(v\) in \(G\)?” where the vertices \(u\) and \(v\) are known beforehand. We shall prove such results when we study lower bounds, in later units.

Therefore, we have to reset our goal. Where \((\log n)^{O(1)}\) space used to be the holy grail for basic data stream algorithms, for several graph problems, the quest for a good space bound has to stop at \(O(n\text{polylog } n)\) space. Algorithms achieving such a space bound have come to be known as “semi-streaming” algorithms. Alternatively, we say that such an algorithm run in “semi-streaming space.” Note that an algorithm that guarantees a space bound of \(O(n^\alpha)\) for any constant \(\alpha < 2\) is already achieving sublinear space, when the input graph is dense enough, because \(m\) could be as high as \(\Omega(n^2)\).

# 14.2 The Connectedness Problem

Our first problem is CONNECTEDNESS: decide whether or not the input graph \(G\), which is given by a stream of edges, is connected. This is a Boolean problem—the answer is either 0 (meaning “no”) or 1 (meaning “yes”)—and so we require an exact answer. We could consider randomized algorithms, but we won’t need to.

For this problem, as well as all others in this unit, the algorithm will consist of maintaining a subgraph of \(G\) satisfying certain conditions. For CONNECTEDNESS, the idea is to maintain a spanning forest, \(F\). As \(G\) gets updated, \(F\) might or might not become a tree at some point. Clearly \(G\) is connected iff it does.

The algorithm below maintains \(F\) as a set of edges. The vertex set is always \([n]\).

```
Algorithm 21 Graph connectivity
Initialize:
1: \(F \leftarrow \varnothing\), flag \(\leftarrow 0\)
Process (token \(\{u, v\}\)):
2: if flag and \(F \cup \{\{u, v\}\}\) does not contain a cycle then
3: \(F \leftarrow F \cup \{\{u, v\}\}\)
4: if \(|F| = n - 1\) then flag \(\leftarrow 1\)
Output: flag
```

We have already argued the algorithm’s correctness. Its space usage is easily seen to be \(O(n \log n)\), since we always have \(|F| \le n - 1\), and each edge of \(F\) requires at most \(2 \lceil \log n \rceil = O(\log n)\) bits to describe.

The well-known UNION-FIND data structure can be used to do the work in the processing section quickly. To test acyclicity of \(F \cup \{\{u, v\}\}\), we simply check if root(\(u\)) and root(\(v\)) are distinct in the data structure.

# 14.3 The Bipartiteness Problem

A bipartite graph is one whose vertices can be partitioned into two disjoint sets—\(L\) and \(R\), say—so that every edge is between a vertex in \(L\) and a vertex in \(R\). Equivalently, a bipartite graph is one whose vertices can be properly colored using two colors.\(^1\) Our next problem is BIPARTITENESS: determine whether or not the input graph \(G\) is bipartite.

\(^1\) A coloring is proper if, for every edge \(e\), the endpoints of \(e\) receive distinct colors.