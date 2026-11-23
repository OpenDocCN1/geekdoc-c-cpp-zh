

The inference rules are \((\exists), (\forall)\), and the repetition rule \((Rep)\). These are standard ones.

$$
\frac{\Gamma, B(\bar{n})}{\Gamma, \exists x B(x)} (\exists) ; \dots \frac{\Gamma, B(\bar{n})}{\Gamma, \forall x B(x)} \cdots (n \in \omega) (\forall) ; \frac{\Gamma}{\Gamma} (Rep)
$$

where \(\exists x B(x)\) in the \((\exists)\) and \(\forall x B(x)\) in the \((\forall)\) are the *main formula* of the inference, and \(B(\bar{n})\) are side formulas of the inferences. The inference \((Rep)\) has no main nor side formulas.

Our infinitary derivations are equipped with additional information as in [6].

### Definition 6

An *infinitary derivation* is a sextuple

$$
D = (T, Seq, Rule, Mfml, Sfml, ord)
$$

which enjoys the following conditions. The naked tree of \(D\) is denoted \(T = T(D)\).

- 1. \(T \subseteq {}^{<\omega}\omega\) is a tree with its root \(\emptyset\) such that \(a * \langle n \rangle \in T \& m < n \Rightarrow a * \langle n \rangle \in T\).
- 2. \(Seq(a)\) for \(a \in T\) denotes the sequent situated at the node \(a\). If \(Seq(a)\) is a sequent \(\Gamma\), then it is denoted \(a : \Gamma\).
- 3. \(Rule(a)\) for \(a \in T\) denotes the name of the inference rule with its lower sequent \(Seq(a)\).
- 4. \(Mfml(a)\) for \(a \in T\) denotes the *main formula* of the inference rule \(Rule(a)\). When \(Rule(a) = (Rep)\), then \(Mfml(a) = \emptyset\).
- 5. \(Sfml(a * \langle n \rangle)\) for \(a * \langle n \rangle \in T\) denotes the *side formula* of the inference rule \(Rule(a)\), which is in the \(n\)-th upper sequent, i.e., \(Sfml(a * \langle n \rangle) \in Seq(a * \langle n \rangle)\). When \(Rule(a) = (Rep), (Int)\), then \(Sfml(a * \langle n \rangle) = \emptyset\).
- 6. \(ord(a)\) for \(a \in T\) denotes the ordinal \(<_{\epsilon_0} K\) attached to \(a\).
- 7. The sextuple \((T, Seq, Rule, Mfml, Sfml, ord)\) has to be locally correct with respect to inference rules of the infinitary calculus and for being well founded tree \(T\).

In a derivation each inference rule except \((Int)\) receives the following nodes:

$$
\frac{a * \langle 0 \rangle : \Gamma, B(\bar{n})}{a : \Gamma, \exists x B(x)} (\exists) ; \dots \frac{a * \langle n \rangle : \Gamma, B(\bar{n})}{a : \Gamma, \forall x B(x)} \cdots (n \in \omega) (\forall) ; \frac{a * \langle 0 \rangle : \Gamma}{a : \Gamma} (Rep)
$$

The ordinals \(ord_c(a)\) in the inference \((\forall)\)

$$
\frac{\cdots \quad a * (n) : \Gamma, B(\bar{n}) \quad \cdots (n \in \omega)}{a : \Gamma, \forall x B(x)} (\forall)
$$

enjoys

$$
ord_c(a) > ord_c(a * (n)) = ord_c(a * (m)) \tag{5}
$$

for any \(n, m\).

As in [6] we see that the function \(c \mapsto P_c\) is elementary recursive. We denote \(P_c = (T_c, Seq_c, Rule_c, Mfml_c, Sfml_c, ord_c)\).

## 2.2. Searching witnesses of \(\Sigma^0_2\) in derivations

Let us define a tracing function \(\sigma(c, t) \in T_c = T(P_c)\).

The function \(\{\sigma(c, w)\}_w\) indicates the trail in the proof tree \(T_c\) in which we go through in searching a witness \(x_a\) of \(\exists x \forall y[p(x, y, \bar{c}) = 0]\), and verifying \(\forall y[p(x_a, y, \bar{c}) = 0]\).

- 1. \(\sigma(c, 0) = \emptyset\)(root).

In what follows let \(a = \sigma(c, w)\).

- 2. Until \(Seq_c(a)\) is an upper sequent of an \((\forall)\), go to the leftmost branch:

$$
\sigma(c, w + 1) = a * \langle 0 \rangle.
$$

For example

$$
\frac{a * \langle 0 \rangle : \Gamma, \exists x \forall y[p(x, y, \bar{c}) = 0], \forall y[p(x_a, y, \bar{c}) = 0]}{a : \Gamma, \exists x \forall y[p(x, y, \bar{c}) = 0]} (\exists)
$$

- 3. The case when \(Rule_c(b) = (\forall)\) with \(a = b * \langle n \rangle\). Namely \(Seq_c(a)\) is the \(n\)-th upper sequent of an \((\forall)\).

$$
\frac{\cdots \quad a : \Gamma, p(x_a, y_a, \bar{c}) = 0 \quad \cdots}{\Gamma, \forall y[p(x_a, y, \bar{c}) = 0]} (\forall)
$$

\(x_a, y_a\) are closed terms.

- (a) If \(p(x_a, y_a, \bar{c}) = 0\) is a TRUE equation, \(\sigma(c, w + 1) = a \oplus 1\), the next right to the \(a\):

$$
\frac{\sigma(c, w) : \Gamma, p(x_a, y_a, \bar{c}) = 0 \quad \sigma(c, w + 1) : \Gamma, p(x_a, y_a + 1, \bar{c}) = 0}{\Gamma, \forall y[p(x_a, y, \bar{c}) = 0]} (\forall)
$$

where for an \(a = (a_0, \dots, a_{n-2}, a_{n-1}) \in {}^{<\omega}\omega\)

$$
a \oplus 1 = (a_0, \dots, a_{n-2}, a_{n-1} + 1)
$$

if \(lh(a) = n > 0\). \(\emptyset \oplus 1\) is defined to be \(\emptyset\).

- (b) Otherwise \(\sigma(c, w + 1) = a * \langle 0 \rangle\), i.e., go to the leftmost branch from \(a\).

$$
\frac{\sigma(c, w + 1) : \Delta \quad \cdots \quad \sigma(c, w) : \Gamma, p(x_a, y_a, \bar{c}) = 0 \quad \cdots}{\Gamma, \forall y[p(x_a, y, \bar{c}) = 0]} (\forall)
$$

It is easy to see that the function \((c, w) \mapsto \sigma(c, w)\) is elementary recursive since \(\max(\{(\sigma(c, w))_i ; i < lh(\sigma(c, w))\} \cup \{lh(\sigma(c, w))\}) \le w\).

Once \(\sigma(c, w)\) is on an \((\forall)\), the tracing function goes through the upper sequents as long as the equations \(p(x_a, y_a, \bar{c}) = 0\) is TRUE.

It is intuitively clear that after a finite number of steps, the sequence \(\{\sigma(c, w)\}_w\) goes through the upper sequents of an \((\forall)\).

$$
\frac{\sigma(c, w_0) : \Gamma, p(x_a, 0, \bar{c}) = 0 \quad \cdots \quad \sigma(c, w_0 + y) : \Gamma, p(x_a, y, \bar{c}) = 0 \quad \cdots \quad (\forall)}{\Gamma, \forall y[p(x_a, y, \bar{c}) = 0]}
$$

since \(\forall y[p(x_a, y, \bar{c}) = 0]\) is true for an \(x_a\). We will know at the limit fact, i.e., for \(x = (x_a)_0\) and \(z = (x_a)_1\)

$$
\exists y A(\bar{x}, y, \bar{c}) \to \forall u B(\bar{z}, u, \bar{c})
$$

is true.

Now let us define an elementary recursive predicate \(f\) as follows.

- 1. \(f(c, 0) = 1\).
- 2. Alternate values \(f(c, w + 1) = 1 - f(c, w)\) if \(Seq_\forall(\sigma(c, w + 1))\) is an upper sequent of an inference other than \((\forall)\).
- 3. Suppose \(Seq_\forall(\sigma(c, w + 1))\) is the \(n\)-th upper sequent of an \((\forall)\), and \(\sigma(c, w + 1) = b * \langle n \rangle\).

$$
\frac{\cdots \quad b * \langle n \rangle : \Gamma, A(x_b, \langle \bar{n}, 0 \rangle, \bar{c}) \to B(z_b, \langle \bar{n}, 1 \rangle, \bar{c}) \quad \cdots}{b : \Gamma, \forall y, u[A(x_b, y, \bar{c}) \to B(z_b, u, \bar{c})]} (\forall)
$$

\(f(c, w + 1) = 0\) iff \(A(x_b, n, \langle n \rangle_0, \bar{c}) \to B(z_b, \langle n \rangle_1, \bar{c})\) is true, and the following condition holds:

$$
\exists k \le n [A(x_b, \langle \bar{k}, 0 \rangle, \bar{c})]
$$

Namely

$$
f(c, w + 1) = 0 \Leftrightarrow [A(x_b, (n)_0, \bar{c}) \rightarrow B(z_b, (n)_1, \bar{c})] \& \exists k \le n [A(x_b, (\bar{k})_0, \bar{c})]
$$

Suppose \(\sigma(c, w)\) is on an \((\forall)\). Until a witness \(k\) such that \(A(x_b, (\bar{k})_0, \bar{c})\) is found, \(f(c, w) = 1 (w < k)\). After a witness \(k\) has been found, \(f(c, w) = 0 (w \ge k)\) as long as \(A(x_b, (\bar{n})_0, \bar{c}) \rightarrow B(z_b, (\bar{n})_1, \bar{c})\) is true.

Therefore if the tracing function \(\sigma(c, w)\) goes through the upper sequents of the \((\forall)\), then either \(\lim_{w \to \infty} f(c, w) = 1\) and \(\forall y \neg A(x_b, y, \bar{c})\), or \(\lim_{w \to \infty} f(c, w) = 0\) and \(\forall u B(z_b, u, \bar{c})\).

## Proposition 7

- 1. Suppose that \(b * (n) = \sigma(c, w + 1)\) and \(Seq_b(b * (n))\) is the \(n\)-th upper sequent of an inference \((\forall)\). Then \(\{f(c, u) : \sigma(c, u) = b * (m), m \le n\}\) changes the values at most twice. Moreover if \(f(c, u) = 0\) and \(f(c, v) = 1\) for some \(u < v \le w + 1\), then \(v = w + 1\) and \(\sigma(c, v + 1) = \sigma(c, v) * (0)\), i.e., \(Seq_b(\sigma(c, v))\) is the last upper sequent of the inference \((\forall)\) in the tracing function \(\sigma\).
- 2. (Reduction)

$$
\text{EA} \vdash \lim_{w \to \infty} f(c, w) = 0 \rightarrow \exists z \forall u B(z, u, c)
$$

$$
\text{EA} \vdash \lim_{w \to \infty} f(c, w) = 1 \rightarrow \exists z \forall y \neg A(x, y, c)
$$

Proof. Recall that an inference rule \((\forall)\) in \(P_c\) is of the form:

$$
\frac{\dots \quad b * (n) : \Gamma, p(x_{b*(n)}, \bar{n}, \bar{c}) = 0 \quad \dots}{b : \Gamma, \forall y [p(x_b, y, \bar{c}) = 0]} (\forall)
$$

where

$$
p(x_{b*(n)}, \bar{n}, \bar{c}) = 0 + [A((x)_{b*(n)_0}, (\bar{n})_0, \bar{c}) \rightarrow B((x)_{b*(n)_1}, (\bar{n})_1, \bar{c})]
$$

Let \(u\) be such that \(\sigma(c, u) = b * (m)\) with an \(m \le n\). Then by the definition of the tracing function \(\sigma\), we have for \(m < n p(x_{b*(m)}, \bar{m}, \bar{c}) = 0\), i.e.,

$$
A((x_{b*(m)})_0, (\bar{m})_0, \bar{c}) \rightarrow B((x_{b*(m)})_1, (\bar{m})_1, \bar{c}).
$$

Suppose there exists a \(u \le w + 1\) such that \(f(c, u) = 0\), and let \(u\) denote the minimal such one.

Then for any \(v\) with \(u \le v < w + 1\), we have \(f(c, v) = 0\). Therefore if \(f(c, v) = 1\) for a \(v > u\), it must be the case \(v = w + 1\). This means that for

