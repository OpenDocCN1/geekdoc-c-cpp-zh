The following examples provide the first applications of this strategy.

# EXAMPLE 1.2.6. The Euler characteristic of $\mathbb{P}^n$ is the integral of the Euler class of the tangent bundle:

```
$\chi(\mathbb{P}^n) = \int_{\mathbb{P}^n} e(T\mathbb{P}^n).$
```

Using the standard action of $(C^*)^{n+1}$ on $\mathbb{P}^n$ from Example 1.1.3 (or any other torus action with the same fixed points), we compute

```
$\int_{\mathbb{P}^n} e(T\mathbb{P}^n) = \sum_{j=0}^n \frac{e(i_j^* T\mathbb{P}^n)}{e(N_j/\mathbb{P}^n)} = \sum_{j=0}^n \frac{e(i_j^* T\mathbb{P}^n)}{e(i_j^* T\mathbb{P}^n)} = n + 1.$
```

# EXERCISE 1.2.7. Use localization to compute $\chi(\text{Gr}(k,n))$.

# EXAMPLE 1.2.8. We know that $\int_{\mathbb{P}^2} H^2 = 1$, so let's try to recover this using localization. If we choose the canonical lift of $H$, as described in Example 1.1.3, we compute

```
$\int_{\mathbb{P}^2} H^2 = \sum_{j=0}^2 \frac{i_j^* H^2}{e(i_j^* T\mathbb{P}^2)} = \frac{\alpha_0^2}{(\alpha_0 - \alpha_1)(\alpha_0 - \alpha_2)} + \frac{\alpha_1^2}{(\alpha_1 - \alpha_0)(\alpha_1 - \alpha_2)} + \frac{\alpha_2^2}{(\alpha_2 - \alpha_0)(\alpha_2 - \alpha_1)} = \cdots = 1,$
```

where the last step required a bit of magical cancellation. If, instead, we lift the class $H \in H^2(\mathbb{P}^2)$ to $H - \alpha_2 \in H_T^2(\mathbb{P}^2)$, then the computation would only involve two summands:

```
$\int_{\mathbb{P}^2} H^2 = \cdots = \frac{(\alpha_0 - \alpha_2)^2}{(\alpha_0 - \alpha_1)(\alpha_0 - \alpha_2)} + \frac{(\alpha_1 - \alpha_2)^2}{(\alpha_1 - \alpha_0)(\alpha_1 - \alpha_2)} = \cdots = 1,$
```

and the cancellation becomes slightly less magical. Thus, we see how different choices of lifts can change the complexity of the localization computations.

# EXERCISE 1.2.9. Find a lift of $H^*$ so that only one fixed point contributes to the computation of $\int_{\mathbb{P}^n} H^n = 1$.

# EXERCISE 1.2.10. Let $T = (C^*)^{n+1}$ act on $\overline{\mathcal{M}}_{0,0}(\mathbb{P}^n, d)$ by post-composing each stable map with the standard action of $T$ on $\mathbb{P}^n$.

+   (a) Prove that the stable map

```
$\mathbb{P}^1 \to \mathbb{P}^n$
```

```
$[x_0, x_1] \mapsto [x_0^d, x_1^d, 0, \dots, 0]$
```

is a fixed point of the $T$-action.

+   (b) What is the rank of the normal bundle to this fixed point?

+   (c) What is the equivariant Euler class of the normal bundle to this fixed point?