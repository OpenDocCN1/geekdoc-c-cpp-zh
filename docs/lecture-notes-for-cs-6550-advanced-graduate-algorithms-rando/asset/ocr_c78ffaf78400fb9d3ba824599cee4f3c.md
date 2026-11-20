# # Counting Triangles

When analyzing a large graph, an important class of algorithmic problems is to count how frequently some particular pattern occurs in the graph. Perhaps the most important such pattern is a triangle, i.e., a triple of vertices \(\{u, v, w\}\) such that \(\{u, v\}\), \(\{v, w\}\) and \(\{u, w\}\) are all edges in the graph. Counting (or estimating) the number of triangles gives us a useful summary of the "community forming" tendency of the graph: especially relevant when the graph is a social network, for instance.

We shall consider the problem of counting (or estimating) the number of triangles in a graph. It turns out that this estimation problem is a rare example of a natural graph problem where a truly low-space (as opposed semi-streaming) solution is possible. Moreover, a *sketching* algorithm is possible, which means that we can solve the problem even in a turnstile model.

# ## 17.1 A Sampling-Based Algorithm

Given a vanilla graph stream describing a graph \(G = (V, E)\), where \(V = [n]\), we want to estimate \(T(G)\), the number of triangles in \(G\).

Unfortunately, we *cannot* estimate \(T(G)\) efficiently, in the sense of multiplicative approximation, no matter how loose the factor. The reason is that using a single pass, we require \(\Omega(n^2)\) simply to distinguish the cases \(T(G) = 0\) and \(T(G) \ge 1\). Later in the course, we shall see how to prove such a lower bound.

In light of the above, we will need to relax our goal. One way to do so is to aim for *additive* error in our estimate, instead of multiplicative error. Another way—the one that has become standard in the literature and that we shall use here—is to multiplicatively approximate \(T(G)\) *under a promise* that \(T(G) \ge T\), for some lower bound \(T \ge 1\). The higher this lower bound, the more restricted our space of valid inputs. Accordingly, we will aim for algorithms whose space complexity is a decreasing function of \(T\).

Here is an algorithm (in outline form) that uses the simple primitive of *reservoir sampling* that we had seen in Section 6.2.

+   1. Pick an edge \(\{u, v\}\) uniformly at random from the stream, using reservoir sampling.

+   2. Based on the above, pick a vertex \(w\) uniformly at random from \(V \setminus \{u, v\}\).

+   3. Then, if \(\{u, w\}\) and \(\{v, w\}\) appear after \(\{u, v\}\) in the stream, then output \(m(n-2)\) else output 0.

A little thought shows that a single pass suffices to carry out all of the above steps. One can show that the above algorithm, after suitable parallel repetition, provides an \((\epsilon, \delta)\)-estimate for \(T(G)\) using space \(O(\epsilon^{-2} \log \delta^{-1} mn / T)\), under the promise that \(T(G) \ge T\). The outline is as follows. First, one shows that the algorithm's output is an unbiased estimator for \(T(G)\). Next, one computes a variance bound and uses Chebyshev's inequality to obtain the claimed space bound. The details are fairly straightforward given what has come before in the course.