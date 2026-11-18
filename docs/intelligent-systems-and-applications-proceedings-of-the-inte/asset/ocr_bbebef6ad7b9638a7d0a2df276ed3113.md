$j < k < n$, such that $s[1] = s[j-1]$, $s[i] = s[k+1]$ and $s[k] = s[i+1]$, then we have a 3-PBI to act on $s$ without involving its last character.

For example, let $s = 010101$. Since $s[1] = s[4-1]$, $s[1] = s[4+1]$ and $s[4] = s[1+1]$ (i.e., $i=1, j=4$ and $k=4$), $PBI_{1,4,4}(s) = 110001 = 101$ and clearly it is a 3-PBI operation.

# **Lemma 1.** Let $s$ be a fully binary normalized string of length $n$ and $n \ge 5$. We always have 3-PBI to perform on $s$.

**Proof.** As strings are normalized, there are only two kinds of fully binary normalized strings, either beginning with 01010 or 10101. Thus, for these strings, we can always find that the first character is equal to the third and fifth characters, as well as the second character is equal to the fourth character. According to Property 2, we can find a 3-PBI to perform on $s$ (i.e., $PBI_{1,4,4}(s)$) such that the beginning substring of $s$ with length five becomes either 101 or 010 in the normalized string of $PBI_{1,4,4}(s)$. Q.E.D.

Based on Lemma 1, we can further derive a lower bound for the problem of sorting by prefix block-interchanges on binary strings as described in the following theorem.

# **Theorem 1.** Given a fully binary normalized string $s$ of length $n$, if $s$ is ending with 1, then the lower bound of $d_{sort}(s)$ is $\lceil \frac{n-2}{3} ceil$, otherwise, the lower bound of $d_{sort}(s)$ is $\lceil \frac{n-1}{3} ceil$.

**Proof.** Let us first consider a fully normalized binary string $s$ whose ending character is 1. The best case is that every one in a sequence of prefix block-interchanges to sort $s$ eliminates three characters. Therefore, the lower bound of sorting distance by prefix block-interchanges on fully normalized binary strings ending with 1 is $\lceil \frac{n-2}{3} ceil$.

Let $s$ be a fully normalized binary string whose ending character is 0. To sort $s$, we need to find some prefix block-interchanges that can eliminate the number of $n-2$ characters from $s$ and also bring 1 to the last position. To bring 1 to the last position of $s$, we need to use a special prefix block-interchange to exchange a prefix of $s$ with a suffix of $s$. In this case, this prefix block-interchange eliminates at most two characters. For example, $PBI_{2,6,7}(0101010) = 100101 = 10101$. Therefore, the lower bound of $d_{sort}(s)$ on binary strings ending with 0 is $\lceil \frac{n-2-2}{3} ceil + 1 = \lceil \frac{n-1}{3} ceil$. Q.E.D.

In the following, we design a linear time algorithm to optimally sort a fully normalized binary string by PBIs. We also show that the PBI sorting distance obtained by our algorithm is equivalent to the lower bound of the problem we derived in Theorem 1. For convenience, we categorize the fully normalized binary strings into the following two classes: (1) fully normalized binary strings ending with 1 and (2) Fully normalized binary strings ending with 0.

Suppose that $s$ is a fully normalized binary string of length $n$ that ends with 1. Clearly, we have $n \ge 2$, since $s$ is fully. Let $n = 2$. Then, we have $s = 01$, which is sorted and hence we don't need to use any PBI. In this case, the number of the used