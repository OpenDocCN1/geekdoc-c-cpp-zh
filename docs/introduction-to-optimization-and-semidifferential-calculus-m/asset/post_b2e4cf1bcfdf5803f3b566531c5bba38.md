
## Remark 3.6.

We shall see in section 4.4 that five of the six notions of Definitions 3.9, 3.10, and 3.11 can coincide when the Hadamard semidifferential exists: for semiconvex functions,

\[
\forall x \in \text{dom } f, \quad d f(x; v) = d_H f(x; v) = \overline{d}_C f(x; v) = \limsup_{\substack{t \to 0^+ \\ y \to x}} \frac{f(y + tv) - f(y)}{t} \tag{3.42}
\]

and for semiconcave functions,

\[
\forall x \in \text{dom } f, \quad d f(x; v) = d_H f(x; v) = \underline{d}_C f(x; v) = \liminf_{\substack{t \to 0^+ \\ y \to x}} \frac{f(y + tv) - f(y)}{t} \tag{3.43}
\]

In general, the existence of $d_H f(x; v)$ does not imply that $\underline{d}_C f(x; v) = d_H f(x; v) = \overline{d}_C f(x; v)$ as can be seen from the following example. Consider the function $f(x) = |x|$ in $\mathbb{R}$. We know that $d_H f(0; v) = |v|$. Choose the direction $v = 1$ and the sequences $y_n = (-1)^n / n$ and $t_n = 1/n$. The differential quotient

\[
\frac{|y_n + t_n v| - |y_n|}{t_n} = (-1)^n
\]

oscillates between $+1$ and $-1$ as $n \to \infty$ and

\[
\underline{d}_C f(0; 1) = -1 < d_H f(0; 1) = |1| = 1 = \overline{d}_C f(0; 1). \quad \square
\]

## 3.5.4 Properties of Upper and Lower Subdifferentials

The next theorem gives the properties and relations between the above semidifferentials for Lipschitzian functions.

### Theorem 3.6. Let $f : \mathbb{R}^n \to \mathbb{R}$ be Lipschitzian at $x \in \mathbb{R}^n$.

- (i) For all $v \in \mathbb{R}^n$,
  \[
  \underline{d}_C f(x; v) \le \underline{d}_H f(x; v) = \underline{d} f(x; v) \le \overline{d} f(x; v) = \overline{d}_H f(x; v) \le \overline{d}_C f(x; v). \tag{3.44}
  \]

- (ii) $d_H f(x; 0)$ exists and $d_C f(x; 0) = d_H f(x; 0) = \overline{d}_C f(x; 0) = 0$.

- (iii) The mappings $v \mapsto \underline{d}_C f(x; v)$, $v \mapsto d_H f(x; v)$, $v \mapsto \overline{d}_H f(x; v)$, and $v \mapsto \overline{d}_C f(x; v)$ are positively homogeneous and for all $v, w \in \mathbb{R}^n$,
  \[
  |\underline{d}_C f(x; w) - \underline{d}_C f(x; v)| \le c(x) \|w - v\| \tag{3.45}
  \]
  \[
  |\underline{d}_H f(x; w) - \underline{d}_H f(x; v)| \le c(x) \|w - v\| \tag{3.46}
  \]
  \[
  |\overline{d}_H f(x; w) - \overline{d}_H f(x; v)| \le c(x) \|w - v\| \tag{3.47}
  \]
  \[
  |\overline{d}_C f(x; w) - \overline{d}_C f(x; v)| \le c(x) \|w - v\|. \tag{3.48}
  \]

Moreover, $v \mapsto \underline{d}_C f(x; v)$ is sup additive,

\[
\forall v, w \in \mathbb{R}^n, \quad \underline{d}_C f(x; v + w) \ge \underline{d}_C f(x; v) + \underline{d}_C f(x; w), \tag{3.49}
\]

and $v \mapsto \overline{d}_C f(x; v)$ is sub additive,

\[
\forall v, w \in \mathbb{R}^n, \quad \overline{d}_C f(x; v + w) \le \overline{d}_C f(x; v) + \overline{d}_C f(x; w). \tag{3.50}
\]

Proof.

- (i) First we prove the last inequality in (3.44). Since \( f \) is Lipschitzian at \( x \), \(\overline{d}_C f(x; v)\) and \(\underline{d}_H f(x; v)\) exist, and \( d_H f(x; 0)\) exists and is equal to 0 by Theorem 3.5. So, there exist sequences \(\{t_n\}, t_n > 0\), and \(\{w_n\}, w_n \neq v\), such that \( t_n \searrow 0, w_n \to v \), and

  \[
  \overline{d}_H f(x; v) = \limsup_{\substack{y \to x \\ y \neq x}} \frac{f(y + tv) - f(y)}{t} = \lim_{n \to \infty} \frac{f(x + t_n w_n) - f(x)}{t_n}.
  \]

  Consider the differential quotient

  \[
  \frac{f(x + t_n w_n) - f(x)}{t_n} = \frac{f(x + t_n(w_n - v) + t_n v) - f(x + t_n(w_n - v))}{t_n} + \frac{f(x + t_n(w_n - v)) - f(x)}{t_n}.
  \]

  Since \( w_n - v \to 0 \) and \( y_n = x + t_n(w_n - v) \to x \), we have

  \[
  \lim_{n \to \infty} \frac{f(x + t_n(w_n - v)) - f(x)}{t_n} = d_H f(x; 0) = 0
  \]
  \[
  \limsup_{n \to \infty} \frac{f(x + t_n(w_n - v) + t_n v) - f(x + t_n(w_n - v))}{t_n} \le \overline{d}_C f(x; v)
  \]
  \[
  \Rightarrow \overline{d}_H f(x; v) \le \overline{d}_C f(x; v).
  \]

  As for the first inequality in (3.44), apply the above result to \(-f\) since it is also Lipschitzian:

  \[
  \overline{d}_H(-f)(x; v) \le \overline{d}_C(-f)(x; v)
  \]
  \[
  \Rightarrow \underline{d}_C f(x; v) = -\overline{d}_C(-f)(x; v) \le -\overline{d}_H(-f)(x; v) = \underline{d}_H f(x; v).
  \]

- (ii) From part (i).

- (iii) It is sufficient to give the proof for the upper notions. Indeed, for \(\alpha > 0\) and \( v, w \in \mathbb{R}^n \),

  \[
  \underline{d}_H f(x; \alpha v) = -\overline{d}_H(-f)(x; \alpha v) = -\alpha \overline{d}_H(-f)(x; v) = \alpha \underline{d}_H f(x; v)
  \]

  \[
  |\overline{d}_H f(x; w) - \underline{d}_H f(x; v)| = |-\overline{d}_H(-f)(x; w) + \overline{d}_H(-f)(x; v)| \le c(x) \|w - v\|.
  \]

  For \(\overline{d}_H f(x; \alpha v)\), consider the differential quotient

  \[
  q(t, w) = \frac{f(x + tw) - f(x)}{t}, \quad t > 0, w \in \mathbb{R}^n.
  \]

  For \(\alpha > 0, q(t, \alpha w) = \alpha q(\alpha t, w)\) and

  \[
  \limsup_{\substack{t \searrow 0 \\ w \to v}} q(t, \alpha w) = \alpha \limsup_{\substack{t \searrow 0 \\ w \to v}} q(\alpha t, w) = \alpha \limsup_{\substack{t \searrow 0 \\ w \to v}} q(t, w).
  \]

  Given \( w_1 \to v_1, w_1 \neq v_1 \), and \( w_2 \to v_2, w_2 \neq v_2 \),

  \[
  q(t, w_2) = q(t, w_1) + \frac{f(x + tw_2) - f(x + tw_1)}{t} \le q(t, w_1) + c(x) \|w_2 - w_1\|.
  \]

  For $\varepsilon > 0, 0 < t < \varepsilon, \|w_1 - v_1\| < \varepsilon$, and $\|w_2 - v_2\| < \varepsilon$, we have

  \[
  q(t, w_2) \le q(t, w_1) + c(x)(\|v_2 - v_1\| + 2\varepsilon)
  \]
  \[
  \sup_{0 < t < \varepsilon, 0 < \|w_2 - v_2\| < \varepsilon} q(t, w_2) \le \sup_{0 < t < \varepsilon, 0 < \|w_1 - v_1\| < \varepsilon} (q(t, w_1) + c(x)(\|v_2 - v_1\| + 2\varepsilon))
  \]
  \[
  \limsup_{\varepsilon \searrow 0} \sup_{0 < t < \varepsilon, 0 < \|w_2 - v_2\| < \varepsilon} q(t, w_2) \le \limsup_{\varepsilon \searrow 0} \sup_{0 < t < \varepsilon, 0 < \|w_1 - v_1\| < \varepsilon} q(t, w_1) + c(x)\|v_2 - v_1\|
  \]
  \[
  \overline{d}_H f(x; v_2) \le \overline{d}_H f(x; v_1) + c(x)\|v_2 - v_1\|.
  \]

  Since the roles of $v_1$ and $v_2$ can be interchanged,

  \[
  |\overline{d}_H f(x; v_2) - \overline{d}_H f(x; v_1)| \le c(x)\|v_2 - v_1\|.
  \]

  For $\overline{d}_C f(x; \alpha v)$, consider the differential quotient

  \[
  q(t, v, y) = \frac{f(y + tv) - f(y)}{t}, \quad t > 0, y \in \mathbb{R}^n.
  \]

  For $\alpha > 0, q(t, \alpha v, y) = \alpha q(\alpha t, v, y)$ and

  \[
  \limsup_{y \to x} \sup_{t \to 0} q(t, \alpha v, y) = \alpha \limsup_{y \to x} \sup_{t \to 0} q(\alpha t, v, y) = \alpha \limsup_{y \to x} \sup_{t \to 0} q(t, v, y).
  \]

  Given $v_1, v_2 \in \mathbb{R}^n$, for $t > 0$ sufficiently small and $y \neq x$ close to $x$ so that $y + tv_1$ and $y + tv_2$ belong to $V(x)$,

  \[
  q(t, v_2, y) = q(t, v_1, y) + \frac{f(y + tv_2) - f(y + tv_1)}{t} \le q(t, v_1, y) + c(x)\|v_2 - v_1\|.
  \]

  For $\varepsilon > 0, 0 < t < \varepsilon$, and $\|y - x\| < \varepsilon$, we have

  \[
  q(t, v_2, y) \le q(t, v_1, y) + c(x)\|v_2 - v_1\|
  \]
  \[
  \sup_{0 < t < \varepsilon, 0 < \|y - x\| < \varepsilon} q(t, v_2, y) \le \sup_{0 < t < \varepsilon, 0 < \|y - x\| < \varepsilon} q(t, v_1, y) + c(x)\|v_2 - v_1\|
  \]
  \[
  \limsup_{\varepsilon \searrow 0} \sup_{0 < t < \varepsilon, 0 < \|y - x\| < \varepsilon} q(t, v_2, y) \le \limsup_{\varepsilon \searrow 0} \sup_{0 < t < \varepsilon, 0 < \|y - x\| < \varepsilon} q(t, v_1, y) + c(x)\|v_2 - v_1\|
  \]
  \[
  \overline{d}_C f(x; v_2) \le \overline{d}_C f(x; v_1) + c(x)\|v_2 - v_1\|.
  \]

  Since the roles of $v_1$ and $v_2$ can be interchanged,

  \[
  |\overline{d}_C f(x; v_2) - \overline{d}_C f(x; v_1)| \le c(x)\|v_2 - v_1\|.
  \]

  Finally, given $v_1, v_2 \in \mathbb{R}^n$, for $t > 0$ sufficiently small and $y \neq x$ close to $x$ so that $y + tv_1$, $y + tv_2$, and $y + t(v_1 + v_2)$ belong to $V(x)$,

  \[
  q(t, v_1 + v_2, y) = q(t, v_2, y + tv_1) + q(t, v_1, y)
  \]
  \[
  \limsup_{y \to x} q(t, v_2 + v_1, y) \le \limsup_{y \to x} q(t, v_2, y + tv_1) + \limsup_{y \to x} q(t, v_1, y)
  \]
  \[
  = \limsup_{y \to x} q(t, v_2, y) + \limsup_{y \to x} q(t, v_1, y)
  \]
  \[
  \Rightarrow \overline{d}_C f(x; v_2 + v_1) \le \overline{d}_C f(x; v_2) + \overline{d}_C f(x; v_1).
  \]

For the norm \( f(x) = \|x\| \) which is convex and Lipschitzian and, more generally, for semiconvex functions,\(^{46}\) the identity \( d_H f(x;v) = \bar{d}_C f(x;v) \) holds. For functions enjoying that property, the nice semidifferential calculus and the chain rule are available and the mapping \( v \mapsto d_H f(x;v) \) is convex and uniformly Lipschitzian. But this is not necessarily true for an arbitrary Lipschitzian function. The use of upper or lower semidifferentials involving a limsup or a liminf considerably weakens the nice semidifferential calculus associated with Hadamard semidifferentiable functions. For instance, the basic functional operations take the following form:

\[
\bar{d}_C(f+g)(x;v) \le \bar{d}_C f(x;v) + \bar{d}_C g(x;v)
\]
\[
\bar{d}_C(f \vee g)(x;v) \le \bar{d}_C f(x;v) \vee \bar{d}_C g(x;v),
\]

where \( (f \vee g)(x) = \max\{f(x), g(x)\} \). In general, the classical chain rule will not hold for the composition of upper semidifferentiable functions\(^{47}\) and only weaker geometric forms will be available.\(^{48}\)

In practice, the choice of a semidifferential and its associated calculus can be important. It should be sufficiently general to effectively deal with the problem at hand but not too general to retain as many features of the classical differential calculus as possible. On this subject, it is amusing to read what Maurice Fréchet was writing about a notion of differential suggested by Paul Lévy

> ...Lastly the definition due to M. Paul Lévy, not necessarily verifying the theorem of composite functions, is still more general, but for this very reason, perhaps too general. ...\(^{49}\)

## 3.6 Continuity, Hadamard Semidifferential, and Fréchet Differential

In dimension \( n=1 \), Fréchet and Gateaux differentials coincide and correspond to the usual derivative of Definition 2.1(iii) and such functions are continuous by Theorem 2.1.

Example 3.8 shows that, in dimension \( n \ge 2 \), a Gateaux differentiable function is not necessarily continuous. So, it is not the linearity of the semidifferential that causes the continuity of the function. Example 3.7 considers a continuous function that is *Hadamard semidifferentiable*, but not Gateaux differentiable (that is, \( d_H f(x) \) is not linear in \( v \)). It is to preserve the continuity of the function that the stronger notion of Fréchet differential has been introduced.

From Theorem 3.1, it is necessary that the function be Hadamard semidifferentiable to make it Fréchet differentiable and thence continuous. It turns out that only the existence of \( d_H f(x;0) \) is sufficient for the continuity of \( f \) at \( x \).
