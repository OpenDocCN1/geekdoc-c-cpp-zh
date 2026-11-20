+   - Perform some initial processing to determine a lower bound, \( c \), on \( \Delta(\sigma, S^*) \).
+   - Let \( p = \lceil \log_{1+\epsilon}(\alpha/\epsilon) \rceil \). From now on, keep \( p \) instances of \( \mathscr{A} \) running at all times, with thresholds increasing geometrically by factors of \( (1+\epsilon) \). The lowest threshold is initially set to \( c(1+\epsilon) \).
+   - Whenever \( q \le p \) of the instances fail, start up \( q \) new instances of \( \mathscr{A} \) using the summaries from the failed instances to "replay" the stream so far. When an instance fails, kill all other instances with a lower threshold. Alternatively, we can pretend that when an instance with threshold \( c(1+\epsilon)^i \) fails, its threshold is raised to \( c(1+\epsilon)^{i+p} \).
+   - Having processed all of \( \sigma \), output the summary from the instance of \( \mathscr{A} \) that has the lowest threshold.

# 13.5.1 Space Bounds

In the above algorithm, let \( s_0 \) denote the space required to determine the initial lower bound, \( c \). Also, let \( s_{\mathscr{A}} \) denote the space required by an instance of \( \mathscr{A} \); we assume that this quantity is independent of the threshold with which \( \mathscr{A} \) is run. Then the space required by the above algorithm is

\(\max\{s_0, p s_{\mathscr{A}}\} = O\left(s_0 + \frac{s_{\mathscr{A}}}{\epsilon} \log \frac{\alpha}{\epsilon}\right).\)

In the case of \( k \)-center, using the initialization section of the Doubling Algorithm to determine \( c \) gives us \( s_0 = O(k) \). Furthermore, using the 2-threshold algorithm given at the end of Section 13.4, we get \( s_{\mathscr{A}} = O(k) \) and \( \alpha = 2 \). Therefore, for \( k \)-center, we have an algorithm running in space \( O((k/\epsilon) \log(1/\epsilon)) \).

# 13.5.2 The Quality of the Summary

Consider a run of Guha's algorithm on an input stream \( \sigma \). Consider the instance of \( \mathscr{A} \) that had the smallest threshold (among the non-failed instances) when the input ended. Let \( t \) be the final threshold being used by this instance. Suppose this instance had its threshold raised \( j \) times overall. Let \( \sigma_i \) denote the portion of the stream \( \sigma \) between the \( (i-1) \)th and \( i \)th raising of the threshold, and let \( \sigma_{j+1} \) denote the portion after the last raising of the threshold. Then

\(\sigma = \sigma_1 \circ \sigma_2 \circ \cdots \circ \sigma_{j+1},\)

Let \( S_i \) denote the summary computed by this instance of \( \mathscr{A} \) after processing \( \sigma_i \); then \( S_{j+1} \) is the final summary. During the processing of \( S_i \), the instance was using threshold \( t_i = t / (1+\epsilon)^{p(j-i+1)} \). Since \( p = \lceil \log_{1+\epsilon}(\alpha/\epsilon) \rceil \), we have \( (1+\epsilon)^p \ge \alpha/\epsilon \), which gives \( t_j \le (\epsilon/\alpha)^{j-i+1} t \). Now, by Property 1 of an \( \alpha \)-threshold algorithm, we have

\(\Delta(S_{j-1} \circ \sigma, S_i) \le \alpha(\epsilon/\alpha)^{j-i+1} t, \quad \text{for } 1 \le i \le j+1,\) (13.2)

where we put \( S_0 = \varnothing \). Since \( \Delta \) is metric, by (13.1), after the simplification \( \sigma[S] = S \), we have

\(\Delta(\sigma_1 \circ \cdots \circ \sigma_j, S_i) \le \Delta(S_{j-1} \circ \sigma_i, S_i) + \Delta(\sigma_1 \circ \cdots \circ \sigma_{i-1}, S_{i-1}).\) (13.3)

Using (13.3) repeatedly, we can bound the cost of the algorithm's final summary as follows.

\(\Delta(\sigma, S_{j+1}) = \Delta(\sigma_1 \circ \cdots \circ \sigma_{j+1}, S_{j+1}) \le \sum_{i=1}^{j+1} \Delta(S_{i-1} \circ \sigma_i, S_i)\)
\(\le \sum_{i=1}^{j+1} \alpha(\epsilon/\alpha)^{j-i+1} t \quad \text{(by (13.2))}\)
\(\le \alpha t \sum_{i=0}^{\infty} \left(\frac{\epsilon}{\alpha}\right)^i = (\alpha + O(\epsilon))t.\)

Meanwhile, since \( t \) was the smallest threshold for a non-failed instance of \( \mathscr{A} \), we know that \( \mathscr{A} \) fails when run with threshold \( t/(1+\epsilon) \). By Property 2 of an \( \alpha \)-threshold algorithm, we have

\(\Delta(\sigma, S^*) \ge \frac{t}{1+\epsilon}.\)