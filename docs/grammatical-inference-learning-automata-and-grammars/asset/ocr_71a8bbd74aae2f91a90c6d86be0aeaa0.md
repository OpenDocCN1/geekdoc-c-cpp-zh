Finally when we manipulate letters from two alphabets, one being *final* (the observable alphabet) and the other being *auxiliary* or composed of auxiliary symbols, letters of the final alphabet will be indicated by a, b, c, ..., and letters from the auxiliary alphabet by capital letters A, B, C, .... Strings over the union of the two alphabets will be denoted by Greek symbols \(\alpha, \beta, \gamma \dots\).

# ## 3.1.1 Mathematical preliminaries

+   - \(\mathbb{Q}\) is the set of all rational numbers.
+   - \(\mathbb{N}\) is the set of positive or null integers.
+   - \(\mathbb{R}\) is the set of real numbers.
+   - |X| is the *cardinality* of any finite set X.
+   - max(X) is the maximum value in a set X (if it exists) (min(X) being the minimum value in X).
+   - \(\text{argmax}_{x \in X} (\theta(x))\) denotes one value in X that yields the maximal value over the set X for the function \(\theta\). Note that whereas unicity is often compulsory, we will not follow this line here.
+   - \(\text{argmin}_{x \in X} (\theta(x))\) conversely denotes one value in X that yields the minimal value over the set X for the function \(\theta\).
+   - \([n] = \{1, \dots, n\}\) (and for \(n = 0\), \([0] = \emptyset\)).
+   - We denote \(A \subseteq B\) and \(A \subset B\) for (respectively) "A is a subset of B" and "A is a proper subset of B".
+   - When given a finite set E, a *partition* of E is a set of subsets of E denoted by \(\Pi = \{E_1 \dots E_k\}\) such that on one hand \(\bigcup_{i \in [k]} E_i = E\) and on the other \(\forall i, j \in [k], E_i \cap E_j = \emptyset\). A partition defines an equivalence relation over E: two elements are *equivalent* for \(\Pi\) (denoted by \(x \equiv_\Pi y\)) if they are in the same *class* or *block* of the partition. A partition \(\Pi\) is *finer* than a partition \(\Pi'\) if \(x \equiv_\Pi y \implies x \equiv_{\Pi'} y\).
+   - A *multiset* is a pair \(M = < A, \text{cnt}_M >\) where \(\text{cnt}_M : A \to \mathbb{N} \setminus \{0\}\) returns the number of occurrences of each element of A in M. A is called the *support* of the multiset: \(A = \text{support}(M)\).
+   - We shall denote in extension a multiset as ((a, 2), (b, 3), (c, 1)) or alternatively as \(\ll a, a, b, b, b, c \gg\).
+   - The cardinality of a multiset written \(|M| = \sum_{a \in A} \text{cnt}_M(a)\). Alternatively \(|M| = |\text{support}(M)|\) is the number of different symbols in M.

**Example 3.1.1** Let \(\pi : \mathbb{R} \to \mathbb{R}\) be the sine function. Then we obtain \(\max\{\sin(x) : x \in [0; 2\pi]\} = 1\) whereas \(\text{argmax}_{x \in [0; 2\pi]} (\sin(x)) = \frac{\pi}{2}\).

For \(M = \{(a, 2), (b, 3), (c, 1)\}\) we have \(\text{support}(M) = \{a, b, c\}\). Also, \(|M| = 6\) but \(|M|_{\neq} = 3\).

# ## 3.1.2 Notation in algorithms

The notation \(\mathcal{O}\) corresponds to the asymptotic class. \(\mathcal{O}(f(n))\) stands for the set of all functions dominated asymptotically by function \(n \to f(n)\). That means: \(g \in \mathcal{O}(f(n)) \iff \lim_{n \to \infty} \frac{f(n)}{g(n)} < +\infty\).