PROOF.- Let \(\varphi \in C^\infty([0, 1])\). We can write

```
\(\varphi(x) - \varphi(y) = \int_y^x \frac{d}{d\xi} \varphi(\xi) d\xi.\)
```

The Cauchy–Schwarz inequality leads to

```
\(|\varphi(x) - \varphi(y)| \le \left| \int_y^x \frac{d}{d\xi} \varphi(\xi) d\xi \right| \le \sqrt{|x-y|} \sqrt{\int_0^1 \left| \frac{d}{d\xi} \varphi(\xi) \right|^2 d\xi} \le \sqrt{|x-y|} \|\varphi\|_{H^1}.\)
```

By the density of \(C^\infty([0, 1])\) in \(H^1([0, 1])\), we extend this relation to the functions of \(H^1([0, 1])\), which proves their continuity: \(H^1([0, 1]) \subset C^0([0, 1])\). The last estimate implies even a stronger consequence: the embedding of \(H^1([0, 1])\) in \(C^0([0, 1])\) is compact. Indeed, if \((u_n)_{n \in \mathbb{N}}\) is a bounded sequence in \(H^1([0, 1])\), then there exists \(C > 0\), such that for all \(n \in \mathbb{N}\), \(x, y \in [0, 1]\), we have \(|u_n(x) - u_n(y)| \le C \sqrt{|x-y|}\). The sequence \((u_n)_{n \in \mathbb{N}}\) is therefore equicontinuous on \([0, 1]\). The estimate (2.9) shows that it is also equibounded. Thus, the Arzela–Ascoli theorem [GOU 11, theorem 7.49] implies that \((u_n)_{n \in \mathbb{N}}\) is compact on \(C^0([0, 1])\).

To justify [2.9], we will use a duality argument. Let \(\varphi \in C_c^\infty([0, 1])\). We introduce an auxiliary function \(\theta \in C^\infty([0, 1])\), such that \(0 \le \theta(x) \le 1\) for all \(x \in [0, 1]\), \(\theta(x) = 1\) for \(x \in [3/4, 1]\) and \(\theta(x) = 0\) for \(x \in [0, 1/4]\). We therefore write

```
\(\psi(x) = \int_0^x \varphi(y) dy - \theta(x) \int_0^1 \varphi(y) dy.\)
```

We have

```
\(\psi \in C_c^\infty([0, 1]), \quad |\psi(x)| \le K \|\varphi\|_{L^1}\)
```

(for a certain constant \(K > 0\) that depends on the auxiliary function \(\theta\)). For \(u \in H^1([0, 1])\), we get

```
\(\left| \int_0^1 u(x) \varphi(x) dx \right| = \left| \int_0^1 u(x) \frac{d}{dx} \psi(x) dx + \int_0^1 \varphi(y) dy \int_0^1 u(x) \frac{d}{dx} \theta(x) dx \right| = \left| \int_0^1 \frac{d}{dx} u(x) \psi(x) dx + \int_0^1 \varphi(y) dy \int_0^1 u(x) \frac{d}{dx} \theta(x) dx \right| \le (K + \|\theta\|_{H^1}) \|u\|_{H^1} \|\varphi\|_{L^1}.\)
```