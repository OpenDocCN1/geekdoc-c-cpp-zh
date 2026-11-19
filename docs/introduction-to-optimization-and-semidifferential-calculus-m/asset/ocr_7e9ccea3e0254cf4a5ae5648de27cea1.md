Any pair of directions \(v = (v_1, \dots, v_n)\) and \(w = (w_1, \dots, w_n)\) can be written as

\(v = \sum_{i=1}^n v_i e_i, \quad w = \sum_{i=1}^n w_i e_i,\)

in terms of the canonical orthonormal basis \(\{e_i\}_{i=1}^n\). Under the assumptions of Theorem 3.10, the map \((v, w) \mapsto d^2 f(x; v, w) : \mathbb{R}^n \times \mathbb{R}^n \to \mathbb{R}\) is bilinear. Therefore,

\(d^2 f(x; v; w) = d^2 f \left( x ; \sum_{i=1}^n v_i e_i ; \sum_{j=1}^n w_j e_j \right) = \sum_{i=1}^n \sum_{j=1}^n d^2 f(x; e_i; e_j) v_i w_j.\)

The elements \(d^2 f(x; e_i; e_j)\) are the entries of the matrix associated with the linear map \(Hf(x) : \mathbb{R}^n \to \mathbb{R}^n\). In the light of the theorem and the above comments, we now introduce the following definitions.

# Definition 3.14.

Let the assumptions of Theorem 3.10 hold.

+   (i) The *Hessian*31 of \(f\) at \(x\) is the linear map \(Hf(x) : \mathbb{R}^n \to \mathbb{R}^n\) defined by (3.59).

+   (ii) The *Hessian matrix* of \(f\) at \(x\) is the \(n \times n\) matrix with entries

\(Hf(x)_{ij} \stackrel{\text{def}}{=} d^2 f(x; e_i; e_j)\)

with respect to the canonical orthonormal basis \(\{e_i\}_{i=1}^n\) of \(\mathbb{R}^n\).

The same notation \(Hf(x)\) will be used for the map and its associated matrix.

Proof of Theorem 3.10. By assumption, for all \(y \in V(x)\), \(f\) is Gateaux differentiable at \(y\) and

\(df(y; v) = \nabla f(y) \cdot v\)

and, since \(\nabla f\) is Gateaux differentiable at \(x\),

\(d\nabla f(x; v) = D(\nabla f)(x) v,\)

where \(D(\nabla f)(x) : \mathbb{R}^n \to \mathbb{R}^n\) is the Jacobian (linear) map associated with the vector function \(y \mapsto \nabla f(y)\).

For \(v\) and \(w\) in \(\mathbb{R}^n\) and \(t > 0\), consider the quotient

\(\frac{d f(x + tw; v) - d f(x; v)}{t} = \frac{\nabla f(x + tw) - \nabla f(x)}{t} \cdot v,\)

As \(t \to 0\),

\(\frac{\nabla f(x + tw) - \nabla f(x)}{t} \to D(\nabla f)(x) w\)

\(\frac{d f(x + tw; v) - d f(x; v)}{t} = \frac{\nabla f(x + tw) - \nabla f(x)}{t} \cdot v \to D(\nabla f)(x) w \cdot v\)

\(\Rightarrow d^2 f(x; v; w) = D(\nabla f)(x) w \cdot v.\)