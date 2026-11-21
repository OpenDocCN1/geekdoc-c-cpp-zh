By construction, \( f_n \) maps \( C \) in \( F \) and is a continuous mapping over \( C \) (since \( \Psi \) and \( \psi_i \) are). Furthermore, for all \( x \in C \), \( f_n(x) \) arises as a convex combination of \( \{y_1, \dots, y_{N_n}\} \), which are elements of \( C \). Thus, by the convexity of \( C \), we have \( f_n(x) \in C \). Finally, \( C \) being contained in \( F \), a finite-dimensional space, we can apply Brouwer's theorem to \( f_n : C \to C \): there exists \( x_n \in C \subset B \), such that \( f_n(x_n) = x_n \).

Now, the sequence \( (x_n)_{n \in \mathbb{N}} \) is bounded, because its values are in \( B \); we can thus extract from it a subsequence, such that \( (f(x_{n_k}))_{k \in \mathbb{N}} \) converges towards \( x \in \overline{f(B)} \subset B \). As for all \( k \in \mathbb{N} \), we have \( \|f(x_{n_k}) - x_{n_k}\| = \|f(x_{n_k}) - f_{n_k}(x_{n_k})\| \le \frac{1}{n_k} \), we obtain

```
\(\lim_{k \to +\infty} x_{n_k} = x.\)
```

Finally, \( f \) being continuous, we also have

```
\(\lim_{k \to +\infty} f(x_{n_k}) = f(x) = x.\)
```

It remains to establish theorem A4.1. This is a classic result for which it is good to make a demonstration. We shall start by demonstrating Brouwer's theorem in the case where the set \( C \) is the closed unit ball \( B(0, 1) \) of \( \mathbb{R}^N \). The proof is based upon reductio ad absurdum. The key point is to first note that

+   (*) if \( f : B(0, 1) \to B(0, 1) \) is continuous and has no fixed point in \( B(0, 1) \) then we can construct a continuous mapping \( \varphi \) for which the image of \( B(0, 1) \) is the sphere \( \mathbb{S}^{N-1} \) and such that \( \varphi_{|\mathbb{S}^{N-1}} \) is the identity transformation.

We shall next show that there are actually no such continuous mappings from the ball over the sphere.

We thus assume that \( f : B(0, 1) \to B(0, 1) \) is continuous and has no fixed point. Thus, \( x \mapsto |x - f(x)| \) is continuous and strictly positive over the compact set \( B(0, 1) \). Thus, there exists \( \epsilon > 0 \), such that \( |x - f(x)| \ge \epsilon > 0 \) for all \( x \in B(0, 1) \). We seek \( \varphi \) of the form

```
\(\varphi(x) = x - \tau(x)(x - f(x)), \quad \tau : B(0, 1) \to \mathbb{R}.\)
```

Saying that \( \varphi(x) \in \mathbb{S}^{N-1} \) is the same as requiring

```
\(|x - \tau(x)(x - f(x))|^2 = 1 = |x|^2 - 2\tau(x)x \cdot (x - f(x)) + \tau(x)^2|x - f(x)|^2.\)
```