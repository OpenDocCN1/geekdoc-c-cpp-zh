
- 2.2.6 Prove (2.2.7) and (2.2.8) using Proposition 2.2.20 and structural induction on basic terms. (Hint: see Example 2.2.21.)

- 2.2.7 Consider equational theory $T_2$ of Table 2.2. Prove that, for any open terms s, t \in T(\Sigma_2) and closed term p \in C(\Sigma_2), T2 \vdash \mathbf{a}(s, \langle t, p \rangle) = \mathbf{a}(\langle s, t \rangle, p). (associativity) (Hint: use Proposition 2.2.20 and structural induction on basic terms.)

- 2.2.8 Consider equational theory $T_2$ of Table 2.2. Prove that, for any closed terms p and q in C(\Sigma_2), T2 \vdash \mathbf{m}(p, q) = \mathbf{m}(q, p). (commutativity) (Hint: see Example 2.2.21.)

- 2.2.9 Consider again equational theory $T_2$ of Table 2.2. Prove that, for any p, q, and r in C(\Sigma_2), T2 \vdash \mathbf{m}(\mathbf{a}(p, q), r) = \mathbf{a}(\mathbf{m}(p, r), \mathbf{m}(q, r)). (right distributivity) (Hint: use Proposition 2.2.20, property (2.2.5) of Example 2.2.21, and Exercise 2.2.7.)

## 2.3 Algebras

So far, equational theories were meaningless. In this section, the meaning or semantics of equational theories is considered. The meaning of an equational theory is given by an algebra.

### Definition 2.3.1 (Algebra)
An algebra A consists of a set of elements A together with constants in A and functions on A. The set of elements A of an algebra A is called the universe, domain, or carrier set of A.

### Example 2.3.2 (Algebra B)
The structure B = (B, \wedge, \neg, true) is the algebra of the Booleans B = {true, false}, where true is a constant, \neg is the unary negation function on Booleans and \wedge is the binary conjunction function on Booleans. Usually, these functions are defined by truth tables.

### Example 2.3.3 (Algebra N)
Structure N = (N, +, \times, succ, 0) is the algebra of the natural numbers N = {0, 1, 2, ...} with the unary successor function succ, the well-known binary functions + and \times, and constant 0.

Note that the notation for natural numbers introduced in this example is consistent with the notation for natural numbers throughout this book, except that the \times function is usually not explicitly written.

### Definition 2.3.4 ($\Sigma$-algebra)
Let $\Sigma$ be a signature as defined in Definition 2.2.1. An algebra $\mathbf{A}$ is called a $\Sigma$-algebra when there is a mapping from the symbols of the signature $\Sigma$ into the constants and functions of the algebra that respects the arities. Such a mapping is called an *interpretation*.

### Example 2.3.5 ($\Sigma$-algebra)
Recall from Example 2.2.2 that $\Sigma_1$ is the signature containing constant $\mathbf{0}$, unary function $\mathsf{s}$, and binary functions $\mathbf{a}$ and $\mathbf{m}$. The algebra $\mathbf{N}$ of Example 2.3.3 is a $\Sigma_1$-algebra with the interpretation $\iota_1$ defined by

- $\mathbf{0} \longmapsto 0,$
- $\mathsf{s} \longmapsto \text{succ},$
- $\mathbf{a} \longmapsto +,$ and
- $\mathbf{m} \longmapsto \times.$

Observe that also $\iota_2$ defined by

- $\mathbf{0} \longmapsto 0,$
- $\mathsf{s} \longmapsto \text{succ},$
- $\mathbf{a} \longmapsto \times,$ and
- $\mathbf{m} \longmapsto +.$

is an interpretation that satisfies the requirement that arities are respected.

At this point, the emphasis on the distinction between constant and function *symbols*, on the one hand, and real constants and functions, on the other hand, becomes clear. A signature contains merely symbols without meaning; an algebra contains real constants and functions. The symbols in a signature are given a meaning by mapping them onto constants and functions in an algebra. The above example shows that more than one mapping is often possible.

Recall that an equational theory consists of a signature plus a set of equations (see Definition 2.2.4). The idea is to give meaning to an equational theory by interpreting the terms over the signature of the theory in an algebra, as defined above. The question arises whether an arbitrary interpretation preserving arities is suitable. The answer is, hopefully not very surprisingly, negative. An extra requirement is that the equations of the theory are in some sense true in the algebra. The following definition captures the notion of truth precisely.

### Definition 2.3.6 (Validity)
Let $\Sigma$ be a signature, $V$ a set of variables, and $\mathbf{A}$ a $\Sigma$-algebra with domain $\mathbf{A}$. Let $\iota$ be an interpretation of $\Sigma$ into $\mathbf{A}$.

A valuation $\alpha : V \to \mathbf{A}$ is a function that maps variables in $V$ to elements of the domain of the algebra $\mathbf{A}$. For any open term $t$ in $T(\Sigma, V)$, $\iota_\alpha(t)$ is the element of $\mathbf{A}$ obtained by replacing all constant and function symbols in $t$ by the corresponding constants and functions in $\mathbf{A}$ according to $\iota$ and by replacing all variables in $t$ by elements of $\mathbf{A}$ according to $\alpha$. That is,

- (i) for each variable $x$ in $V$, $\iota_\alpha(x) = \alpha(x)$,
- (ii) for each constant $c$ in $\Sigma$, $\iota_\alpha(c) = \iota(c)$, and
- (iii) for any $n$-ary function symbol $f$ ($n \ge 1$) and terms $t_1, \dots, t_n$ in $T(\Sigma, V)$, $\iota_\alpha(f(t_1, \dots, t_n))$ is $\iota(f)(\iota_\alpha(t_1), \dots, \iota_\alpha(t_n))$.

Let $s$ and $t$ be terms in $T(\Sigma, V)$. Equation $s = t$ is valid in the algebra $\mathbf{A}$ under interpretation $\iota$, notation $\mathbf{A}, \iota \models s = t$, if and only if, for all valuations $\alpha: V \to A$, $\iota_\alpha(s) = \iota_\alpha(t)$, where $=_{\mathbf{A}}$ is the identity on domain $\mathbf{A}$.

It is often clear from the context what interpretation from some given signature into some given algebra is meant; in such cases, the interpretation in the above notation for validity is usually omitted.

### Example 2.3.7 (Validity)
Consider equational theory $T_1$ of Example 2.2.5, the algebra $\mathbf{A} = (\mathbf{N}, +, \times, \text{succ}, 0)$ of natural numbers, and the interpretations $\iota_1$ and $\iota_2$ given in Example 2.3.5.

The equation $a(x, y) = a(y, x)$ is valid in the algebra $\mathbf{A}$ under both interpretations: $\mathbf{N}, \iota_1 \models a(x, y) = a(y, x)$ and $\mathbf{N}, \iota_2 \models a(x, y) = a(y, x)$ because both $m + n =_{\mathbf{N}} n + m$ and $m \times n =_{\mathbf{N}} n \times m$ are true for all natural numbers $m, n \in \mathbf{N}$.

On the other hand, the equation $a(x, 0) = x$ (Axiom PA1 of the theory) is valid under interpretation $\iota_1$, because $n + 0 =_{\mathbf{N}} n$ for all natural numbers $n$ in $\mathbf{N}$, but not valid under interpretation $\iota_2$, since $2 \times 0 =_{\mathbf{N}} 0 \neq 2$.

An algebra is said to be a model of an equational theory under some interpretation if and only if all axioms of the theory are valid in the algebra under that interpretation.

### Definition 2.3.8 (Model)
Let $T = (\Sigma, E)$ be an equational theory, $\mathbf{A}$ a $\Sigma$-algebra, and $\iota$ an interpretation of $\Sigma$ into $\mathbf{A}$. Algebra $\mathbf{A}$ is a model of $T$ with respect to interpretation $\iota$, notation $\mathbf{A}, \iota \models T$ or $\mathbf{A}, \iota \models E$ (depending on what is most convenient), if, and only if, for all equations $s = t$ in $E$, $\mathbf{A}, \iota \models s = t$. If $\mathbf{A}$ is a model of $T$ it is also said that $T$ is a sound axiomatization of $\mathbf{A}$.

### Proposition 2.3.9 (Soundness)
Let $T = (\Sigma, E)$ be an equational theory with model $\mathbf{A}$ under some interpretation $\iota$. For all $\Sigma$-terms $s$ and $t$, $T \vdash s = t$ implies $\mathbf{A}, \iota \models s = t$.

**Proof** The property can be proven for derivations of arbitrary length via natural induction on the number of steps in a derivation. The details follow straightforwardly from Definitions 2.2.8 (Derivability) and 2.3.6 (Validity), and are therefore omitted.

### Example 2.3.10 (Models)
Consider again the equational theory $T_1$ of Example 2.2.5, the algebra $\mathbf{N} = (\mathbf{N}, +, \times, \mathit{succ}, 0)$ of natural numbers, and the interpretations $\iota_1$ and $\iota_2$ given in Example 2.3.5. It is not difficult to verify that $\mathbf{N}$ is a model of $T_1$ under interpretation $\iota_1$. However, it is not a model of $T_1$ under interpretation $\iota_2$. Example 2.3.7 shows that Axiom PA1 is not valid under $\iota_2$.

An equational theory usually has many models.

### Example 2.3.11 (Models)
Consider the following variant of the algebra of the Booleans of Example 2.3.2: $\mathbf{B}_1 = (\mathbf{B}, \wedge, \oplus, \neg, \mathit{false})$ where $\mathbf{B}$, $\mathit{false}$, $\neg$, and $\wedge$ are as in Example 2.3.2 and $\oplus$ is the binary *exclusive or* on Booleans. The exclusive or of two Boolean values evaluates to *true* if and only if precisely one of the two values equals *true*; that is, for $b_1, b_2 \in \mathbf{B}$, $b_1 \oplus b_2 = \neg(b_1 \wedge b_2) \wedge \neg(\neg b_1 \wedge \neg b_2)$. Algebra $\mathbf{B}_1$ is a model of equational theory $T_1$ of Example 2.2.5 under the following interpretation:

- $\mathbf{0} \longmapsto \mathit{false},$
- $\mathsf{s} \longmapsto \dots,$
- $\mathbf{a} \longmapsto \dots,$ and
- $\mathbf{m} \longmapsto \dots.$

In order to prove that $\mathbf{B}_1$ is a model of $T_1$, it is necessary to show that Axioms PA1 through PA4 are valid in $\mathbf{B}_1$ under the above interpretation. Possible techniques are truth tables or Boolean algebra. The proof is left as Exercise 2.3.1.

It is also possible to obtain models of a theory by extending existing models. Adding elements to the domain of a model of a theory results in another model of the theory. This occurs, for example, in the context of extensions of an equational theory, as introduced in Definition 2.2.14 (Extension). The following corollary follows immediately from Definitions 2.2.14 and 2.3.8 (Model).

### Corollary 2.3.12 (Extension)
Let $T_1$ and $T_2$ be two equational theories such that $T_2$ is an extension of $T_1$. Any model $\mathbf{A}$ of $T_2$ is also a model of $T_1$, i.e., $\mathbf{A} \models T_2$ implies $\mathbf{A} \models T_1$.

Among all the models of an equational theory $T = (\Sigma, E)$, there is one special model, called the *initial algebra*, that validates precisely all equations of closed terms that are derivable from $E$. The initial algebra of an equational theory is an example of a so-called *quotient algebra*. To define the notion of a quotient algebra, some auxiliary definitions are needed.
