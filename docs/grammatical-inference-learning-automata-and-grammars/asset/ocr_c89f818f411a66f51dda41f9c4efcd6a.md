Eigen-vectors) and computing the smallest (in dimension) hyper-planes containing the images of all the points.

We can then, at least implicitly, take the pre-images of the hyperplanes as languages, and say that these are the inferred languages.

# Example 11.4.1

Suppose the learning sample consists of

```
$S_+ \{abca, abaac, bbacaaa\}$
```

If we use the Parikh kernel, we would like to learn the following equation:

```
$x_a - x_b - x_c = 1$
```

This in turn corresponds to the language:

```
$\{w \in \{a, b, c\}^* : |w|_a - |w|_b - |w|_c = 1\}$
```

Given that we can do this for any string kernel \(\kappa\), we call these \(\kappa\)-planar languages. More formally, given a string kernel \(\kappa\) and its associated feature map \(\phi : \Sigma^* \to H\), where \(H\) is the feature space (some Hilbert space), we can define:

# Definition 11.4.1 (\(\kappa\)-planar language)

A language \(L \subseteq \Sigma^*\) is \(\kappa\)-planar if\(_{def}\) there is a finite set of strings \((u_1, \dots, u_n)\) such that \(L = \{w \in \Sigma^* : \exists \alpha_1 \dots \alpha_n \in \mathbb{R} : \sum_{i \in [n]} \alpha_i = 1 \land \phi(w) = \sum_{i \in [n]} \alpha_i \phi(u_i)\}\).

# Definition 11.4.2 (Hyper-plane)

For any language \(L \subseteq \Sigma^*\) the **hyper-plane** defined by (all affine combinations of) \(\hat{L}\) is:

```
$H(L) = \{h \in H : \exists n > 0, w_1, \dots, w_n \in L, \alpha_1, \dots, \alpha_n \in \mathbb{R} \text{ such that } \sum_{i \in [n]} \alpha_i = 1, \sum_{i \in [n]} \alpha_i \phi(w_i) = h\}$.
```

\(H(L)\) is the smallest hyper-plane that contains the image of \(L\). Notice that \(L\) can be finite or infinite.

# Definition 11.4.3 (Pre-image of hyper-plane)

The language \(\hat{L}\) is defined as the pre-image of this hyper-plane:

```
\(\hat{L} = \{w \in \Sigma^* : \phi(w) \in H(L)\}\)
```

# Example 11.4.2

Consider the language over \(\Sigma = \{a, b\}\) :

```
$L_{ab} = \{u \in \Sigma^* : |u|_a = |u|_b\}$
```

This language contains all strings such that the number of a is equal to the number of b. aabb, abaababb belong to \(L_{ab}\). If we consider the Parikh kernel and the associated feature map, we can see that:

```
\(\phi^P(L_{ab}) = \{(x, x) : x \ge 0\}\)
```