C contains the median by our assumption on \(\ell\) and \(u\), and it is small enough to sort efficiently. So, we sort \(C\) and find the \((\frac{n+1}{2} - |S_{\le \ell}|)^{\text{th}}\) smallest element, which is the median of \(S\).

To find \(\ell\) and \(u\), choose a random subset \(R \subseteq S\) of size \(n^{3/4}\), and sort it. It is hard to sample a true subset, so instead choose \(R\) by sampling \(n^{3/4}\) elements randomly with replacement, creating a multiset. We let

\(\ell = \left( \frac{n^{3/4}}{2} - \sqrt{n} \right)^{\text{th}} \text{smallest element} \quad \text{and} \quad u = \left( \frac{n^{3/4}}{2} + \sqrt{n} \right)^{\text{th}} \text{smallest element}\)

using \(\sqrt{n}\) intuitively as the standard deviation (and also because this is what makes the analysis work out nicely). This is the entire algorithm, with the condition that the algorithm returns failure if the randomly chosen \(\ell\) and \(u\) are not good enough (either the median is not between them, or they are too far apart):

```
Algorithm 1: Randomized Find Median with high probability
input :
List S of n integers, n odd
output:
The median of S, or FAIL
1 R <- choose n^{3/4} elements from S (u.a.r. and with replacement);
2 sort R;
3 \ell <- (\frac{n^{3/4}}{2} - \sqrt{n})^{th} smallest element of R;
4 u <- (\frac{n^{3/4}}{2} + \sqrt{n})^{th} smallest element of R;
5 C <- {x \in S | \ell \le x \le u}, S_{<\ell} <- {x \in S | x < \ell}, S_{>u} <- {x \in S | x > u};
6 if |S_{<\ell}| \ge \frac{n}{2} or |S_{>u}| \ge \frac{n}{2} then
7 output FAIL;
8 if |C| > 4n^{3/4} then
9 output FAIL;
10 else
11 sort C;
12 output (\frac{n+1}{2} - |S_{\le \ell}|)^{th} smallest element of C;
```

Note that the above algorithms works as long as the elements in \(S\) are distinct (consider the case where \(S\) contains only many copies of 1, then \(C\) will always have size \(n\)) If \(S\) is allowed to have repeat elements, then the algorithm must be slightly modified so that in line 5, the comparisons being done take into account a total order defined on the elements (for example, where ties are broken based on the original index in the list \(S\)).

# 2.3 Analysis

# 2.3.1 Runtime Analysis

Claim 2.2. The randomized find median with high probability algorithm runs in \(O(n)\) time.

Proof. Sampling \(n^{3/4}\) elements with replacement takes \(o(n)\) time. Then, sorting \(R\) takes

\(O(n^{3/4} \log n^{3/4}) = o(n) \text{ time}\)

After sorting, finding \(\ell\) and \(u\) are both \(O(1)\) operations. Partitioning \(S\) into \(C, S_{<\ell},\) and \(S_{>u}\) can easily (naively) be done by passing over \(S\) and comparing each element to both \(\ell\) and \(u\). This clearly takes \(O(n)\) time. Checking the sizes of each of the sets in the partition is constant time, and assuming FAIL was not outputted, then sorting \(C\) takes

\(O(4n^{3/4} \log 4n^{3/4}) = o(n) \text{ time}\)