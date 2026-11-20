![](bbox=[0.333, 0.106, 0.633, 0.333])

Figure 10.1: An example of the smallest square containing all the points of the instance, and the grid of lines spaced \(\epsilon L/2n\) apart.

coordinate is in the range \([0, O(n)]\). Thus for any tour in the original instance of cost \(C\), its cost in the nice instance is at least \(\frac{8n}{\epsilon L}(C - \epsilon L)\) and at most \(\frac{8n}{\epsilon L}(C + \epsilon L)\).

Let OPT be the cost of an optimal tour in the original instance, OPT' the cost of an optimal tour in the corresponding nice instance, C' the cost of the tour returned by the PTAS on the nice instance, and C the cost of the corresponding tour in the original instance. We know that \(C' \le (1 + \epsilon) \text{OPT}'\). Furthermore, it must be the case that OPT' is no more than the cost of the optimal tour of the original instance in the corresponding nice instance, so that \(\text{OPT}' \le \frac{8n}{\epsilon L}(\text{OPT} + \epsilon L)\). Putting everything together, we have that

\(\frac{8n}{\epsilon L}(C - \epsilon L) \le C' \le (1 + \epsilon) \text{OPT}' \le (1 + \epsilon) \frac{8n}{\epsilon L}(\text{OPT} + \epsilon L),\)

or

\(C - \epsilon L \le (1 + \epsilon)(\text{OPT} + \epsilon L).\)

Recalling that \(L \le \text{OPT}\), we have that

\(C \le (1 + 3\epsilon + \epsilon^2) \text{OPT}.\)

Choosing \(\epsilon\) suitably small will allow us to obtain a tour of cost at most \((1 + \epsilon') \text{OPT}\) for any choice of \(\epsilon'\).

From here on, we assume we have a nice Euclidean TSP instance, and we show how to obtain a PTAS for such instances.

In order to perform dynamic programming on nice instances, we need to structure the problem so that we can build up a solution from smaller subproblems. To do this, we are going to recursively divide the plane into squares in a way that involves randomization. First, we will describe the recursive division without randomization, and then we will introduce the randomization.

As in the proof of Lemma 10.1, we let \(L\) be the length of a side of the smallest square containing all the points of the instance. Let \(L'\) be the smallest power of 2 that is at least \(2L\). We will take a square of side length \(L'\) around the points of the instance and divide it into