It was shown in Example 3.6 that \(df((0,0);(v_1,v_2)) = 0\) for all \((v_1,v_2)\), that \(f\) is Gateaux differentiable in \((0,0)\), and that \(f\) is discontinuous at \((0,0)\). We now show that \(f\) is not Fréchet differentiable at \((0,0)\).

\(v(\alpha) = (\alpha, \alpha^2), \quad \alpha \neq 0.\)

As \(\alpha\) goes to 0, \(v(\alpha)\) goes to \((0,0)\). Compute the Fréchet quotient

\(q(\alpha) \stackrel{\text{def}}{=} \frac{df(\alpha, \alpha^2) - f(0,0) - df((0,0); (\alpha, \alpha^2))}{\|(\alpha, \alpha^2)\|}\)
\(= \frac{1}{\alpha^3} \frac{1}{(1+\alpha^2)^\frac{1}{2}} \to +\infty \text{ as } \alpha \to 0.\)

By definition, the function \(f\) is not Fréchet differentiable at \((0,0)\).

The next theorem throws the bridge between the Fréchet and the Hadamard differentiabilities.

**Theorem 3.1.** Let \(x \in \mathbb{R}^n\) and \(f : \mathbb{R}^n \to \mathbb{R}\). The following conditions are equivalent:

+   (i) \(f\) is Fréchet differentiable at \(x\);

+   (ii) \(f\) is Hadamard differentiable at \(x\).

In dimension \(n = 1\), Fréchet, Hadamard, and Gateaux differentiabilities in \(x\) coincide and correspond to the derivative in \(x\) of Definition 2.1(ii).

Proof. (i) \(\Rightarrow\) (ii). Consider the quotient

\(q(t, w) \stackrel{\text{def}}{=} \frac{df(x + tw) - f(x)}{t}\)

as \(w \to v\) and \(t \searrow 0\). We have \(h(t, w) \stackrel{\text{def}}{=} tw \to 0\) since \(w \to v\) and \(t \searrow 0\). Then

\(q(t, w) = Q(h(t, w))\|w\| + L(x)w,\)

where

\(Q(h) \stackrel{\text{def}}{=} \frac{f(x+h) - f(x) - L(x)h}{\|h\|} \text{ if } h \neq 0 \text{ and } Q(0) \stackrel{\text{def}}{=} 0.\) (3.15)

Since \(f\) is Fréchet differentiable at \(x\) and \(h(t, w) = tw \to 0\), \(Q(h(t, w)) \to 0\). Moreover, by continuity of \(L(x)\), \(L(x)w \to L(x)v\) as \(w \to v\). Therefore,

\(\lim_{\substack{t \to 0^+ \\ w \to v}} q(t, w) = L(x)v,\)

\(d_H f(x; v)\) exists, and \(d_H f(x; v) = L(x)v\) is linear (and continuous) with respect to \(v\).

(ii) \(\Rightarrow\) (i) As \(f\) is Hadamard differentiable, \(d_H f(x; v)\) exists for all \(v\) and the map \(v \mapsto L(x)v \stackrel{\text{def}}{=} d_H f(x; v)\) is linear. Letting

\(\overline{Q} \stackrel{\text{def}}{=} \limsup_{\|h\| \to 0} |Q(h)|,\)

there exists a sequence \(\{h_n\}, 0 \neq h_n \to 0\), such that \(|Q(h_n)|\) converges to \(\overline{Q} \in [0, \infty]\).