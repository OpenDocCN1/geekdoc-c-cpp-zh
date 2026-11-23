if \( lh(a) = n > 0 \).
\(\emptyset \oplus 1\) is defined to be \(\emptyset\).

(b) Otherwise \(\sigma(c, w + 1) = a * \langle 0 \rangle\), i.e., go to the leftmost branch from \(a\).

\(\frac{\sigma(c, w + 1) : \Delta \quad \cdots}{\cdots \quad \sigma(c, w) : \Gamma, p(x_a, y_a, \bar{c}) = 0 \quad \cdots \quad (\forall)} \quad \Gamma, \forall y[p(x_a, y, \bar{c}) = 0]\)

It is easy to see that the function \((c, w) \mapsto \sigma(c, w)\) is elementary recursive since \(\max(\{(\sigma(c, w))_i ; i < lh(\sigma(c, w))\} \cup \{lh(\sigma(c, w))\}) \le w\).

Once \(\sigma(c, w)\) is on an \((\forall)\), the tracing function goes through the upper sequents as long as the equations \(p(x_a, y_a, \bar{c}) = 0\) is TRUE.

It is intuitively clear that after a finite number of steps, the sequence \(\{\sigma(c, w)\}_w\) goes through the upper sequents of an \((\forall)\).

\(\frac{\sigma(c, w_0) : \Gamma, p(x_a, 0, \bar{c}) = 0 \quad \cdots \quad \sigma(c, w_0 + y) : \Gamma, p(x_a, \bar{y}, \bar{c}) = 0 \quad \cdots \quad (\forall)}{\Gamma, \forall y[p(x_a, y, \bar{c}) = 0]}\)

since \(\forall y[p(x_a, y, \bar{c}) = 0]\) is true for an \(x_a\). We will know at the limit fact, i.e., for \(x = (x_a)_0\) and \(z = (x_a)_1\)

\(\exists y A(\bar{x}, y, \bar{c}) \to \forall u B(\bar{z}, u, \bar{c})\)

is true.

Now let us define an elementary recursive predicate \(f\) as follows.

+   1. \(f(c, 0) = 1\).
+   2. Alternate values \(f(c, w + 1) = 1 - f(c, w)\) if \(Seq_\forall(\sigma(c, w + 1))\) is an upper sequent of an inference other than \((\forall)\).
+   3. Suppose \(Seq_\forall(\sigma(c, w + 1))\) is the \(n\)-th upper sequent of an \((\forall)\), and \(\sigma(c, w + 1) = b * \langle n \rangle\).

\(\frac{\cdots \quad b * \langle n \rangle : \Gamma, A(x_b, \langle \bar{n}, 0 \rangle, \bar{c}) \to B(z_b, \langle \bar{n}, 1 \rangle, \bar{c}) \quad \cdots \quad (\forall)}{b : \Gamma, \forall y, u[A(x_b, y, \bar{c}) \to B(z_b, u, \bar{c})]}\)

\(f(c, w + 1) = 0\) iff \(A(x_b, n, \langle n \rangle_0, \bar{c}) \to B(z_b, \langle n \rangle_1, \bar{c})\) is true, and the following condition holds:

\(\exists k \le n [A(x_b, \langle \bar{k}, 0 \rangle, \bar{c})]\)