under the assumption that \(d_H f(g(x); dg(x; v))\) exists in \(\mathbb{R}^p\). When the functions are Hadamard differentiable,

\(\frac{\partial h_i}{\partial x_j} = \sum_{k=1}^n \frac{\partial f_i}{\partial y_k}(g(x)) \frac{\partial g_k}{\partial x_j}(x), \quad 1 \le i \le p, 1 \le j \le m,\)

\(Dh(x) = Df(g(x)) Dg(x).\)

Similarly, it is possible to consider the composition of a finite number of functions. For instance, the Hadamard semidifferential of the composition of three functions \(g_1 \circ g_2 \circ g_3\) that are Hadamard semidifferentiable is given by

\(d_H(g_1 \circ g_2 \circ g_3)(x; v) = d_H g_1(g_2(g_3(x)); d_H g_2(g_3(x); d_H g_3(x; v))).\)

All this extends to tensors.

Proof of Theorem 3.4. (i) For \(t > 0\), consider the limit of the differential quotient

\(q(t) \stackrel{\text{def}}{=} \frac{1}{t} [f(g(x+tv)) - f(g(x))].\)

The term \(f(g(x+tv))\) can be written as

\(g(x+tv) = g(x) + t \frac{g(x+tv) - g(x)}{t} = g(x) + t v(t)\)

by introducing the function

\(v(t) \stackrel{\text{def}}{=} \frac{g(x+tv) - g(x)}{t}.\)

By assumption of the existence of \(dg(x; v)\),

\(v(t) \to Dg(x; v) \text{ as } t \searrow 0^+.\)

The differential quotient is now of the form

\(q(t) = \frac{1}{t} [f(g(x) + t v(t)) - f(g(x))].\)

By definition and existence of \(d_H f(g(x); dg(x; v))\), the limit exists and

\(\lim_{t \searrow 0^+} q(t) = d_H f(g(x); dg(x; v)).\)

(ii) For \(t > 0\) and \(w \in \mathbb{R}^m\), consider the differential quotient

\(q(t, w) \stackrel{\text{def}}{=} \frac{1}{t} [f(g(x+tw)) - f(g(x))].\)

The term \(f(g(x+tw))\) can be rewritten in the form

\(g(x+tw) = g(x) + t \frac{g(x+tw) - g(x)}{t} = g(x) + t v(t, w)\)