So, if we calculate all the \(R^{(k)}\), then we have \(R\). But there is a trick we can employ to avoid finding them all.

To see this, suppose there exists a path of 16 steps from vertex 8 to vertex 3. If the graph is *directed*, meaning that \(A\) is not symmetric, then it may be the case that there is no path from vertex 3 that eventually returns to that node. If so, then

\(R_{83}^{(16)} = 1\) (12.16)

but

\(R_{83}^{(k)} = 0, k > 16\) (12.17)

So it would seem that we do indeed need to calculate all the \(R^{(k)}\). But we can actually avoid that, by first making a small modification to our graph: We add artificial “edges” from every vertex to itself. In matrix terms, this means setting the diagonal elements of \(A\) to 1.

Now, in our above example we have

\(R_{83}^{(k)} = 1, k \ge 16\) (12.18)

since, after step 16, we can keep going from vertex 3 to itself \(k - 16\) times.

This saves us a lot of work—we need compute only \(R^{(n-1)}\). So, how can we do this? We need one last ingredient:

\(R^{(k)} = b(A^k)\) (12.19)

Why is this true? For instance, think of trying to go from vertex 2 to vertex 7 in two steps. Here are the possibilities:

+   - go from 2 to 1 and then from 1 to 7 or
+   - go from 2 to 2 and then from 2 to 7 or
+   - go from 2 to 3 and then from 3 to 7 or
+   - ...