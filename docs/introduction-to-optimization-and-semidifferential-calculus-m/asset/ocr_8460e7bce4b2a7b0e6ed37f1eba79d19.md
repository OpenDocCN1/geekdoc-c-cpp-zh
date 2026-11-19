Proof. (i) By definition, \(T_U^p(x) \subset T_U(x)\). Let \(h \in C_U(x)\). Since \(d_U(x') = 0\) for \(x' \in \overline{U}\),

```
\limsup_{\substack{t \downarrow 0 \\ x' \in \overline{U} \to x \\ x' \notin U \to x}} \frac{d_U(x' + th) - d_U(x')}{t} = \limsup_{\substack{t \downarrow 0 \\ x' \notin U \to x \\ x' \in \overline{U} \to x}} \frac{d_U(x' + th)}{t} = 0
```

and, since the function \(d_U\) is positive,

```
0 = \limsup_{\substack{t \downarrow 0 \\ x' \in \overline{U} \to x \\ x' \notin U \to x}} \frac{d_U(x' + th) - d_U(x')}{t} \ge \liminf_{\substack{t \downarrow 0 \\ x' \notin U \to x \\ x' \in \overline{U} \to x}} \frac{d_U(x' + th) - d_U(x')}{t} \ge 0
\Rightarrow \lim_{\substack{t \downarrow 0 \\ x' \in \overline{U} \to x \\ x' \notin U \to x}} \frac{d_U(x' + th) - d_U(x')}{t} = 0.
```

The limsup can be replaced by a lim in the definition of \(C_U(x)\). Moreover, since \(x \in \overline{U}\),

```
0 = \limsup_{\substack{t \downarrow 0 \\ x' \in \overline{U} \to x}} \frac{d_U(x' + th) - d_U(x')}{t} \ge \limsup_{\substack{t \downarrow 0 \\ x' \notin U \to x}} \frac{d_U(x + th) - d_U(x)}{t}
\liminf_{\substack{t \downarrow 0 \\ x' \notin U \to x}} \frac{d_U(x + th) - d_U(x)}{t} \ge \liminf_{\substack{t \downarrow 0 \\ x' \notin U \to x \\ x' \in \overline{U} \to x}} \frac{d_U(x' + th) - d_U(x')}{t} = 0
\Rightarrow dd_U(x; h) = \lim_{\substack{t \downarrow 0 \\ x' \in \overline{U} \to x}} \frac{d_U(x' + th) - d_U(x)}{t} = 0.
```

We have already proved that \(T_U(x)\) is a closed cone in 0. The proof is essentially the same as for \(T_U^p(x)\) and \(C_U(x)\). They are cones in 0 by positive homogeneity of the lim and limsup and they are closed since \(d_U\) is uniformly Lipschitzian.

(ii) For \(h, k \in C_U(x)\) and \(\lambda \in ]0, 1[\), and \(x \to x, t \searrow 0\),

```
0 \le \frac{d_U(x' + t(\lambda h + (1-\lambda)k)) - d_U(x')}{t}
\le \frac{d_U(x' + t\lambda h + t(1-\lambda)k) - d_U(x' + t\lambda h)}{t} + \frac{d_U(x' + t\lambda h) - d_U(x')}{t}.
```

Now since \(t\lambda \searrow 0\) and \(t(1-\lambda) \searrow 0\),

```
0 \le \frac{d_U(x' + t(\lambda h + (1-\lambda)k)) - d_U(x')}{t}
\le (1-\lambda) \frac{d_U(x' + t\lambda h + t(1-\lambda)k) - d_U(x' + t\lambda h)}{t(1-\lambda)} + \lambda \frac{d_U(x' + t\lambda h) - d_U(x')}{t\lambda}.
```