

and the auxiliary time-iteration prefix operator \(\sigma^*_-\) to obtain the process theory \(\text{BSP}^{\text{drt}*}(A)\). The constants 0 and 1 are delayable versions of \(\underline{0}\) and \(\underline{1}\) which can take effect in any time slice (present or future). Similarly, \(a.p\) denotes the execution of \(a\) in an arbitrary time slice followed by execution of \(p\), and \(\sigma^* p\) denotes that the execution of \(p\) can be started in any time slice. Note that the intuitions of \(\underline{0}\), \(\underline{1}\) and \(a.\) are in line with the 'any-time-slice' interpretation of the untimed constants and action-prefix operators.

| | | | |
|---|---|---|---|
| \(\underline{\text{BSP}^{\text{drt}*}(A)}\) | | | |
| \(\text{BSP}^{\text{drt}*}(A)\) | | | |
| 常数 \(0, 1\)；一元：\((a.\_)_{a \in A}, \sigma^*_-;\) | | | |
| \(x, y;\) | | | |
| \(0 = \sigma^* 0\) | DD | \(\sigma^* x = x + \sigma. \sigma^* x\) | ATS |
| \(1 = \sigma^* \underline{1}\) | DT | \(\sigma^* x + \sigma^* y = \sigma^* (x + y)\) | DRTIF |
| \(a.x = \sigma^* a.x\) | DA | \(\sigma^* \sigma^* x = \sigma^* x\) | DRTA |
| | | \(\sigma^* \sigma^* x = \sigma^* x\) | TITI |

Table 9.3. The process theory \(\text{BSP}^{\text{drt}*}(A)\) (with \(a \in A\)).

The axioms of theory \(\text{BSP}^{\text{drt}*}(A)\) are given in Table 9.3. Axioms DD (Delayable Deadlock), DT (Delayable Termination) and DA (Delayable Actions) define the any-time-slice constants and action-prefix operators in terms of their current-time-slice counterparts and time iteration. Axiom DA illustrates that the any-time-slice action prefix can be interpreted as a delayable action. Axiom ATS (Any Time Slice) recursively defines time iteration. Axiom DRTIF (Discrete Relative Time Iteration Factorization) expresses that time factorization, i.e., the equational equivalent of (weak) time determinism, also applies to time iteration. Axiom DRTA (Discrete Relative Time Axiom) explains that also for time iteration is measured relative to the previous action execution time. Axiom TITI (Time Iteration Time Iteration) says that two consecutive time iterations are equivalent to only one time iteration. As a consequence, any number of consecutive time iterations is considered to be equivalent to a single one.

It is not the case that the newly introduced operators can all be eliminated. Nevertheless, the newly introduced syntax has some redundancy in the sense that either the time-iteration operator or the other newly introduced operators can be eliminated from closed terms. Definition 9.3.2 (Basic \(\text{BSP}^{\text{drt}*}(A)\)-terms) is extended in order to incorporate the delayable constants and actions. Note that it uses the \(n\)-fold time prefix notation introduced just before Definition 9.3.2.

## Definition 9.5.1 (Basic \(\text{BSP}^{\text{drt}*}(A)\)-terms)
The set of basic terms over the signature of theory \(\text{BSP}^{\text{drt}*}(A)\) is defined inductively as follows:
- (i) terms \(\sigma^n 0, \sigma^n 1\) are basic terms, for each \(n \in \mathbf{N}\);
- (ii) for each basic term \(p\), action \(a \in A\), and \(n \in \mathbf{N}\), \(\sigma^n_a.p\) is a basic term;
- (iii) if \(p, q\) are basic terms, then \(p + q\) is a basic term.

Again, a closed term can be reduced to a basic term, thereby eliminating the time-iteration operator.

## Proposition 9.5.2 (Reduction to basic terms)
Let \(p\) be a closed \(\text{BSP}^{\text{drt}*}(A)\)-term. There is a basic \(\text{BSP}^{\text{drt}*}(A)\)-term \(q\) such that \(\text{BSP}^{\text{drt}*}(A) \vdash p = q\).

*Proof* See Exercise 9.5.2. \(\square\)

## Theorem 9.5.3 (Conservative ground-extension)
Theory \(\text{BSP}^{\text{drt}*}(A)\) is a conservative ground-extension of theory \(\text{BSP}^{\text{drt}}(A)\).

*Proof* The theorem follows from meta-results in the style of the results of Chapter 3, in particular Theorem 3.2.21 (Conservativity), for the generalized operational framework with transition systems with multiple types of transitions and/or state predicates as treated in (Baeten & Verhoef, 1995). The proof is based on the term model given below (although the result is model independent). \(\square\)

A model is constructed for theory \(\text{BSP}^{\text{drt}*}(A)\) by associating a timed transition system with each closed term and then considering timed-bisimilarity equivalence classes of these timed transition systems. The term algebra for theory \(\text{BSP}^{\text{drt}*}(A)\) is the algebra \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A)) = (\text{C}(\text{BSP}^{\text{drt}*}(A)), +, (a\dots)_{a \in A}, (d\dots)_{d \in A}, \sigma\dots, 0, 0, 1, 1)\). The term deduction system of Table 9.4 gives a timed deduction system for each term in this algebra.

## Proposition 9.5.4 (Congruence)
Timed bisimilarity is a congruence on algebra \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A))\).

*Proof* As before, it follows from the format of the deduction rules; see also the proof of Theorem 9.4.3. \(\square\)

The term model of \(\text{BSP}^{\text{drt}*}(A)\) is the quotient algebra \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A)) / \equiv_{\leftrightarrow_t}\).

## Theorem 9.5.5 (Soundness)
Theory \(\text{BSP}^{\text{drt}*}(A)\) is a sound axiomatization of the algebra \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A)) / \equiv_{\leftrightarrow_t}\), i.e., \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A)) / \equiv_{\leftrightarrow_t} \models \text{BSP}^{\text{drt}*}(A)\).

| | |
|---|---|
| constant: 0, 1; unary: \((a.\_)_{a \in A}, \sigma^*_-;\) | |
| \(x, x';\) | |
| \(1_n \quad 1 \sim_n \quad 0 \sim_n\) | |
| \(a.x \xrightarrow{a} x \quad a.x \sim_n\) | |
| \(\sigma^- * x \sim_n \quad \frac{x !_n}{\sigma^- * x !_{n+m}} \quad \frac{x \xrightarrow{a} x'}{\sigma^- * x \xrightarrow{a} x'}\) | |

Table 9.4. Term deduction system for \(\text{BSP}^{\text{drt}*}(A)\) (\(a \in A, n, m \in \mathbf{N}\)).

*Proof* See Exercise 9.5.3.

Also ground-completeness can be shown as before. The following lemma is in line with the lemmas for earlier ground-completeness proofs.

## Lemma 9.5.6 (Towards completeness)
For any closed \(\text{BSP}^{\text{drt}*}(A)\)-terms \(p\) and \(p'\) and arbitrary \(a \in A, n \in \mathbf{N}\):
- (i) if \(p \sim_n\), then \(\text{BSP}^{\text{drt}*}(A) \vdash p = \sigma^0 + p\);
- (ii) if for all \(m \ge n\), \(p \sim_m\), then \(\text{BSP}^{\text{drt}*}(A) \vdash p = \sigma^0 + p\);
- (iii) if \(p !_n\), then \(\text{BSP}^{\text{drt}*}(A) \vdash p = \sigma^1 + p\);
- (iv) if for all \(m \ge n\), \(p !_m\), then \(\text{BSP}^{\text{drt}*}(A) \vdash p = \sigma^1 + p\);
- (v) if \(p \xrightarrow{a} p'\), then \(\text{BSP}^{\text{drt}*}(A) \vdash p = \sigma^0 \cdot p' + p\);
- (vi) if for all \(m \ge n\), \(p \xrightarrow{a} p'\), then \(\text{BSP}^{\text{drt}*}(A) \vdash p = \sigma^0 \cdot p' + p\).

*Proof* As in the proof of Lemma 9.4.6, these properties are proven via induction on \(n\), using structural induction in the inductive step. Based on Proposition 9.5.2 (Reduction to basic terms) and Theorem 9.5.5 (Soundness of \(\text{BSP}^{\text{drt}*}(A)\)), it is sufficient to prove the properties for basic terms. The proofs need the following fact: if \(p'\) is a basic \(\text{BSP}^{\text{drt}*}(A)\)-term and \(p \xrightarrow{a} p'\) for some \(a \in A, n \in \mathbf{N}\), then also \(p'\) is a basic \(\text{BSP}^{\text{drt}*}(A)\)-term. This can easily be established by induction on the depth of the derivation of the transition.

## Lemma 9.5.7
Let \(p, q,\) and \(r\) be closed \(\text{BSP}^{\text{drt}*}(A)\)-terms. If \((p+q)+r \leftrightarrows r\), then \(p + r \leftrightarrows r\) and \(q + r \leftrightarrows r\).

*Proof* See Exercise 9.5.4.

## Theorem 9.5.8 (Ground-completeness)
Theory \(\text{BSP}^{\text{drt}*}(A)\) is a ground-complete axiomatization of the term model \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A)) / \approx_1\), i.e., for any closed \(\text{BSP}^{\text{drt}*}(A)\)-terms \(p\) and \(q\), \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A)) / \approx_2 \models p = q\) implies \(\text{BSP}^{\text{drt}*}(A) \vdash p = q\).

### Proof
Due to Proposition 9.5.2 (Reduction to basic terms) and the soundness of the axioms of \(\text{BSP}^{\text{drt}*}(A)\) (Theorem 9.5.5), it suffices to prove this theorem for basic terms. Let \(p\) and \(q\) be basic \(\text{BSP}^{\text{drt}*}(A)\)-terms. Suppose that \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A)) / \approx_2 \models p = q\), i.e., \(p \approx_1 q\). It must be shown that \(\text{BSP}^{\text{drt}*}(A) \vdash p = q\). Since bisimilarity is a congruence on \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A))\) (Proposition 9.5.4), \(\text{BSP}^{\text{drt}*}(A)\) is a sound for \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A)) / \approx_2\) (Theorem 9.5.5), it suffices to prove that, for all basic terms \(p\) and \(q\),

\[ p + q \approx_1 q \implies \text{BSP}^{\text{drt}*}(A) \vdash p + q = q \quad (9.5.1) \]

and

\[ p \approx_1 p + q \implies \text{BSP}^{\text{drt}*}(A) \vdash p = p + q. \quad (9.5.2) \]

Property (9.5.1) is proven by induction on the total number of symbols in basic terms \(p\) and \(q\). The proof of property (9.5.2) is similar and therefore omitted. Assume \(p + q \approx_1 q\) for some basic terms \(p\) and \(q\). The base case of the induction corresponds to the case that the total number of symbols in \(p\) and \(q\) equals two, namely when \(p\) and \(q\) are both equal to 0, 1, or 1.

- (i) Assume \(p \equiv 0\). Using Axioms A6DR and A1, it trivially follows that \(\text{BSP}^{\text{drt}*}(A) \vdash p + q = 0 + q = q + 0 = q\).
- (ii) Assume \(p \equiv 0\). By Table 9.4, \(p \sim_n q\) for all \(n \in \mathbf{N}\). By Table 9.2 also \(p + q \sim_n q\) for all \(n \in \mathbf{N}\). Therefore, as \(p + q \approx_1 q\), also \(q \sim_n q\) for all \(n \in \mathbf{N}\). Following Lemma 9.5.6 (ii), \(\text{BSP}^{\text{drt}*}(A) \vdash t = 0 + q\). Then, \(\text{BSP}^{\text{drt}*}(A) \vdash p + q = 0 + q = q\).
- (iii) Assume \(p \equiv 1\). Then, \(p + 1 \downarrow_0\) and thus \((p + q) \downarrow_0\). As \(p + q \approx_1 q\), also \(q \downarrow_0\). By Lemma 9.5.6 (iii), \(\text{BSP}^{\text{drt}*}(A) \vdash q = 1 + q\). Hence, \(\text{BSP}^{\text{drt}*}(A) \vdash p + q = 1 + q = q\).
- (iv) Assume \(p \equiv 1\). By Table 9.4, \(p \downarrow_n\) for all \(n \in \mathbf{N}\). By Table 9.2 also \((p + q) \downarrow_n\) for all \(n \in \mathbf{N}\). Therefore, as \(p + q \approx_1 q\), also \(q \downarrow_n\) for all \(n \in \mathbf{N}\). Following Lemma 9.5.6 (iv), \(\text{BSP}^{\text{drt}*}(A) \vdash t = 1 + q\). Then, \(\text{BSP}^{\text{drt}*}(A) \vdash p + q = 1 + q = q\).

The proof of the inductive step consists of a case analysis based on the structure of term \(p\). Using Lemmas 9.5.6 and 9.5.7, this proceeds as in the proof of Theorem 9.4.8 (Ground-completeness \(\text{BSP}^{\text{drt}}(A)\)).

