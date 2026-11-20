to our algorithm. Similarly, we fix some \(\epsilon > 0\) and \(\delta > 0\). Let \(C := \text{MINCUT}(G)\). This is calculated by using Karger's algorithm discussed in the previous lecture. Finally put \(q := \text{FAIL}_G(p)\) and observe that

\(q = \text{FAIL}_G(p) \ge \Pr(E(G) \setminus E(H) \text{ contains a specific cut}) \ge p^C.\)

Now we consider two cases depending on whether \(p^C\) is greater or smaller than \(n^{-4}\). This defines "polynomially small".

# 3 \(p^C \ge n^{-4}\)

In this case, we show that the Monte Carlo method discussed before actually works. Put \(\ell = \frac{3n^4}{\epsilon^2} \log(2/\delta)\). All in all, we do \(\ell\) trials, and in each trial we create a random \(H\) by tossing coins of bias \(p\), once for each edge of \(G\), and then check if the \(H\) generated is connected. Finally, we output the fraction of the \(H\)'s which were connected.

For \(i = 1, \dots, \ell\), set \(X_i\) equal to 1 if the \(i\)'th trial resulted in a disconnected graph and 0 otherwise, and put \(X = \sum_i X_i\). Since \(\Pr(X_i = 1) = \text{FAIL}_G(p) = q\), \(E(X) = q\ell\). Since the \(X_i\)'s are independent, by Chernoff's bound we have,

```
Pr (|X - E(X)| >= epsilon E(X)) <= 2 exp(-epsilon^2 q l / 3)
<= 2 exp(-epsilon^2 4 n^4 / epsilon^2 log(2/delta))
= 2 exp(-log(2/delta))
= delta.
```

Each trial involves generating the random \(H\), and testing it for connectedness. Checking connectedness takes time \(O(|G|)\). Generating the random \(H\) requires time \(O(|G| \log(1/p))\), assuming that we only have access to unbiased coins. So, total time is \(O(\ell |G| \log(1/p))\), which is polynomial in the size of the input, \(1/\epsilon\) and \(\log(1/\delta)\).

# 4 Enumerating small cuts

In this section we consider the problem of enumerating the "small cuts". This will be used as a subroutine to solve the main problem at hand. The algorithm is a variation of Karger's min-cut algorithm [] to find a cut of size \(\le \alpha C\), where \(\alpha > 1\) is a parameter:

+   1. Pick a random edge and contract it (eliminating self loops and keeping multiple edges).

+   2. Repeat step 1, till there are \(k := \lceil 2\alpha \rceil\) meta-vertices left.

+   3. Choose a random subset \(T\) of these \(k\)-vertices.

+   4. If the cut defined by \(T\) and its complement, has size \(\le \alpha C\), output it.